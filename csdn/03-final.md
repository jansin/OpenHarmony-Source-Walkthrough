# 03｜GN 与 Ninja：两条命令背后发生了什么

> 系列第 03 篇。基线 OpenHarmony-7.0-Release，产品 `wukong100`（展锐 P7885）。本篇只讲构建，不涉及业务代码。

## 0 先说结论

你在源码根目录敲下的那条命令，看起来只有一行：

```
./build.sh --product-name wukong100 --ccache --gn-args make_pac_format_image=true
```

但它实际触发了**四个阶段、两套工具、上百个脚本**：

1. **preloader**：把散落在几百个 `bundle.json` 里的部件信息收拢，生成一份"这次要编什么"的清单；
2. **GN**：把上千个 `BUILD.gn` 编译成一张巨大的依赖图，落盘成一个 `build.ninja` 文件；
3. **Ninja**：拿着这张图，按依赖顺序并行调用编译器，产出 `.o` 和 `.so`；
4. **打包**：把产出的二进制按分区塞进镜像，落到 `out/wukong100/packages/phone/images/`。

这四步里，只有第三步真正在"干活"，前三步都是在**准备一张正确的施工图**。构建慢、改一行不生效、找不到某个 `.so`，九成问题出在"施工图错了"，而不是"工人偷懒"。

所以这一篇的核心不是教你敲命令，而是教你**看懂那张图**：它长什么样、谁生成的、怎么查、改一行会影响图上哪些节点。

先给一张全景，后面整篇都在解释它。

![图 1｜构建四阶段：从配置到镜像](https://i-blog.csdnimg.cn/direct/4f3dc420aa644ccdafba2c7158484e68.png)

记住这张图上的四个方框，和它们之间的两条"手递手"：

- preloader 递给 GN 的是 **部件清单**（纯文本、JSON、几十 KB）；
- GN 递给 Ninja 的是 **构建图**（`build.ninja`，几 MB 到几十 MB）；
- Ninja 递给打包脚本的是 **中间产物目录**（`out/wukong100/`，几个 GB）。

每一棒交接失败，报错的样子完全不同。分不清在哪一棒摔的，就会在错误的方向上修半天。

---

## 源码落点（OpenHarmony-7.0-Release）

build.sh 检查的 Node.js 版本是 14.21.1，真正编译入口是 build/hb/main.py。

路径：`build/build_scripts/build.sh`

```bash
# set nodejs and ohpm
EXPECTED_NODE_VERSION="14.21.1"
export PATH=${SOURCE_ROOT_DIR}/prebuilts/build-tools/common/nodejs/node-v${EXPECTED_NODE_VERSION}-${NODE_PLATFORM}/bin:$PATH
```

这是 OpenHarmony-7.0-Release 上该文件的原文。

## 1 两条命令的真实形状

### 1.1 `build.sh` 不是构建系统，是"一键脚本"

源码根目录的 `./build.sh` 不是构建逻辑本身。`ohos.xml` 用链接把它指到 `build` 仓：

```xml
<project name="build" path="build" revision="OpenHarmony-7.0-Release">
    <linkfile dest="build.sh" src="build_scripts/build.sh"/>
    <linkfile dest=".gn" src="core/gn/dotfile.gn"/>
    <linkfile dest="build.py" src="build_scripts/build.py"/>
</project>
```

`build/build_scripts/build.sh` 先做环境准备：检查 shell、要求 Node.js `14.21.1`、初始化 ohpm、跑 `build/scripts/tools_checker.py`。默认再把参数交给 hb：

```bash
python3 "${SOURCE_ROOT_DIR}/build/hb/main.py" build "${args_list[@]}"
```

`--using_hb_new=false` 时走 `build/scripts/entry.py`。阶段实现不在 `build/hb/build/`，那个目录不存在；收部件清单的也不是 `build/loader/`。

```
build/hb/main.py                 # 参数解析、阶段调度
build/hb/services/preloader.py   # 收 bundle.json，生成部件清单
build/hb/services/gn.py
build/hb/services/ninja.py
build/hb/services/loader.py      # 部件清单装载
build/hb/modules/                # ohos_build_module.py 等
build/config/                    # GN 全局配置
build/templates/                 # ohos_* 编译模板
build/ohos/                      # 镜像打包
```

`build.sh` 把环境和参数挡在 hb 前面。编译图的生成和执行在 `build/hb/services/` 与 GN、Ninja 里，不在这个 shell 脚本的后半段。

### 1.2 为什么用 `hb` 而不是 CMake

这是新人最常问的一个问题：为什么不用 CMake，或者干脆用 Make？

三个理由，按重要性排：

**第一，GN 的生成速度。** 标准系统镜像涉及几千个 target、上万个源文件。CMake 在同等规模下光配置阶段就要几分钟，GN 通常几十秒。构建系统的"配置时间"在大型项目里是天天要付的成本，一天改二十次代码就付二十次。

**第二，GN 的语法是"给机器读的"。** CMake 的语法灵活到近乎图灵完备，同一件事有五种写法，导致大型项目里每个子目录风格都不一样。GN 刻意做窄：目标类型就那么几种（可执行、共享库、静态库、源集合、组），依赖只能写在 `deps` 里，不许你在配置文件里写循环和条件分支搞花活。窄语法换来的是**可预测**。

**第三，Ninja 的执行效率。** Ninja 几乎不做任何逻辑判断，它只认一份"目标-依赖-命令"的三元组。所有复杂度都在生成阶段解决掉了，运行时只剩调度。这就是它能比 Make 快几倍的原因——Make 每次都要重新解析 Makefile 的依赖关系，Ninja 直接读现成的。

一句话总结：**GN 负责"想清楚"，Ninja 负责"快点干"，两者靠一个文本文件交接。** 这个分工是整套构建体系的设计核心，也是你排查问题的基本框架。

### 1.3 四阶段的时间分布

以 `wukong100` 全量构建为例，粗略的量级（不同机器差别很大，但比例稳定）：

| 阶段 | 典型耗时 | 占比 | 特征 |
|---|---|---|---|
| 环境检查 + preloader | 10–60 秒 | 小 | 受磁盘 IO 影响大，`bundle.json` 几千个小文件 |
| GN 生成 | 30 秒–2 分钟 | 中 | CPU 单核为主，吃正则和文件解析 |
| Ninja 编译 | 40 分钟–3 小时 | 绝大部分 | 吃满所有核，内存带宽和磁盘是瓶颈 |
| 打包镜像 | 1–5 分钟 | 小 | 单线程为主，大量文件拷贝 |

这张表的价值在于：**当你觉得"构建太慢"时，先看是哪一段慢。** 如果是 Ninja 段慢，方向是加 `-j`、开 ccache、换 SSD；如果是 GN 段慢，方向是减少部件、清理 `out` 目录；如果是 preloader 慢，方向是检查是不是每次都全量扫了一遍仓库。

大部分人说"构建慢"，其实说的是 Ninja 段，而这一段恰恰是最难优化的——因为它的下限由代码量决定。

---

## 2 第一阶段：preloader —— 把配置变成清单

### 2.1 这一阶段在解决什么问题

GN 要生成构建图，必须先知道"要编哪些部件"。但部件的定义散在几百个仓库里，每个仓库一份 `bundle.json`，格式统一但位置分散。GN 本身不做"遍历目录找文件"这种事——那是脚本的活。

所以中间插了一层 preloader，职责很窄：**把所有 `bundle.json` 读一遍，按产品配置筛一遍，输出一份 GN 能直接 `import` 的变量文件。**

产物通常落在 `out/<product>/build_configs/` 下，是一批 `.gni` 文件，里面是形如：

```
parts_list = [ "//base/startup/init:bundle.json", ... ]
subsystem_config = { ... }
```

注意这里存的是**路径**，不是内容。GN 拿到路径后自己再去读，这样 GN 的文件依赖追踪才能正常工作——你改了某个 `bundle.json`，GN 知道图需要重新生成。

### 2.2 `bundle.json` 里到底有什么

一份典型的 `bundle.json` 只关心四个字段：

- `name`：部件名，必须全局唯一；
- `subsystem`：所属子系统，决定它归到哪一类；
- `adapted_system_type`：`standard` / `small` / `mini`，决定它能进哪类产品；
- `deps.components`：依赖了哪些其他部件。

另外还有 `ram`、`rom` 这种"资源占用声明"，那是给裁剪和统计用的，不影响编译本身。

关键点：**`bundle.json` 不描述"怎么编译"，只描述"是什么、依赖谁"。** 怎么编译写在同目录的 `BUILD.gn` 里。这个分工很重要——前者是元数据，后者是施工细节，两者分离后，产品配置只需要动前者，代码结构只需要动后者。

### 2.3 筛选是怎么发生的

假设 `vendor/revoview/wukong100/config.json` 里列了 300 个部件，而整个源码树里有 800 个。preloader 做的事就是求交集：只有"产品列了 + 系统类型匹配"的部件才进 `parts_list`，其余的一律不参与构建。

这一步是 OpenHarmony 能"一套代码多个产品形态"的根本。同一份 `foundation/graphic/graphic_2d`，在手机上编完整版，在手表上可能压根不编，在轻量设备上换成另一个仓的实现。代码没变，变的是这张清单。

由此得出一条实操纪律：**改完产品配置，必须让 preloader 重跑。** 因为它输出的 `.gni` 是 GN 的输入，GN 不会自己去扫 `config.json`。表现就是"我明明在 config.json 里加了部件，怎么没编进去"——因为你没触发重生成。

### 2.4 这一阶段最常见的三个报错

**报错一：`component xxx not found`。** 产品里写了一个名字，但没有任何 `bundle.json` 的 `name` 等于它。通常是拼写错误，或者你从别的分支抄了配置但那个部件在本分支不存在。

**报错二：循环依赖。** A 依赖 B，B 依赖 A。GN 对依赖环是零容忍的，但报错往往出现在 GN 阶段，指向一个你看不懂的 target。真正的根因在 `bundle.json` 的 `deps` 里。

**报错三：子系统不存在。** 部件的 `subsystem` 字段写了一个产品配置里没有的子系统名。这种情况下部件会被静默丢弃，不报错，只是"没编进去"。这是最阴的一类，因为它什么也不说。

### 2.5 两份配置的合流

还有一件事必须讲清楚：**产品配置其实有两份，不是一个。**

第一份是 `vendor/revoview/wukong100/config.json`，它的视角是"这个产品要什么"。里面按子系统分段，每段下列出要的部件名，还可能带 `excludes` 排除某些默认部件。

第二份是 `productdefine/common/products/` 下的产品定义（早期版本叫 `ohos.build` 体系），它的视角是"这个产品形态（比如 phone）默认包含什么"。这一份是模板级的东西，多个产品共用。

preloader 的合流逻辑是：**先取产品形态的默认集，再用 `config.json` 做增删**。这解释了那个常见现象——你在 `config.json` 里删掉某个部件，但它还在编。因为它来自"默认集"，删它需要在 `excludes` 里显式写，而不是简单地把名字从列表里拿掉。

理解这个两层结构，才能理解"为什么有的部件我没写却编了"。也才能知道改裁剪时该动哪一份：动产品特例改 `config.json`，动整个产品形态改产品定义。前者改坏了影响一个产品，后者改坏了影响一批。

### 2.6 这一阶段的时间去哪了

preloader 慢，通常不是因为算得慢，而是因为**文件系统寻道多**。它要遍历几百个仓库、读几千个 `bundle.json`，每个都是小文件。在机械硬盘上这一步能拖到一分钟以上，在 SSD 上十几秒。

一个可观测的现象：**首次构建的 preloader 比后续构建慢得多。** 因为第一次这些文件都在磁盘上、不在页缓存里。第二次就有缓存了。所以"第一次构建特别慢"里，有一部分其实是这一阶段贡献的，只是它被后面两小时的编译掩盖了。

这也给了一个优化方向：如果反复全量构建，把源码放在 SSD 上是收益最大的一笔投入，因为它同时加速 preloader 和 Ninja 两段。

---

## 3 第二阶段：GN —— 从声明到施工图

### 3.1 GN 的三个输入

GN 干活时需要三样东西，缺一不可：

**输入一：`BUILDCONFIG.gn`。** 全局配置入口，告诉 GN"这个项目有哪些默认工具链、默认参数、默认编译选项"。OpenHarmony 的在 `build/config/BUILDCONFIG.gn`。它像一个"总纲"，所有 `BUILD.gn` 都在它的语境下被解释。

**输入二：根 `BUILD.gn`。** 决定从哪个 target 开始往下走。通常是 `//:default` 或某个 `group`，把所有部件串起来。GN 从这个根出发，递归展开 `deps`，直到叶子。

**输入三：`args.gn`。** 这次构建的参数，比如 `target_cpu = "arm64"`、`is_debug = false`、`ohos_build_type = "release"`。它在 `out/<product>/args.gn`，是纯文本，可以直接改，也可以命令行传。

三者合起来，GN 就能算出一张完整的图。

### 3.2 `BUILD.gn` 的本质是声明

一个部件的 `BUILD.gn` 通常长这样：

```gn
import("//build/ohos.gni")

ohos_shared_library("foo") {
  sources = [ "foo.cpp", "bar.cpp" ]
  include_dirs = [ "include" ]
  deps = [ "//base/hiviewdfx/hilog:hilog" ]
  external_deps = [ "ipc:ipc_core" ]
}
```

逐行看，每一行都在描述"事实"，没有一行在描述"动作"：

- `ohos_shared_library` 是**目标类型**：这东西产出的是共享库；
- `sources` 是**输入**：哪些文件；
- `deps` 是**仓内依赖**：同一次构建里的其他 target；
- `external_deps` 是**跨子系统依赖**：写"子系统:部件"的形式，由 GN 在展开时解析成路径。

注意 `deps` 和 `external_deps` 的区别，这是 OpenHarmony 特有的设计：`deps` 写路径（`//a/b/c:target`），`external_deps` 写名字（`"ipc:ipc_core"`）。后者在 GN 生成阶段被一个映射表翻译成前者。这么设计是为了让部件之间用"名字"互相引用，避免硬编码路径——仓可以搬家，名字不变。

### 3.3 五个常用目标类型

GN 的目标类型不多，记住五个就够用：

| 类型 | 产出 | 什么时候用 |
|---|---|---|
| `ohos_executable` | 可执行文件 | 常驻进程、命令行工具 |
| `ohos_shared_library` | `.so` | 服务端、对外提供接口的库 |
| `ohos_static_library` | `.a` | 只被静态链接的内部库 |
| `ohos_source_set` | 不产出，只汇总源文件 | 多个 target 共享同一批源文件 |
| `group` | 不产出，只聚合依赖 | 把一堆 target 打包成一个"入口" |

前三个是真正的"生产"，后两个是"组织"。`group` 尤其重要——GN 的根节点通常就是一个 `group`，把几百个部件的入口串起来。你查"为什么这个部件被编了"，往上追往往追到一个 `group`。

### 3.4 `args.gn` 的六个高频参数

这些参数你迟早要动，先记住它们的语义：

- **`target_cpu`**：`arm64` 是主目标，改它等于换架构，几乎必然编不过；
- **`is_debug`**：决定优化级别和调试符号，直接决定镜像大小；
- **`ohos_build_type`**：`release` / `debug` / `beta`，影响版本号与部分行为；
- **`enable_ccache`**：开不开 ccache，第二次构建能省一半以上时间；
- **`is_standard_system`**：是不是标准系统，决定很多部件的分支；
- **`use_mb`** 之类历史参数：7.0 已基本废弃，看到就当没看到。

改参数的正确姿势不是去编辑 `args.gn`，而是重新跑一次 `build.sh` 带上对应开关。因为 `args.gn` 会被重新生成覆盖，你手改的内容下次就没了。

### 3.5 GN 生成阶段的两个副产物

跑完 GN，`out/<product>/` 下会多出两样东西，值得认识：

**`build.ninja`**：主施工图，几 MB 纯文本，可以被 grep。这是本阶段的核心产物。

**`args.gn`**：这次构建实际用的参数快照。排查"为什么这次编出来是这个样"，第一件事就是看它。

还有 `toolchain.ninja`、`*.ninja_deps` 之类的附属文件，都是给 Ninja 用的，不用管。

一个常用技巧：**直接 grep `build.ninja`**。想知道某个 `.cpp` 编进了哪个 target，搜文件名就能看到对应的 `build` 语句，那行里写明了输出、输入和完整命令行。这比在 GN 文件里层层追 `deps` 快得多。

---

## 4 第三阶段：Ninja —— 真正在干活的部分

### 4.1 Ninja 的逻辑简单到极致

Ninja 的执行模型只有三条规则：

1. 每个 target 有若干输入（源文件、头文件、其他 target 的输出）；
2. 如果任一输入比输出新，这个 target 就要重跑；
3. 没有依赖关系的 target 可以并行跑。

就这么简单。没有条件判断、没有函数、没有变量展开。所有"聪明"的事都在 GN 阶段做完了。

这就是为什么 `build.ninja` 那么大的文件，Ninja 还能秒级启动——它只是把它读进内存，建个图，然后开始按拓扑序调度。

### 4.2 并行度：`-j` 怎么定

Ninja 默认并行度是"CPU 核数 + 2"，但 OpenHarmony 会在调用时显式传 `-j`。

给的数怎么定？经验规则：

- 纯编译、内存充足：核数 × 1.5 到 2 都行；
- 链接阶段多、内存 16G 以下：核数 × 1，甚至可以少给；
- 一堆 `.cpp` 里有大文件（比如某些渲染相关的大型源文件），并行太高会 OOM。

判断依据很简单：**构建过程中如果出现 `cc1plus: out of memory` 或者系统开始严重换页，就是 `-j` 给多了。** 这时候降低反而更快——因为换页的开销比多开两个编译进程大得多。

### 4.3 增量构建靠什么

Ninja 的增量能力基于两个文件：

**`.ninja_log`**：记录每个 target 上次的执行时间和命令行哈希。改命令行（比如加了 `-D` 宏）会导致全部重编，这是很多人"只改了一个参数怎么全量重编了"的原因。

**`.ninja_deps`**：记录头文件依赖。这个文件是增量构建的关键——你改了一个被几十个文件包含的头文件，Ninja 靠它精确找出哪些 `.o` 需要重编，而不用重新扫一遍所有源文件的 `#include`。

一个实操建议：**不要随手删 `.ninja_deps`。** 删了之后下次改头文件，Ninja 会因为不知道依赖而保守地重编大量文件，感觉像"突然全量了"。

### 4.4 编译单个目标：日常最省时间的操作

全量构建一两个小时，但改一个部件时你根本不需要全量。正确姿势是直接编那个 target：

```
ninja -C out/wukong100 foundation/graphic/graphic_2d:graphic_2d
```

或者用 GN 的路径形式：

```
ninja -C out/wukong100 //foundation/graphic/graphic_2d:graphic_2d
```

Ninja 会自动把它依赖的其他 target 一起编——但只编必要的，不碰无关的三千个部件。

这一条能把"两小时"变成"两分钟"，是每天都要用的技能。**唯一的前提是 GN 已经生成过一次图**，所以流程是：改代码 → 直接 `ninja <target>` → 打包镜像验证。

### 4.5 编译失败时的读法

Ninja 的报错输出通常长这样：

```
FAILED: obj/foundation/graphic/graphic_2d/foo.o
... 完整命令行 ...
error: xxx
```

第一行是**哪个 target 的哪个文件**，第二行是**完整编译命令**，第三行才是**真正的错误**。

新手常犯的错是只看最后一行。但真正有价值的信息在前两行：第一行告诉你"哪个部件挂了"，第二行让你能复现——把那条命令复制出来单独跑，就能排除并行导致的输出混乱。

还有一类错误不在编译器，而在 GN 阶段就埋下了雷：`undefined reference to xxx` 这种链接错误，八成是 `deps` 少写了一个。因为 GN 不管符号解析，它只管把 `.so` 和 `.a` 排到链接命令里。少写一个 `deps`，编译能过，链接必挂。

### 4.6 关键路径：为什么加了核也不快

Ninja 会尽量并行，但并行度有个上限：**最长的那条依赖链，只能串行跑完。**

举例，如果 A 依赖 B，B 依赖 C，那 C、B、A 三个必须按顺序，无论你有多少核。这条最长的链叫关键路径，它决定了构建时间的下限。

标准系统的关键路径通常很长，因为层次深：底层库 → 框架库 → 系统服务 → 系统应用，四到五层，每层又有若干串行的链接步骤。所以你会观察到一个现象：**构建开始时很热闹，几千个编译任务并行滚屏；到后半段反而变慢，屏幕滚动稀疏，因为只剩几条长链在串着走。**

这解释了两个经验：

其一，**加核到某个点就没收益了。** 前半段并行度高，核多确实快；后半段受关键路径限制，核再多也只能干等。这就是为什么从 8 核升到 16 核提升明显，从 16 核升到 32 核提升有限。

其二，**"先编依赖"是有意义的优化。** 如果你知道某个部件是很多部件的依赖（比如 `hilog`、`ipc_core`），单独先把它编好，后续并行时就不会因为它没编完而卡住。这是一种手工缩短关键路径的做法。

理解关键路径，你对"构建慢"的判断就会更准：不是所有时间都能靠加机器解决，有一半是结构决定的。

### 4.7 ccache 到底省了什么

`--ccache` 打开的是编译缓存。它的原理很朴素：**把"源文件内容 + 编译选项 + 头文件内容"哈希一下，如果这个组合以前编过，直接取缓存的 `.o`，跳过编译。**

所以它省的是"重复编译"，不是"首次编译"。三个典型收益场景：

- **切分支来回编。** 在两个分支间反复切换，同一批文件编过就命中；
- **清理 `out` 后重编。** 删掉 `out` 再全量，大部分文件能命中缓存；
- **多人共用缓存。** 团队共享一份缓存目录，别人编过的你也能用。

不省的场景也要清楚：**你改了代码，那这个文件必然重编，缓存无效。** 所以日常小改动的编译速度，ccache 帮不上——真正帮上忙的是"只编单 target"这个习惯。

一个常见误解是"开了 ccache 就快了"。准确说法是：**全量重编快一倍，增量小改没变化。** 分清这个，才不会对它抱错期待。

---

## 5 第四阶段：打包 —— 从 .so 到可烧写的镜像

### 5.1 这一步产出的到底是什么

`out/wukong100/packages/phone/images/` 下会有这么一堆文件：

| 文件 | 装什么 |
|---|---|
| `system.img` | 系统分区：框架、系统应用、大部分 `.so` |
| `vendor.img` | 厂商分区：板级适配、闭源驱动、厂商应用 |
| `chipset.img` | 芯片分区：芯片厂商的固件与 HAL 实现 |
| `sys_prod.img` / `vendor_prod.img` / `chip_prod.img` | 三套"产品覆盖层"，7.0 引入的分区细化 |
| `userdata.img` | 用户数据分区，出厂时基本是空的 |
| `ramdisk.img` | 启动初期用的内存文件系统 |
| `boot.img` | 内核 + 设备树 |
| `updater.img` | 升级模式下的最小系统 |

新手最容易困惑的是：**为什么同一个 `.so` 会在 system 和 vendor 两个分区里都出现？** 因为 7.0 的分区划分是按"谁拥有这个代码"来的，不是按"谁用"。framework 的库进 system，板级适配的库进 vendor，芯片相关的进 chipset。三套 `*_prod` 分区是产品定制层，用来放"这个产品特有的、但又不属于板级的东西"，比如预置应用、产品配置。

### 5.2 打包脚本怎么知道该放什么

打包不读代码，只读**安装清单**。每个部件在 `BUILD.gn` 里通过 `ohos_prebuilt_etc`、`install_images`、`relative_install_dir` 这类属性声明"我编出来的东西要装到哪"。

典型写法是：

```gn
ohos_shared_library("foo") {
  install_images = [ "system" ]
  relative_install_dir = "lib64"
  part_name = "foo_part"
  subsystem_name = "foo_subsystem"
}
```

`install_images` 决定进哪个分区，`relative_install_dir` 决定分区内的路径，`part_name` 和 `subsystem_name` 决定它在安装清单里的归属。打包脚本扫一遍所有部件的这些声明，汇总成清单，然后按清单把文件拷进对应的目录树，最后 `mkimage` 打成 ext4/f2fs 镜像。

这解释了一个现象：**你新加了一个 `.so`，编译成功了，但镜像里没有。** 因为它没写 `install_images`——GN 只负责把它编出来放到 `out/`，装进镜像需要额外声明。这两件事是分开的，很多人在这里卡半天。

### 5.3 为什么镜像比想象中小

代码几十 GB，镜像几百 MB到一两 GB。差额来自四件事：

1. **只装被产品选中的部件**（preloader 的筛选）；
2. **strip**：release 构建会把符号表剥掉，`.so` 能小一半以上；
3. **压缩**：镜像本身是压缩的 ext4 或带压缩的文件系统；
4. **不装源码和头文件**：只有二进制和必要的配置、资源。

所以"镜像里找不到某个 `.so`"要先分清是"没编"还是"没装"——前者查 `config.json`，后者查 `install_images`。

---

## 6 两个工具的分工，用一个例子说透

假设你要改 `hilog` 的一个函数。完整链路是：

1. 改 `base/hiviewdfx/hilog` 下的 `.cpp`；
2. GN **不重跑**（源文件变了，但图结构没变，GN 只在 `BUILD.gn` 或 `bundle.json` 变了才需要重跑）；
3. `ninja -C out/wukong100 base/hiviewdfx/hilog:hilog` 重编这个 `.so`；
4. 打包镜像（或者直接把 `.so` push 到设备上替换，省时间）；
5. 重启相关进程。

四步里，只有第 2 步是"跳过"的，而这个"跳过"正是增量构建的全部秘密：**图不重算，只重跑受影响的节点。**

反过来，如果你改的是 `BUILD.gn`（加了源文件、改了依赖），GN 必须重跑，因为它算出的图变了。这时如果你只跑 `ninja`，Ninja 会发现自己比 `BUILD.gn` 旧，自动触发重新生成——GN 和 Ninja 之间有一条隐式依赖：`build.ninja` 依赖所有 `BUILD.gn`。这条隐式依赖写在 `build.ninja` 的头部，是自动生成的。

这就解释了那个经典现象：**改了 `BUILD.gn`，`ninja` 会先花一分钟"重新生成"，然后再编。** 那一分钟就是 GN 在重算图。理解了它，你就不会觉得那一分钟是浪费。

---

## 7 目标树：一个部件在图上长什么样

### 7.1 三层结构：入口、产物、源集合

打开任何一个部件的 `BUILD.gn`，你会发现它的 target 不是"一个"，而是"一组"，而且是分层的。这不是风格问题，是有原因的。

先说结论，再看图：

- **最上层是 `group`**：把若干产物聚合，供上级引用；
- **中间是 `ohos_*_library` / `ohos_executable`**：真正的产物，链接、安装都发生在这里；
- **底层是 `source_set`**：只汇总源文件，不产出 `.a` 或 `.so`，用来实现"多份产物共享同一批源"。

![图 2｜一个部件的 target 三层结构](https://i-blog.csdnimg.cn/direct/8410a8dc5a1d4932a02accd301102c68.png)

为什么要设第三层？设想一个部件同时要提供一个 `.so`（给运行时用）和一个静态库（给某个只支持静态链接的模块用），两者源文件完全相同。如果直接把源文件写两遍，会出现两种风险：一是两边漏改不同步，二是同一批文件被编两次造成重复符号。

`source_set` 就是解这个的：源文件声明一次，两个产物都 `deps` 它。GN 内部知道"这批源已经被编译过"，不会重复编译，最终链接时也不会重复符号。

理解这一层，你才能明白为什么很多部件的 `BUILD.gn` 里，`sources` 写在 `source_set` 里而不是直接写在 `.so` 里。也才能明白为什么"改了这个文件，怎么两个产物都重编了"——因为它们共享同一个 `source_set`。

### 7.2 一个真实的形状

以图形部件为例，它的 `BUILD.gn` 大致是这种形状（结构示意，不逐字对）：

```gn
# 第一层：源集合
ohos_source_set("graphic_2d_sources") {
  sources = [ "src/render_service.cpp", "src/rs_node.cpp", ... ]
  include_dirs = [ "include", "src" ]
  deps = [ "//base/hiviewdfx/hilog:hilog" ]
}

# 第二层：产物
ohos_shared_library("graphic_2d") {
  deps = [ ":graphic_2d_sources" ]
  external_deps = [ "ipc:ipc_core", "window_manager:window_manager" ]
  install_images = [ "system" ]
  relative_install_dir = "lib64"
  part_name = "graphic_2d"
  subsystem_name = "graphic"
}

# 第三层：对外入口
group("graphic") {
  deps = [ ":graphic_2d" ]
}
```

三层的分工非常清楚：`sources` 只管"有哪些文件"，产物只管"怎么链接、装到哪"，`group` 只管"对外叫什么名字"。

这里有个细节值得注意：`part_name` 和 `subsystem_name` 是 7.0 里非常关键的两个字段。它们不参与编译，只参与**安装清单的生成**。写错了不会编译失败，但会导致打包时文件被丢进错误的分区，或者干脆不被打包。这类错误的症状是"编过了，镜像里没有"，排查起来很费劲。所以看到这两个字段，一定要和 `bundle.json` 里的 `name`、`subsystem` 对齐。

### 7.3 依赖的两个方向

GN 的图是有向的，方向从"消费者"指向"被消费者"。也就是说 `A deps B` 这个箭头，A 在上、B 在下。GN 在生成时按这个方向做拓扑排序，Ninja 按逆序执行——**先编被依赖的，再编依赖它的**。

由此产生两个不同的查询需求，必须分清：

- **向下查：这个 target 依赖了谁？** 这是 `deps` 的方向，回答"它能不能编过、缺什么"。
- **向上查：谁依赖了这个 target？** 这是反向边，回答"我改它会影响谁"。

GN 默认只存向下查的索引（因为它只需要这个来生成）。向上查要靠 `gn desc` 的 `--tree` 反向遍历，或者直接 grep 所有 `BUILD.gn` 找谁写了这个路径。

第二个需求在实际改代码时更常用。因为"我改了一个公共库，要不要全量重编"这个问题的答案，就在向上查的结果里。如果有一百个部件依赖它，那基本等于全量；如果只有三个，那三分钟就完事。

### 7.4 工具链（toolchain）这层"看不见的结构"

还有一个常被忽略的维度：**同一个 target 可能被不同工具链编译多次。**

标准系统里至少有这几套：目标设备工具链（arm64）、主机工具链（给编译期用的工具，比如资源打包器）、以及可能的 32 位兼容工具链。GN 的写法是 `target` 嵌套在 `toolchain` 语境下，默认用当前工具链，需要跨工具链时显式写。

这解释了一个很常见的困惑：**为什么 `build.ninja` 里同一个源文件出现了两次？** 因为它被两套工具链各编了一次，产出到不同目录。这不是重复劳动，是必要的——主机工具链编出来的可执行文件是给构建过程本身用的，跑在 x86 上，不能和设备上的 arm64 二进制混用。

知道这层结构，你在 grep `build.ninja` 时就不会被"同一个文件出现多次"搞晕。

---

## 8 关键文件逐段走读

这一节挑三个最该读的文件，把它们的结构和关键段落过一遍。不逐行翻译，只讲"这段在管什么、为什么这么写"。

### 8.1 `build/config/BUILDCONFIG.gn`

它是 GN 的"宪法"，全局只被解释一次。内容可以分成四块：

**第一块：工具链声明。** 定义 `default_toolchain`，告诉 GN"默认用哪套工具链编译"。这一块决定了后面所有 target 的编译命令长什么样。

**第二块：默认配置集合。** 一系列 `config`，比如 `default_compiler_configs`（编译选项）、`default_include_dirs`（全局头文件路径）。每个 target 会自动继承这些配置，不需要自己写。

**第三块：`set_defaults`。** 给目标类型设默认值，比如所有 `ohos_shared_library` 默认开 `-fPIC`。这是"约定优于配置"的落地方式——大部分 target 不用写编译选项，因为默认值已经是对的。

**第四块：条件分支。** 根据 `target_cpu`、`is_debug` 之类的参数切换不同的配置组，比如 debug 加 `-g`、release 加 `-O2` 并 strip。

读这一段的收益很高：你所有"这个编译选项是谁加的"的疑问，答案大多在这里。而且它很短，十分钟能看完。

### 8.2 `build/templates/` 下的 `ohos_*` 模板

`BUILD.gn` 里写的 `ohos_shared_library` 不是 GN 原生的目标类型，是 OpenHarmony 自己封装的模板。模板定义在 `build/templates/` 下，本质是"往原生 `shared_library` 上套一层默认值"。

套了哪些默认值？主要是四类：

- **编译选项**：`-fPIC`、`-fvisibility=hidden`（默认隐藏符号，只导出显式标记的）、C++ 标准版本；
- **链接选项**：`--no-undefined`（有未定义符号就报错，防止运行时才炸）、`-Wl,-z,now`；
- **安装属性**：`part_name`、`subsystem_name`、`install_images` 的默认推导；
- **版本脚本**：导出符号的白名单控制，避免内部符号泄漏成 ABI。

这里最有价值的是 `-fvisibility=hidden` 和 `--no-undefined` 这两个。前者是 ABI 纪律：不显式导出就不导出，防止内部实现变成事实上的公共接口。后者是链接期纪律：少写 `deps` 会在链接时立刻报错，而不是等到设备上运行时才崩。

这也是为什么 OpenHarmony 的部件在"少写依赖"这件事上比一般项目更敏感——模板把检查前移了，任何遗漏都跑不掉。

### 8.3 `external_deps` 的解析过程

`external_deps = [ "ipc:ipc_core" ]` 这行看上去是"字符串"，但它怎么变成一个真实路径？

解析链是这样的：

1. GN 阶段读到 `external_deps`，把它当作普通字符串数组；
2. 模板里有一段逻辑，按 `子系统:部件` 的格式拆开；
3. 查一张由 preloader 生成的映射表（部件名 → 仓库路径 + target 名）；
4. 拼成 `//foundation/communication/ipc:ipc_core` 这种形式；
5. 塞进真正生效的 `deps` 列表。

所以 **`external_deps` 能不能解析成功，取决于 preloader 那张表里有没有这个部件。** 如果某个部件没被产品选中，它的条目就不在表里，`external_deps` 写它会在 GN 阶段报"找不到"。

这条链路解释了两个现象：

- 为什么"单独编某个 target 时 GN 报缺部件，全量编却没事"——因为单独编时你可能用了不同的 args，导致部件清单不同；
- 为什么"跨子系统加依赖要先改 `bundle.json`"——因为映射表是从 `bundle.json` 里生成的，光在 `BUILD.gn` 写 `external_deps` 不够。

### 8.4 三段代码放在一起看

把上面三块拼起来，就是一次典型的"依赖声明如何变成链接参数"：

声明（`BUILD.gn`）→ 翻译（模板 + 映射表）→ 生效（`deps` + 链接命令）。

任何一环断了，症状都不一样：

- 声明错（拼错名字）：GN 阶段报找不到；
- 翻译断（部件没被选中）：GN 阶段报找不到；
- 生效错（漏写 `deps`）：链接阶段报未定义符号。

三种错误的"发生时机"就是最好的诊断线索。看报错出现在哪个阶段，就能定位断在哪一环。

---

## 9 三条调试命令，解决八成构建问题

### 9.1 `gn desc`：查一个 target 的全部事实

```
gn desc out/wukong100 //foundation/graphic/graphic_2d:graphic_2d
```

输出会列出这个 target 的：类型、源文件、依赖、编译选项、输出路径。加上 `--tree` 会递归展开整棵依赖子树。

这是"这个 target 到底依赖了什么"的标准答案。比读 `BUILD.gn` 可靠，因为 `BUILD.gn` 里有模板、有条件分支，你算不准最终结果；`gn desc` 给的是**展开后的实际结果**。

常用变体：

- `gn desc out/wukong100 <target> deps --tree`：只看依赖树；
- `gn desc out/wukong100 <target> sources`：只看源文件列表；
- `gn desc out/wukong100 <target> visibility`：查谁能依赖它。

### 9.2 `gn args --list`：查所有可用参数

```
gn args out/wukong100 --list
```

会列出所有 `declare_args` 声明的参数，附带默认值和说明。这是"有哪些开关可以调"的权威来源，比翻文档快。

`--list` 加具体名字可以只看一个：

```
gn args out/wukong100 --list=is_debug
```

### 9.3 `ninja -t`：查施工图的内部结构

`-t` 是 Ninja 的"工具箱"模式，常用四个：

- `ninja -t targets`：列出所有 target；
- `ninja -t query <target>`：查这个节点的输入和输出，回答"它依赖什么、被谁依赖"；
- `ninja -t deps <output>`：查一个产物依赖了哪些头文件；
- `ninja -t graph <target> | dot -Tsvg`：导出依赖图，可视化。

第三个特别有用。当你怀疑"改了这个头文件为什么没重编"，`-t deps` 能直接告诉你 Ninja 认为这个 `.o` 依赖哪些头文件——如果那个头文件不在列表里，就说明依赖没被正确记录。

### 9.4 第四招：grep `build.ninja`

```
Select-String -Path out/wukong100/build.ninja -Pattern "foo.cpp"
```

直接搜文件名，会看到包含它的 `build` 语句，那行里写着完整的编译命令行、输出路径、依赖列表。

这招的好处是**不经过任何抽象层**，看到的就是编译器实际收到的命令。想知道"这个文件用了哪些宏、哪些 include 路径"，看这里最直接。

缺点是 `build.ninja` 很大，全文件搜索会慢，但配合精确的文件名通常几秒就出结果。

### 9.5 四招的分工

给一张对照表，遇到问题时按症状选：

| 你的问题 | 用哪招 |
|---|---|
| 这个 target 依赖了谁 | `gn desc --tree` |
| 谁依赖了我 | grep 全仓 `BUILD.gn` + `gn desc` 反向 |
| 有哪些参数可调 | `gn args --list` |
| 为什么改了头文件没重编 | `ninja -t deps` |
| 这个文件编的时候用了什么宏 | grep `build.ninja` |
| 编出来的东西装到哪个分区 | 看 `install_images` + `gn desc` 的 outputs |

---

## 10 九个坑，按踩到的概率排序

### 10.1 改了 `BUILD.gn` 但没重生成

症状：`ninja` 说"no work to do"，但你的新文件确实没编进去。

原因：Ninja 认为 `build.ninja` 比 `BUILD.gn` 新。这种情况出现在你手动改完文件后没让 Ninja 感知到，或者时间戳被工具改乱了。

解法：删 `out/<product>/build.ninja` 后重跑 GN，或者重新执行一次 `build.sh`（它会重跑 GN）。

### 10.2 新加的 `.so` 没进镜像

症状：编译成功，`out/` 里能找到 `.so`，镜像里没有。

原因：没写 `install_images`，或者 `part_name` 写错了导致归到了不存在的部件。

解法：检查 `install_images`、`relative_install_dir`、`part_name` 三个字段，然后重跑打包。

### 10.3 链接报未定义符号

症状：编译全过，链接时 `undefined reference to xxx`。

原因：`deps` 漏了。GN 不检查符号，只按你给的依赖排链接顺序。

解法：找到提供这个符号的库，把它加到 `deps`（同仓）或 `external_deps`（跨子系统）。注意如果跨子系统，还要改 `bundle.json`。

### 10.4 全量重编，明明只改了一个参数

症状：改了个 `args.gn` 里的开关，两小时白等。

原因：`.ninja_log` 记录的是"命令行哈希"，命令行变了全部失效。

解法：这是正常行为，不是 bug。要避免就分批改参数，一次改完再编。

### 10.5 `-j` 给太多，OOM

症状：`cc1plus: out of memory`，或者系统开始卡。

原因：并行度过高，尤其是有几个大 `.cpp` 时。

解法：降 `-j`。经验值是 16G 内存给 8，32G 给 16，别贪。

### 10.6 部件没被选中，但代码里有

症状：grep 能找到代码，但编出来的东西里没有这个部件。

原因：产品 `config.json` 里没列它，或者 `adapted_system_type` 不匹配。

解法：查 `vendor/revoview/wukong100/config.json` 和该部件的 `bundle.json`。

### 10.7 头文件找不到

症状：`fatal error: xxx.h: No such file or directory`。

原因：`include_dirs` 漏了，或者依赖的库用了 `public_configs` 而你没 `deps` 它（`public_configs` 里的 include 路径只对依赖者生效）。

解法：优先加 `deps`（让被依赖方的公开头文件路径自动传过来），而不是硬加 `include_dirs`。后者是绕过机制，会让依赖关系失真。

### 10.8 两个 target 重复定义符号

症状：链接报 `multiple definition of xxx`。

原因：同一个源文件被两个 target 各编了一次，或者 `source_set` 用错了地方。

解法：检查是否有重复的 `sources` 声明，或者把共享部分收敛到一个 `source_set` 里。

### 10.9 编 32 位和 64 位混了

症状：链接时报架构不匹配。

原因：某些预编译库（`prebuilts` 或三方 `.a`）只有一种架构，而你编了另一种。

解法：确认 `target_cpu` 与你依赖的预编译库架构一致。7.0 标准系统以 arm64 为主，遇到只提供 armeabi-v7a 的三方库要单独处理。

---

## 11 7885 这条路径上的构建差异

### 11.1 一切都是"产品参数"决定的

`wukong100` 不是特例，它只是 `--product-name` 的一个取值。构建系统的所有行为都由这个取值连带出来：读哪个 `config.json`、选哪些部件、用哪套板级配置、产物落到哪个目录。

所以"7885 的构建和别的板子有什么不同"这个问题，答案几乎全是"配置不同"，而不是"构建系统不同"。构建系统本身是全产品共用的。

### 11.2 与板子相关的四个位置

真正和 `wukong100` 绑定的，只有四处：

- `vendor/revoview/wukong100/config.json`：选了哪些子系统、哪些部件；
- `device/board/revoview/wukong100/`：板级配置、分区表、启动参数；
- `device/soc/unisoc/`：芯片相关的编译定义、HAL 实现路径；
- `build/config/...` 里可能的产品级覆盖（少见）。

前两个决定"编什么、打成什么形状"，第三个决定"芯片相关的代码从哪来"。

### 11.3 一个 7885 特有的观察点

P7885 支持统一渲染模式，这意味着渲染相关的构建可能有两套产物：一套走传统分离渲染路径，一套走统一渲染路径。体现在构建上，通常是同一个部件下不同的 target，或者由 `args.gn` 的一个开关切换。

**这是排查"渲染行为和预期不一致"的一个隐藏线索**：先确认你编出来的是哪一套，再谈代码逻辑。构建选错分支，后面所有调试都是白费。

### 11.4 板级编译的常见断点

改板级相关代码时，最容易断在两处：

**第一处：分区表。** 改了 `install_images` 但分区表里没有对应分区，打包会失败或者文件被丢。7.0 增加了 `sys_prod`、`vendor_prod`、`chip_prod` 三套分区，板级配置要跟着更新。

**第二处：芯片侧的头文件路径。** 板级代码引用芯片侧定义时，路径是硬编码的（`device/soc/unisoc/...`），芯片仓换了目录结构就会断。这类错误在 GN 阶段不一定报，可能拖到编译才炸。

---

## 12 一套可复用的构建工作流

把前面所有内容压成一条日常流程，七步：

**第一步：确认图是对的。** 改代码前先确认 `out/<product>/build.ninja` 存在且比最近的 `BUILD.gn` 新。不放心就跑一次 GN。

**第二步：只想验证编译，就编单 target。** `ninja -C out/wukong100 <target>`，两分钟出结果。

**第三步：要看完整效果，才跑打包。** 全量 `build.sh` 是最后一步，不是每改一行都跑。

**第四步：报错先看阶段。** GN 报错查配置和 `bundle.json`；链接报错查 `deps`；编译报错查头文件和宏。

**第五步：不确定依赖关系，用 `gn desc`。** 别靠读 `BUILD.gn` 猜，模板展开后的结果才算数。

**第六步：改了 `BUILD.gn` 或 `bundle.json`，一定重跑 GN。** 这是最容易忘、也最容易白等两小时的一步。

**第七步：新产物没进镜像，查 `install_images`。** 编译成功和装进镜像，是两件事。

这七步的顺序不是随便排的，它遵循一个原则：**从便宜的操作到贵的操作。** 编单 target 是分钟级，打包是小时级。先做便宜的验证，能省下大量无谓等待。

### 12.1 三条自检口令

把这套流程压成三句能背下来的话，贴在显示器边上：

**"图新不新？"** 动手之前问一句。`BUILD.gn` 和 `bundle.json` 有没有动过？动过就先让 GN 重跑，不要指望 Ninja 帮你猜。

**"我编的是哪一个？"** 每次 `ninja` 都明确指定 target，不要图省事跑全量。明确目标还有个副作用好处：你会因此更清楚自己改的代码属于哪个部件，这本身就是一种自我校验。

**"错在哪一棒？"** 看到报错先分类：配置、编译、链接、打包。四类问题对应四种解法，跳类去试只会浪费时间。

这三句话覆盖了日常九成的构建困惑。剩下那一成，就需要具体读代码了——那是后面几篇的事。

---

## 13 这一篇要带走的三句话

**第一句：构建系统不是"编译器的集合"，是"图的生成与执行"。** GN 生成图，Ninja 执行图，preloader 提供输入，打包消费输出。理解这四个角色，比记住任何命令都值。

**第二句：所有"改一行不生效"的问题，本质都是"图没更新"。** 图更新有三个触发点：`BUILD.gn` 变了、`bundle.json` 变了、`args.gn` 变了。三者之外，源文件变化只会重跑节点，不重算图。

**第三句：报错的阶段就是诊断的线索。** GN 阶段报错=配置问题；编译阶段报错=代码或头文件问题；链接阶段报错=依赖声明问题；打包阶段报错=安装属性问题。四类问题，四种解法，不要混着试。

再补一句：**这个框架不只适用于 OpenHarmony。** 任何"生成式构建"（GN、Bazel、Meson）都是同一套逻辑——先算图、再执行。你在这一篇学到的东西，换个项目照样能用，只是工具名变了。
