# 02｜仓库全景与源码目录解剖

> 系列：《OpenHarmony 7.0 源码走读》第 02 篇
> 基线：OpenHarmony-7.0-Release｜设备：展锐 P7885（board `revoview/wukong100`）｜产品配置里的 `api_version` 是 8，见第 01 篇
> 定位：把第 01 篇的"地图"变成你硬盘上的目录树。读完你应该能在 30 秒内判断一个需求该去哪个一级目录。

---

## 0 先说结论

520 个仓看着乱，其实只有三条规律：

**规律一：前缀即归属。** `base/` 是系统基础服务，`foundation/` 是框架与核心能力，`device/` 是板级，`vendor/` 是产品级，`kernel/` 是内核，`third_party/` 是三方库，`arkcompiler/` 是运行时。看到路径前缀，就知道它属于哪一层。

**规律二：后缀即角色。** `_lite` 是轻量版，`_framework` 是框架层，`_service` 是服务层，`_napi` 是跨语言桥，`_core` 是核心实现，`_adapter` 是适配层。看到后缀，就知道打开之后该从哪个目录入手。

**规律三：manifest 决定你下什么。** 全量仓库上百 GB，但做开发根本不需要全下。manifest 按 group 分组，`repo sync` 时按组拉取，能省掉一大半。

这三条规律立住，找代码的时间能从半天压缩到几分钟。

---

## 源码落点（OpenHarmony-7.0-Release）

默认清单把 remote 锁在 gitcode，revision 是 OpenHarmony-7.0-Release，再包含 ohos.xml 和 chipsets/all.xml。

路径：`manifest/default.xml`

```xml
-->
<manifest>
  <remote fetch="https://gitee.com/openharmony" name="origin" review="https://openharmony.gitee.com/openharmony/"/>
  <remote fetch="https://gitcode.com/openharmony" name="gitcode" review="https://gitcode.com/openharmony/"/>
  <default remote="gitcode" revision="OpenHarmony-7.0-Release" sync-j="4"/>

  <include name="ohos/ohos.xml"/>
  <include name="chipsets/all.xml"/>
</manifest>
```

这是 OpenHarmony-7.0-Release 上该文件的原文。

## 1 源码怎么到你的硬盘上

### 1.1 repo 是什么，为什么用它

OpenHarmony 不是一个 Git 仓，是**上百个 Git 仓的组合**。这种多仓结构有一个绕不开的问题：版本怎么对齐？

如果各自 pull，很容易出现 A 仓是 7 月版本、B 仓是 9 月版本，编出来一堆符号找不到。`repo` 就是干这个的：它用一个 manifest 仓记录"这条分支下，每个子仓应该停在哪个 commit"，`repo sync` 时按清单一次性对齐。

所以有三件事必须分清：

- **manifest 仓**：只放清单文件，很小
- **清单文件**：`*.xml`，一个 `<project>` 对应一个子仓，带 `name`（仓库名）、`path`（落盘路径）、`groups`（分组）
- **子仓**：真正的代码

### 1.2 拉取命令与分支

```bash
# 装好 repo 后，在空目录里执行
repo init -u https://gitcode.com/openharmony/manifest.git \
          -b OpenHarmony-7.0-Release \
          --no-repo-verify

# 全量同步（首次会很久）
repo sync -c -j8 --no-tags
```

三个参数不要省：

- `-b OpenHarmony-7.0-Release`：锁定分支。不写默认走 master，文章里的路径立刻对不上
- `-c`：只拉当前分支，不拉所有分支，省一半空间
- `--no-tags`：不拉标签，再省一部分

**repo 常用命令，五个就够：**

| 命令 | 作用 |
| --- | --- |
| `repo init` | 初始化，指定 manifest 与分支 |
| `repo sync` | 按清单同步/续传 |
| `repo forall -c 'git ...'` | 在所有子仓执行同一命令（批量切分支、批量清理） |
| `repo status` | 看所有子仓的改动状态 |
| `repo start` / `repo branch` | 在子仓上建/切工作分支 |

**一个习惯**：改代码前先 `repo start <分支名> --all`，避免改到一半发现所有子仓都在游离 HEAD 上。

### 1.3 按组下载：这是最省钱的一步

manifest 里的每个 `<project>` 都带 `groups` 属性。7.0 的组名带 `ohos:` 前缀，不是裸的 `standard`。`ohos/ohos.xml` 里随处可见：

```xml
<project groups="default,ohos:standard,ohos:system"
         name="arkui_ace_engine"
         path="foundation/arkui/ace_engine"
         revision="OpenHarmony-7.0-Release"/>
```

组名还有 `ohos:mini`、`ohos:small`、`ohos:chipset`，以及仓颉那组 `cangjie`。`repo sync -g` 按组名精确匹配，写成 `standard` 对不上 `ohos:standard`。

```bash
# 只拉默认组 + 标准系统组
repo sync -c -g default,ohos:standard -j8 --no-tags
```

实际效果：全量百 GB 量级，按组拉到 30–50 GB 就够开发标准系统了。硬盘小的话这一步能救命。

### 1.4 一个容易踩的坑

`repo sync` 中途断了，不要直接重来。先 `repo sync` 一次续传，再考虑 `repo forall -c 'git gc'` 清理。直接删目录重拉，时间成本是几小时。

另一个坑：**同步完不要马上编译**。先确认 `build/prebuilts_download.sh` 需要的预编译产物是否齐全——缺 `prebuilts` 会在 `gn gen` 阶段报找不到编译器，报错信息还很不直观。

### 1.5 硬盘、内存与体积规划

这一节是纯经验，但能省你半天折腾。

**体积三块**：

| 部分 | 量级 | 说明 |
| --- | --- | --- |
| 源码 | 百 GB 量级（全量）；按组拉取可降到 30–50 GB | 三方库和大二进制占大头 |
| `out/` 编译产物 | 30–60 GB | 中间产物占多数，镜像是小头 |
| ccache | 20 GB 起，可配到 50 GB | 开了 ccache 二次编译快很多，但要留空间 |

**结论**：准备 **500 GB 可用空间**是舒服的配置，300 GB 是下限。低于 200 GB，编到一半会因磁盘满失败，而且报错往往指向别的地方，很难查。

**内存**：16 GB 能编，32 GB 舒服。链接阶段（尤其是大 `.so`）吃内存，8 GB 会频繁 swap，编译时间翻倍。

**inode**：源码小文件极多，某些文件系统（尤其容器默认配置）inode 不足会报"设备空间不足"但 `df` 显示还有空间。遇到这种诡异报错，先查 `df -i`。

**一个实用建议**：源码、`out/`、ccache 放在同一块盘的不同目录，不要跨盘。跨盘会让 ninja 的依赖时间戳判断变慢，增量编译明显变卡。

---

## 2 一级目录解剖：按 7.0 清单上的路径讲

![图 1｜源码目录树与归属](https://i-blog.csdnimg.cn/direct/22ee56e3f077477b8cb89eebf2d6cca7.png)

> 图 1：一级目录树。每个一级目录下面只列 3–5 个代表性子目录，实际数量更多，但这几个覆盖了九成使用场景。

`ohos.xml` 的 `path` 第一段一共 18 种：`third_party`、`foundation`、`base`、`applications`、`test`、`developtools`、`kernel`、`commonlibrary`、`arkcompiler`、`drivers`、`domains`、`interface`、`ide`、`build`、`docs_cangjie`、`productdefine`、`docs`、`napi_generator`。芯片清单再补上 `device/` 和 `vendor/`。根上没有 `arkui/`。`prebuilts/` 由 `build/prebuilts_download.sh` 下载，`out/` 是编译产物，都不是 git 仓。

下面逐个讲天天会打开的目录。每个目录给三样东西：**它管什么、典型仓库、你什么时候会来这**。

### 2.1 `applications/` —— 系统应用

**管什么**：随镜像预置的系统应用，桌面、设置、状态栏、图库、相机、联系人、短信、通话、文件管理、时钟、计算器……

**典型仓库**：`launcher`、`settings`、`systemui`、`photos`、`camera`、`contacts`、`sms`、`call`、`filemanager`、`clock`

**什么时候来**：改桌面布局、加一个预置应用、改状态栏样式、调系统应用的默认行为。7.0 对 7885 同步更新了这批预置应用，这里是最容易看到效果的地方。

**易混淆点**：`applications/` 里的是**系统应用**，和你的 HAP 应用不是一回事。系统应用有更高权限，代码在系统仓里，不是独立安装的。

### 2.2 `foundation/arkui/` —— UI 框架

**管什么**：声明式 UI 框架。`ace_engine` 是标准系统的核心，包含前端、组件、布局、动画、绘制录制。

**典型仓库**（路径都在 `foundation/arkui/` 下，不是根目录）：

```xml
<project name="arkui_ace_engine" path="foundation/arkui/ace_engine" groups="default,ohos:small,ohos:standard,ohos:system"/>
<project name="arkui_ace_engine_lite" path="foundation/arkui/ace_engine_lite" groups="default,ohos:mini,ohos:small"/>
<project name="arkui_ui_lite" path="foundation/arkui/ui_lite" groups="default,ohos:mini,ohos:small,ohos:standard,ohos:system"/>
```

**什么时候来**：改组件行为、查布局算法、看绘制指令怎么生成。

**易混淆点**：7.0 没有根目录 `arkui/`。标准实现和 lite 实现都在 `foundation/arkui/`。认 `path`，不要按旧分支记成两个根。

### 2.3 `arkcompiler/` —— 运行时

**管什么**：ArkTS 的编译与运行。字节码生成、解释执行、JIT、GC。

**典型仓库**：`ets_runtime`（ArkTS 运行时）、`runtime_core`（运行时核心）、`ets_frontend`（前端编译器）、`toolchain`

**什么时候来**：查应用启动慢、GC 停顿、字节码格式。第 24、25 篇。

**易混淆点**：它和 `arkui` 是两件事。`arkcompiler` 管"代码怎么跑"，`arkui` 管"界面怎么画"。

### 2.4 `base/` —— 系统基础服务（最容易低估的目录）

**管什么**：一批"操作系统级"的基础服务。启动、日志与 DFX、电源、安全、帐号、认证、位置、传感器、通知、电话、全球化、无障碍、文件、升级、输入法、多模输入、资源调度。

**典型子目录**：

| 子目录 | 管什么 | 代表仓库 |
| --- | --- | --- |
| `startup` | 开机与进程孵化 | `init`、`appspawn` |
| `hiviewdfx` | 日志、故障、打点、trace | `hilog`、`faultloggerd`、`hisysevent` |
| `security` | 权限、密钥、设备认证 | `access_token`、`huks`、`device_auth` |
| `powermgr` | 休眠唤醒、电池、亮度 | `power_manager`、`battery_manager` |
| `account` | 多用户与帐号 | `os_account` |
| `useriam` | 人脸、指纹、锁屏认证 | `user_auth_framework` |
| `multimodalinput` | 触摸、按键、鼠标事件 | `input` |
| `miscservices` | 输入法框架 | `inputmethod` |
| `resourceschedule` | 进程分组、调度策略、温控 | `resource_schedule_service` |
| `telephony` | 通话、SIM、蜂窝 | `core_service`、`sms_mms` |
| `global` | 资源管理与国际化 | `resource_management`、`i18n` |
| `location` | 定位融合 | `location` |
| `sensors` | 传感器上报 | `sensor` |
| `notification` | 通知发布与展示 | `notification` |
| `filemanagement` | 沙箱、公共目录 | `file_api` |
| `update` | 升级包与升级流程 | `updater` |
| `theme` | 主题与壁纸 | `theme_manager` |

**什么时候来**：几乎所有"系统行为"的问题都在这里。开机慢 → `startup`；日志丢 → `hiviewdfx`；权限被拒 → `security`；触摸不灵 → `multimodalinput`。

**易混淆点**：`base/` 不是"基础库"，是"基础服务"。基础库在 `commonlibrary/`。

### 2.5 `commonlibrary/` —— 公共基础库

**管什么**：C/C++ 的公共工具库。字符串、容器、线程池、内存池、JSON、文件工具。

**典型仓库**：`c_utils`、`cpp_utils`、`ets_utils`、`utils_lite`、`memory`

**什么时候来**：写代码时找工具函数；查某个宏定义从哪来。

**易混淆点**：它和 `third_party/` 的分工是"自己的"vs"别人的"。`commonlibrary` 是 OpenHarmony 自研的公共库，`third_party` 是引入的开源库（musl、skia、openssl 等）。

### 2.6 `build/` —— 构建框架

**管什么**：GN 模板、编译配置、构建脚本、镜像打包。

**典型子目录**：`config`（全局编译配置）、`templates`（`ohos_shared_library` 等模板）、`hb/services/loader.py`（bundle.json 加载，没有 `build/loader/` 这个目录）、`ohos`（镜像与打包）、`hb`（构建入口）、`build_scripts/build.sh`（根目录 `./build.sh` 的链接目标）

**什么时候来**：加一种新的 target 类型、改全局编译选项、查镜像怎么打包。第 07–14 篇全在这。

**易混淆点**：`build/` 是**框架**，不是**产物**。产物在 `out/`。

### 2.7 `developtools/` —— 开发与调试工具

**管什么**：hdc、syscap 工具、资源打包工具、性能分析、调试工具。

**典型仓库**：`hdc`、`syscap_tool`、`restool`、`profiler`、`ark_tools`

**什么时候来**：查 hdc 为什么连不上、看资源怎么编译、性能工具怎么用。第 52 篇。

### 2.8 `device/` —— 芯片与板级适配

**管什么**：分两层。`device/board/` 是板卡级（板子怎么配、分区怎么划、外设怎么接），`device/soc/` 是芯片级（SoC 初始化、时钟电源、外设基址）。

**典型路径**：

```
device/board/revoview/wukong100     ← 7885 这块板
device/soc/unisoc            ← 展锐芯片
```

**什么时候来**：移植新板子、调分区、改板级配置、加板载外设。第 89、90 篇。

**易混淆点**：`device/` 和 `vendor/` 常被混。**`device` 是"这块板有什么"，`vendor` 是"这个产品要什么"。**

### 2.9 `docs/` —— 官方文档

**管什么**：开发指南、API 参考、子系统 readme、版本说明。

**典型路径**：`zh-cn/device-dev`（设备开发）、`zh-cn/application-dev`（应用开发）、`zh-cn/readme`（各子系统简介）、`zh-cn/release-notes`（版本说明）

**什么时候来**：**每个子系统开篇前必看**。`readme` 里的子系统简介是官方对职责的权威定义，比任何二手文章都准。

**易混淆点**：`docs` 里的内容也是代码仓的一部分，会随版本更新，比官网网页版更及时。

### 2.10 `drivers/` —— 驱动

**管什么**：HDF 框架 + 外设驱动实现 + 驱动接口定义。

**典型仓库**：`hdf_core`（框架）、`peripheral`（外设驱动：display、input、audio、camera、sensor 等）、`interface`（HDI 接口定义）

**什么时候来**：写驱动、查 HDI 接口、看某个外设怎么被加载。第 84–88 篇。

### 2.11 `foundation/` —— 框架与核心能力

**管什么**：应用模型、图形、窗口、多媒体、通信、数据、包管理、SA 管理。

**典型子目录**：

| 子目录 | 管什么 | 代表仓库 |
| --- | --- | --- |
| `ability` | 应用模型、生命周期、任务栈 | `ability_runtime`、`ability_base` |
| `arkui` | UI 框架 | `ace_engine` |
| `graphic` | 图形与渲染 | `graphic_2d` |
| `window` | 窗口管理 | `window_manager` |
| `multimedia` | 音视频、相机 | `audio_framework`、`media_framework`、`camera_framework` |
| `communication` | 软总线、网络、WiFi、蓝牙 | `dsoftbus`、`netmanager`、`wifi` |
| `distributeddatamgr` | 分布式数据 | `distributeddata`、`kv_store` |
| `bundlemanager` | 包管理 | `bundle_framework` |
| `systemabilitymgr` | SA 管理与 IPC | `samgr`、`ipc_core` |
| `ai` | 智能能力 | `ai_engine` |
| `web` | WebView | `web_webview` |
| `deviceprofile` | 设备信息 | `device_info` |

**什么时候来**：这是全系列出现频率最高的目录。渲染在 `graphic`，跨进程在 `systemabilitymgr`，应用模型在 `ability`。

### 2.12 `kernel/` —— 三套内核

**管什么**：`linux`（标准系统）、`liteos_a`（小型）、`liteos_m`（轻量）。

**什么时候来**：改内核配置、看补丁集、调驱动接口。第 81–83 篇。

**易混淆点**：`kernel/linux` 不是完整的 Linux 源码树，是"OpenHarmony 的适配层 + 补丁 + 配置"，真正的内核代码在它引用的上游版本里。

### 2.13 `prebuilts/` —— 预编译产物

**管什么**：编译器（clang/gcc）、Python、Node.js、构建工具链。

**什么时候来**：编译报"找不到编译器"时来这里确认是否下载完整。**平时不要改，也不要删。**

### 2.14 `test/` —— 测试

**管什么**：`xts`（兼容性测试套件）、`arkxtest`（ArkTS 测试框架）、单元测试。

**什么时候来**：想给部件加用例、跑兼容性测试。第 54 篇。

### 2.15 `third_party/` —— 三方库

**管什么**：musl（C 库）、skia（2D 图形）、openssl（加密）、libuv、ffmpeg、icu、freetype、json……

**什么时候来**：查某个底层能力是哪个库提供的。

**易混淆点**：**这些不要改**。改了没法维护，也过不了门禁。需要定制就走 `*_adapter` 或打补丁的正式流程。

### 2.16 `vendor/` —— 产品配置

**管什么**：产品的"点菜单"。这个产品要哪些子系统、哪些部件、开哪些特性。

**典型路径**：`vendor/revoview/wukong100/config.json`

**什么时候来**：加部件、裁功能、改产品名。第 35 篇。

### 2.17 `productdefine/` —— 子系统与部件的定义表

**管什么**：`common/subsystems/` 下每个子系统一个 json，定义这个子系统包含哪些部件、每个部件的规格。

**什么时候来**：想知道"图形子系统到底包含哪些部件"，查这里最快。

**易混淆点**：它和 `vendor` 的区别是"全集 vs 选中"。`productdefine` 是所有可选部件，`vendor` 是当前产品选了什么。

### 2.18 两个特殊目录：`out/` 与 `interface_sdk-js/`

这两个不在上面 14 个之列，但天天会碰到。

**`out/`：编译产物，不是源码。**

它由构建系统生成，不进 Git。结构大致是：

```
out/wukong100/
├── obj/                 ← 中间产物（.o、.ninja），占空间大头
├── packages/phone/
│   ├── images/          ← 最终镜像，烧录用的就是这里
│   └── ...
└── ...                  ← 各模块的库与可执行文件
```

**三条纪律**：可以随时删；删了要重新全编；不要在这个目录里改任何东西（下次编译就被覆盖）。

**`interface_sdk-js/`：应用能看到的 API 声明。**

TS 的 `.d.ts` 声明在这里，它是"应用看到的 OpenHarmony"的源头。你在应用里写的 `import display from '@ohos.display'`，声明就来自这里。

**为什么值得单独提**：读系统能力时，从"应用怎么调"切入是最快的。打开 `interface_sdk-js` 找接口声明，能直接看到参数、返回值、错误码，然后顺着接口名往下找 NAPI 与 SA（第 9.4 节的方法）。

**易混淆点**：`interface_sdk-js` 只有声明，没有实现。别在这里找逻辑。

---

## 3 `base/` 和 `foundation/` 到底怎么分

这是被问得最多的问题，因为两边都放了一堆 `*_framework`、`*_service`。

一句话区分：**`base` 偏"系统自身的基础服务"，`foundation` 偏"给应用用的框架与核心能力"。**

具体判断三条：

**第一条，看它服务谁。** 服务"系统自己"的（开机、日志、电源、权限）在 `base`；服务"应用"的（UI、窗口、应用模型、包管理）在 `foundation`。

**第二条，看它有没有跨设备语义。** 带"分布式"的（软总线、分布式数据）在 `foundation`，因为它们是"能力"；不带分布式的系统服务（通知、电话、位置）在 `base`。

**第三条，看历史。** 有些目录是历史迁移的结果，别硬找逻辑。遇到两边都像的，直接看 `bundle.json` 的 `subsystem` 字段——那才是权威归属。

**实用记法**：

```
base      = 开机 / 日志 / 电源 / 安全 / 帐号 / 输入 / 通知 / 电话 / 位置 / 传感器 / 文件 / 升级
foundation = 应用模型 / UI / 图形 / 窗口 / 多媒体 / 通信 / 数据 / 包管理 / SA / IPC
```

背不下来也没关系，记住"`foundation` 里全是你要写渲染和应用模型时去的地方"就够了。

---

## 4 仓库分组：七类，五十个代表

分组不是官方的分类，是为了"找东西"而做的实用分组。

| 组 | 代表仓库 | 一句话 |
| --- | --- | --- |
| 内核与驱动 | `kernel_linux`、`kernel_liteos_a`、`kernel_liteos_m`、`drivers_hdf_core`、`drivers_peripheral`、`drivers_interface` | 三套内核 + 驱动框架 + 外设驱动 |
| 构建与工具 | `build`、`developtools_hdc`、`developtools_syscap`、`prebuilts_*` | 构建框架、调试工具、预编译产物 |
| 启动与基础服务 | `startup_init`、`startup_appspawn`、`hiviewdfx_hilog`、`hiviewdfx_faultloggerd`、`powermgr_power_manager`、`security_access_token`、`security_huks`、`account_os_account`、`useriam_user_auth_framework`、`multimodalinput_input`、`notification_notification`、`telephony_core_service`、`location_location`、`sensors_sensor`、`resourceschedule_resource_schedule_service` | 开机、DFX、电源、安全、帐号、输入、通知、电话、位置、传感器、调度 |
| 框架与运行时 | `ability_ability_runtime`、`arkui_ace_engine`、`arkcompiler_ets_runtime`、`arkcompiler_runtime_core`、`bundlemanager_bundle_framework`、`systemabilitymgr_samgr`、`ipc_ipc_core` | 应用模型、UI、运行时、包管理、SA、IPC |
| 图形与多媒体 | `graphic_graphic_2d`、`window_window_manager`、`multimedia_audio_framework`、`multimedia_media_framework`、`multimedia_camera_framework`、`image_image_framework` | 渲染、窗口、音频、媒体、相机、图像 |
| 连接与数据 | `communication_dsoftbus`、`communication_netmanager`、`communication_wifi`、`communication_bluetooth`、`distributeddatamgr_distributeddata`、`distributeddatamgr_kv_store`、`filemanagement_file_api` | 软总线、网络、短距、分布式数据、文件 |
| 应用与测试 | `applications_launcher`、`applications_settings`、`applications_systemui`、`applications_photos`、`test_xts`、`test_arkxtest`、`third_party_*` | 系统应用、测试套件、三方库 |

**这张表的用法**：不要背名字，记"我要找的东西属于哪一组"。渲染问题直接跳到"图形与多媒体"，权限问题跳到"启动与基础服务"。

### 4.1 子系统全表：三十余个功能域

上面按"仓库"分组，这里按"子系统"列一遍。子系统是 `bundle.json` 里的 `subsystem` 字段，也是产品配置里的分组单位。

| 子系统 | 承载仓库（代表） | 一句话职责 |
| --- | --- | --- |
| `kernel` | `kernel_linux`、`kernel_liteos_a`、`kernel_liteos_m` | 三套内核，按系统类型选 |
| `drivers` | `hdf_core`、`peripheral`、`interface` | 驱动框架、外设驱动、HDI 接口 |
| `build` | `build` | GN 模板、编译配置、镜像打包 |
| `startup` | `init`、`appspawn` | 开机解析、服务拉起、应用孵化 |
| `systemabilitymgr` | `samgr` | SA 注册、查找、生命周期 |
| `ipc` | `ipc_core` | 跨进程通信、proxy/stub、共享内存 |
| `ability` | `ability_runtime`、`ability_base` | 应用模型、生命周期、任务栈 |
| `arkui` | `ace_engine`、`ui_lite` | 声明式 UI、组件、布局、绘制录制 |
| `arkcompiler` | `ets_runtime`、`runtime_core` | ArkTS 字节码、解释执行、GC |
| `bundlemanager` | `bundle_framework` | HAP 安装、签名、权限授予 |
| `graphic` | `graphic_2d`、`graphic_surface` | 2D 绘制、渲染服务、图形内存 |
| `window` | `window_manager` | 窗口树、Surface、焦点与层级 |
| `multimedia` | `audio_framework`、`media_framework`、`camera_framework` | 音频、编解码、相机 |
| `image` | `image_framework` | 图片编解码、像素格式、缩略图 |
| `communication` | `dsoftbus`、`netmanager`、`wifi`、`bluetooth` | 软总线、网络、短距连接 |
| `distributeddatamgr` | `distributeddata`、`kv_store` | 分布式数据、跨设备同步 |
| `filemanagement` | `file_api` | 沙箱、公共目录、压缩解压 |
| `powermgr` | `power_manager`、`battery_manager` | 休眠唤醒、运行锁、电池、亮度 |
| `resourceschedule` | `resource_schedule_service` | 进程分组、调度策略、温控 |
| `account` | `os_account` | 多用户、帐号增删改查 |
| `useriam` | `user_auth_framework` | 人脸、指纹、锁屏认证 |
| `security` | `access_token`、`huks`、`device_auth` | 权限校验、密钥、设备认证、证书 |
| `hiviewdfx` | `hilog`、`faultloggerd`、`hisysevent`、`hitrace` | 日志、崩溃、打点、trace |
| `notification` | `notification` | 通知发布、展示、订阅 |
| `telephony` | `core_service`、`sms_mms` | 通话、短信、SIM、蜂窝 |
| `location` | `location` | 定位融合、GNSS |
| `sensors` | `sensor` | 传感器上报、采样率、校准 |
| `multimodalinput` | `input` | 触摸、按键、鼠标事件分发 |
| `miscservices` | `inputmethod` | 输入法框架 |
| `accessibility` | `accessibility` | 无障碍服务 |
| `global` | `resource_management`、`i18n` | 资源管理、国际化 |
| `theme` | `theme_manager` | 主题、壁纸、字体替换 |
| `applications` | `launcher`、`settings`、`systemui` | 系统应用 |
| `web` | `web_webview` | WebView 内核与集成 |
| `update` | `updater` | 升级包与升级流程 |
| `print` | `print` | 打印服务 |
| `usb` | `usb_manager` | USB 设备管理 |

**三个观察：**

第一，**子系统三十余个，但常改的不到十个**。启动、图形、窗口、多媒体、通信、安全、DFX、应用，这八个覆盖了九成日常问题。剩下的按需查。

第二，**一个子系统可能只有一两个部件**（比如 `print`），也可能有十几个（比如 `security`、`multimedia`）。所以"子系统"不能当成"规模单位"用。

第三，**子系统名和仓库名前缀不完全对应**。`hiviewdfx` 子系统的仓库都叫 `hiviewdfx_*`，这是少数；`graphic` 子系统的仓库叫 `graphic_*`；但 `security` 子系统的仓库前缀是 `access_token_`、`huks_`、`device_auth_`——**不带 security 前缀**。

**最后这条最容易坑人**：按子系统名搜仓库名，有时候搜不到。这时候要用 `bundle.json` 的 `subsystem` 字段反查（第 9.2 节的方法）。

### 4.2 量级：几百个部件，实际只编一小部分

一个容易误判的地方：**"源码里有"不等于"你的系统里有"**。

- 这个版本定义的全部部件：几百个量级
- 一个标准系统产品实际编进去的：一百多个（含依赖递归展开）
- 产品 `config.json` 里显式列出的：几十个（其余由依赖自动带入）

**这个差值的意义**：你在源码里看到一个部件，它可能在你的产品里根本没被编进去。读它的代码之前，先确认它在不在产品的 `subsystems` 列表里——否则你读的是"别人家的代码"。

**一个实用动作**：拿产品 `config.json` 里的部件清单，和 `productdefine` 的全集做差集，差出来的就是"这个产品裁掉了什么"。这份差集，往往能解释"为什么我的板子上没有这个功能"。

---

## 5 命名规律：看后缀就知道从哪进

这一节是全篇最省时间的一节。OpenHarmony 的仓库命名有很强的规律，掌握之后打开一个陌生仓库，三秒就知道从哪下手。

### 5.1 六个高频后缀

| 后缀 | 含义 | 打开后先看哪 |
| --- | --- | --- |
| `_lite` | 轻量版，mini/small 用 | `frameworks/` 下的 lite 实现，通常没有完整 SA |
| `_framework` | 框架层，给应用或上层调用 | `interfaces/kits` 的接口定义 + `frameworks/` 的实现 |
| `_service` | 服务层，常驻进程/SA | `services/` 下的 SA 实现与 `sa_profile` |
| `_napi` | JS/ArkTS 与 C++ 的桥 | `napi` 绑定函数，看参数转换与生命周期 |
| `_core` | 核心实现，别的仓依赖它 | `core/` 或直接根目录的公共类 |
| `_adapter` / `_hal` | 适配层，屏蔽平台差异 | 按目标平台分支的目录 |

记住这六个，等于记住了"打开之后往哪走"。

### 5.2 三个高频前缀

- `distributed*`：跨设备能力，必然涉及软总线与设备发现
- `ohos_*`：编译目标名里的前缀（`ohos_shared_library("xxx")`），不是仓库名
- `*_lite` 与同名非 lite：成对出现，功能同名不同实现

### 5.3 一个真实例子

`graphic_graphic_2d` 这个名字的读法：

- `graphic` → 图形组
- `graphic_2d` → 2D 图形，区别于 3D 或轻量图形
- 打开后看：`rosen/modules/` 下有 `render_service`（服务侧）、`render_service_base`（公共基类）、`2d_graphics`（绘制）

**名字里的每一段都在告诉你信息，只是没人教过你怎么读。**

### 5.4 规律的例外：四种不按套路的名字

命名规律是"多数情况"，有四类例外必须知道，否则会怀疑人生。

**例外一：不带任何前缀的顶层仓库。**
`build`、`docs`、`test`、`prebuilts`、`productdefine`、`vendor`、`device`、`commonlibrary`、`kernel`、`drivers`——这些是"目录即仓库"，名字就是它的职责，没有前缀可拆。

**例外二：子系统名不等于仓库前缀。**
最典型的是 `security` 子系统：它的仓库叫 `access_token_*`、`huks_*`、`device_auth_*`、`cert_framework_*`，一个都不带 `security` 前缀。

`hiviewdfx` 子系统例外地规整（`hilog_*`、`faultloggerd_*`、`hisysevent_*`），但它的部件名和日志里的 tag 又不一致。

**结论**：按子系统名搜仓库名，靠不住。要用 `bundle.json` 的 `subsystem` 字段反查。

**例外三：双前缀。**
`graphic_graphic_2d` 读法是"组_子系统_实现"——第一个 `graphic` 是组织名，第二个是子系统名，`2d` 是实现类型。同理 `multimedia_audio_framework`、`communication_dsoftbus`。

**例外四：历史遗留的短名。**
`base/dfs`（分布式文件系统的老名字）、`distributeddatamgr`（名字长到没有前缀可拆）、`msdp`（多设备协同平台）。这些名字很难从字面推出职责，只能靠 `bundle.json` 或 README。

**一句话**：**能用规律推的时候用规律，推不出来就看 `bundle.json`。** 这是唯一可靠的兜底。

---

## 6 一个标准仓库内部长什么样

打开任何一个部件仓，目录结构大同小异。先认这九个位置，剩下的都是实现细节。

### 6.1 九个固定位置

| 目录/文件 | 作用 | 优先级 |
| --- | --- | --- |
| `bundle.json` | 部件描述：归属、依赖、编译入口 | 第一个看 |
| `BUILD.gn` | 编译目标定义 | 第二个看 |
| `interfaces/` | 对外接口。`kits/` 是给应用的，`inner_api/` 是给系统内部其他部件的 | 第三个看 |
| `frameworks/` | 框架层实现，通常是被调用的那侧 | 读代码主战场 |
| `services/` | 服务层实现，通常是常驻 SA | 有 SA 的仓才有 |
| `common/` `utils/` | 公共工具类 | 按需查 |
| `test/` | 测试用例 | 不会用时来抄 |
| `figures/` | 文档配图 | 忽略 |
| `README.md` / `README_zh.md` | 概述与编译说明 | 先扫一眼 |

### 6.2 打开陌生仓库的顺序

**第一步，读 `README` 的前三段。** 官方 README 通常写清"这是什么、包含哪些能力、怎么编"。三十秒能建立整体印象。

**第二步，读 `bundle.json`。** 确认它属于哪个子系统、依赖谁、包含哪些编译目标。

**第三步，看 `interfaces/`。** 这里决定"它对外长什么样"。`kits` 里的接口是应用能看到的，`inner_api` 是系统内部能看到的，两者往往差一层封装。

**第四步，进 `services/` 或 `frameworks/`。** 这才是实现。有 `services/` 说明它是常驻服务，先找 SA 的入口；没有 `services/` 说明它是被别的进程加载的库，先找导出接口的实现。

**第五步，看 `test/`。** 不知道怎么初始化、怎么调用，测试里全是例子。

**这五步走完，一般十五分钟。** 比漫无目的地翻目录快十倍。

### 6.3 一个真实的目录示例

以图形栈为例（示意结构，具体子目录随版本调整）：

```
graphic_graphic_2d/
├── bundle.json                  ← 部件描述：graphic 子系统，含多个编译目标
├── BUILD.gn                     ← 顶层 target 聚合
├── interfaces/
│   ├── inner_api/               ← 给系统内部用的 C++ 接口
│   └── kits/                    ← 给应用的接口（部分场景）
├── rosen/
│   ├── modules/
│   │   ├── render_service/      ← RS 服务侧：收事务、绘制、合成
│   │   ├── render_service_base/ ← 公共基类与数据结构（RSRenderNode 等）
│   │   └── 2d_graphics/         ← Canvas、绘制指令、图像与文字
│   └── ...
├── utils/
├── test/
└── figures/
```

读法：`rosen/modules/render_service_base` 是"大家都用的基础件"，`render_service` 是"真正干活的服务"，`2d_graphics` 是"画的能力"。三者的关系是：基础件定义数据结构，服务用数据结构执行，绘图库提供绘制原语。

**这一段结构认知，比记住一百个类名有用。** 因为它告诉你"要找一个功能，先判断它属于哪个模块"。

### 6.4 README 的正确读法

官方 README 结构一般是：简介 → 目录结构 → 说明 → 编译指导 → 相关仓。四段里只有两段值得信，另两段要打折。

**值得细读的两段：**

- **简介**：官方对"这个部件做什么"的定义，通常写得克制准确。写文章引用职责时，这是最可靠的来源。
- **相关仓**：告诉你有哪几个仓库属于同一个部件，比自己在 gitcode 里找快。

**要打折的两段：**

- **目录结构**：几乎都有遗漏，且随版本变化。看真实目录比看 README 的树准。
- **编译指导**：常常是旧版本写的，产品名、`--patch`、前置脚本都可能变。以产品 `config.json` 里的 `product_name` 为准。

**一个判断**：README 里出现具体行号、具体文件名的部分，多半已经过期；只讲职责和概念的部分，通常还准。

---

## 7 依赖关系：三个根，三层结构

仓库之间不是平铺的。看一张图。

![图 2｜仓库依赖的三层结构](https://i-blog.csdnimg.cn/direct/08c22b7c22b9491784b7f150ac7ed3f1.png)

> 图 2：依赖的三个根与三层结构。底座层几乎不变，横切层被所有业务依赖，业务层之间原则上互不依赖。

### 7.1 底座层：几乎不动

**`third_party/`**：C 库（musl）、图形（skia）、加密（openssl）、多媒体（ffmpeg）、国际化（icu）、字体（freetype）。
**`commonlibrary/`**：自研的公共工具库。
**`prebuilts/`**：编译器与工具链。
**`kernel/`** + **`drivers/`**：内核与驱动。

这一层的特征是**稳定**。三个月不看，代码基本不变。读源码时不用花时间在这，遇到具体问题再查。

### 7.2 横切层：所有业务都依赖

**`ipc_core`**：跨进程通信。任何 SA 调用都走它。
**`samgr`**：SA 的注册与查找。任何服务都要在这里报到。
**`hilog`**：日志。几乎每个文件都有日志调用。
**`hiviewdfx` 的其他部件**：故障、打点、trace。

这一层的特征是**被依赖密度最高**。读透 `ipc` 和 `samgr`，后面所有 `*_service` 的代码都能顺着看懂——因为它们的入口几乎都是"注册一个 SA，实现一个 stub，被 proxy 调用"。

### 7.3 业务层：互相之间原则上不依赖

`ability`、`arkui`、`graphic`、`multimedia`、`communication`、`telephony`……它们之间**不能随便互相依赖**，要依赖必须通过 `bundle.json` 的 `deps` 显式声明，并且经过架构评审。

为什么？因为一旦业务层互相纠缠，裁剪就做不到了——你不能"只要图形不要多媒体"，如果图形依赖多媒体的话。

**这条规则的实际价值**：你在业务层看到一个跨子系统的调用，那一定是有明确设计的，去查 `deps` 就能看到设计者的意图。

### 7.4 一条读代码的捷径

遇到"这个功能怎么实现的"，先判断它属于哪一层：

- 底座层 → 大概率不用看，直接用
- 横切层 → 看调用协议（IPC、SA、日志）
- 业务层 → 这才是业务代码，重点读

**新手常犯的错是从底座层开始读**，读三天 C 库，什么也没得到。正确顺序是从业务层往下，遇到不懂的接口再往下查一层。

### 7.5 自己画一张依赖图：三个步骤

这张图不用别人给，自己就能生成，而且比任何现成的图都准——因为它基于你当前分支的真实 `bundle.json`。

**第一步，拿部件全集。** 从 `productdefine/common/subsystems/` 下把每个子系统的 json 读出来，得到"这个版本一共有哪些部件"。

**第二步，拿依赖边。** 每个部件的 `bundle.json` 里，`component.deps.components` 就是它的依赖列表。把这些边抽出来，就是一张有向图。

**第三步，按层着色。** 入度为 0 的（没人依赖它）= 底座；出度大的（谁都依赖它）= 横切；剩下的 = 业务。

**怎么用这张图：**

- 想裁剪：找"出度大的"部件，它们不能随便删，删了会带走一大片
- 排查循环依赖：构建报"cycle detected"时，直接在这张图上找环
- 判断改动影响面：改一个部件，反向看谁依赖它，就是影响范围

**这一段的价值不在于图本身，而在于"你自己画过一遍之后，脑子里就有图了"。**

---

## 8 7885 的三层目录：板、芯、产品

写这块板，必须分清三层配置。搞混了就会"改了没生效"。

### 8.1 板级：`device/board/revoview/wukong100`

管"这块板子有什么"：分区表、外设接线、板级初始化、音频/camera 的板级适配、updater 配置、内核打包脚本。

典型文件（不同版本名称略有差异）：

| 文件/目录 | 作用 |
| --- | --- |
| `config.gni` | 板级编译配置：架构、CPU、工具链 |
| `device.gni` | 设备配置：屏幕、内存、外设清单 |
| `cfg/` | 7885 的板级配置（充电、电源等） |
| `kernel/` | 板级内核配置与 `make_boot.sh` 打包脚本 |
| `updater/` | 升级相关配置 |
| `BUILD.gn` / `bundle.json` | 板级部件的编译描述 |

**什么时候改这里**：换屏幕、改分区大小、加板载外设、调内核打包。

### 8.2 芯片级：`device/soc/unisoc`

管"这颗芯片怎么初始化"：时钟、电源域、外设基址、引脚复用、芯片级驱动适配。

**什么时候改这里**：换芯片、调频率电压、修芯片级驱动问题。日常开发基本不碰。

### 8.3 产品级：`vendor/revoview/wukong100`

管"这个产品要什么"：要哪些子系统、哪些部件、开哪些特性、用什么签名、预置哪些应用。

| 文件 | 作用 |
| --- | --- |
| `config.json` | 产品配置，裁剪的总入口 |
| `patch.yml` | 编译前要打的补丁清单（部分版本需要） |
| `preinstall` 相关 | 预置应用与资源 |
| `hdcdriver` 等 | 产品级硬件配置 |

**什么时候改这里**：加部件、关特性、改产品名、加预置应用。**这是最常改的一层。**

**`config.json` 的四个关键字段**（第 35 篇会逐段讲，这里先认名字）：

| 字段 | 作用 | 改错的后果 |
| --- | --- | --- |
| `product_name` | 编译命令里的 `--product-name` 必须与它一致 | 报"找不到产品" |
| `device_company` / `board` | 指向 `device/board/...` | 找不到板级配置 |
| `target_cpu` | 目标架构 | 编出来的库架构不对，跑不起来 |
| `subsystems` | 部件清单，裁剪的总入口 | 少写一个部件，编出来没有它 |

### 8.4 三层的关系

```
芯片（soc）  → 这块芯片能做什么
板卡（board） → 这块板子接了什么
产品（vendor）→ 这个产品要什么
```

一句话记：**芯片是能力，板卡是硬件，产品是选择。**

**排查"改了没生效"的标准动作**：先确认改的是哪一层。改分区在 board，改裁剪在 vendor，改时钟在 soc。改错层，编出来当然没变化。

### 8.5 十二个常见场景，直接给仓库

这一节是查表用的。遇到问题先来这里看一眼，能省掉一次全局搜索。

| 现象 | 先去这几个仓库 | 关键点 |
| --- | --- | --- |
| 开机慢 | `base/startup/init`、`hiviewdfx`、`vendor/*/config.json` | 看服务串行等待与部件数量 |
| 应用起不来 | `startup/appspawn`、`ability_runtime`、`bundlemanager` | 孵化失败还是安装失败，先分清 |
| 界面卡顿 | `arkui_ace_engine`、`graphic_2d`、`window_manager` | 先定位是 UI 线程还是 RS 线程 |
| 触摸不灵 | `multimodalinput/input`、`window_manager`、`drivers/peripheral/input` | 事件有没有到应用，看日志分段 |
| 屏幕不亮或花屏 | `graphic_2d`、`drivers/peripheral/display`、`device/board` | 合成错还是送显错，看 RS 与 HDF 两侧日志 |
| 没有声音 | `multimedia/audio_framework`、`drivers/peripheral/audio`、`vendor` | 通路没通还是路由选错 |
| 连不上网 | `communication/netmanager`、`netstack`、`wifi` | 连接状态、协议栈、射频三层分开查 |
| 权限被拒 | `security/access_token`、SELinux 策略 | 看 `avc: denied` 里的 scontext 与 tcontext |
| 日志丢失 | `hiviewdfx/hilog` | 缓冲区大小、落盘策略、domain 过滤 |
| 应用崩溃 | `hiviewdfx/faultloggerd`、`cppcrash` | 栈回溯是否带符号 |
| 升级失败 | `update/updater`、`vendor/*/updater` | 校验失败还是写入失败 |
| 相机打不开 | `multimedia/camera_framework`、`drivers/peripheral/camera` | 流配置失败还是权限问题 |

**用法**：这张表只给"起点"，不给"答案"。起点对了，后面的调用链才追得下去。

---

## 9 三个搜索技巧

代码量大，靠翻目录是翻不完的。三个技巧覆盖九成场景。

### 9.1 按符号搜

gitcode 支持全局代码搜索。搜**类名、函数名、宏名**，比搜关键词有效得多。

例如想找"统一渲染线程"，搜 `RSUniRenderThread` 会直接命中定义与使用处；搜"render"会出来几千条。

**判断一个名字值不值得搜**：如果它是"专有名词"（大小写混排、带前缀），就搜它；如果是通用词，先想一个更专有的名字。

### 9.2 按 `bundle.json` 字段搜

想知道"某个子系统包含哪些部件"，搜：

```
"subsystem": "graphic"
```

在 gitcode 全局搜这个字符串，会列出所有声明为图形子系统的部件。这比翻目录快，而且准确。

同理，搜 `"adapted_system_type": ["standard"]` 能找到所有只支持标准系统的部件。

### 9.3 按日志 tag 搜

`hilog` 的 tag 通常是模块名大写，比如 `Rosen`、`Samgr`、`Init`。看到一个日志，搜这个 tag，能定位到输出它的文件，再顺着调用关系往上走。

**这是排查线上问题最快的方法**：日志 → tag → 文件 → 调用链。

### 9.4 第四个技巧：从接口反查实现

前三个技巧都是"往下找"。这个是"从用户能看到的东西往上找"，特别适合"这个能力到底怎么实现的"。

**步骤一，找接口名。** 应用侧接口通常形如 `@ohos.display`、`@ohos.window`。接口声明在 `interface/sdk-js` 或各部件的 `interfaces/kits` 里。

**步骤二，搜这个接口名。** 大概率会命中三处：TS 声明、NAPI 绑定、SA 的 proxy 方法。NAPI 绑定就是"从 JS 进 C++ 的那道门"。

**步骤三，从 NAPI 函数看它调了谁。** NAPI 函数里通常只有几行：参数转换 + 调 proxy。proxy 的方法名就是 SA 侧的方法名。

**步骤四，用 proxy 方法名搜服务侧。** stub 里会分发到具体实现，那就是业务逻辑的入口。

**四步，从"应用能调的接口"走到"系统里的实现"。** 第 37 篇会把这条链完整拆一遍，这里先记住方法。

### 9.5 搜不到时的三条退路

按上面四个技巧还是搜不到，按顺序试这三条：

**退路一：换名字。** OpenHarmony 的代码里，同一个概念常有三种叫法：文档里的中文名、接口里的英文名、代码里的类名缩写。比如"渲染服务"，文档叫 Render Service，代码叫 RS，日志里是 `Rosen`。

**退路二：从配置倒推。** 搜 `init.cfg`、`.hcs`、产品 `config.json` 里出现的名字。配置里的名字一定是"真实存在"的，因为写错就起不来。

**退路三：从日志倒推。** 打开 hilog，把相关时段的日志抓出来，看 tag 和关键词，再拿关键词去搜。

**三条退路的共同点**：不猜名字，找"系统自己承认存在的东西"。**配置和日志，是系统自己写下的证据。**

---

## 10 六个最常见的困惑

### 困惑一：为什么同一个功能有两个仓库？

因为系统类型不同。`*_lite` 是 mini/small 的实现，非 lite 是 standard。它们可能对外接口相同、内部实现完全不同。

**判断方法**：看 `bundle.json` 的 `adapted_system_type`。两个都支持 standard 的，才是真正的重复。

### 困惑二：`ace_engine` 和 `ace_engine_lite` 是不是两个根目录？

7.0 都在 `foundation/arkui/` 下：`ace_engine`、`ace_engine_lite`、`ui_lite`。根上没有另一个 `arkui/`。

**实用做法**：看 `ohos.xml` 里该 project 的 `path`，以清单为准。

### 困惑三：`device` 和 `vendor` 到底谁管配置？

`device` 管"硬件有什么"（分区、外设、芯片），`vendor` 管"产品要什么"（部件清单、特性开关）。

**一个硬判断**：改完会不会影响别的产品？会 → `device`（所有用这块板的都受影响）；不会 → `vendor`（只影响这一个产品）。

### 困惑四：`prebuilts` 能不能删？

不能。它是编译器与工具链，删了就没法编译。占空间大是真的，但省不得。

**能省的是 `out/`**：编译产物，可以随时删，删了重新编。

### 困惑五：`out/` 里为什么那么大？

因为它装了：中间产物（`.o`、`.ninja` 文件）、最终库、镜像、符号表。一个标准系统的 `out` 目录几十 GB 很正常。

**能删的是 `out/<product>/obj`**（中间产物），保留 `packages` 里的镜像。

### 困惑六：`docs` 仓库有必要下吗？

有。它是**代码的一部分**，不是官网的副本。子系统 readme、API 说明、版本变更都在里面，而且比网页版更新更及时。查"这个部件官方怎么定义职责"，`docs/zh-cn/readme` 是权威来源。

### 困惑七：为什么有些仓库没有 `services` 目录？

因为没有常驻服务。这类仓库是"被加载的库"，不是"跑着的进程"。典型例子：UI 框架（跑在应用进程里）、渲染客户端（跑在应用进程里）、各种工具库。

**三个判断信号**：

- 有 `sa_profile/` → 它注册了 SA，有常驻服务
- 有 `services/` → 有服务侧实现
- 有 `frameworks/` 但没有 `services/` → 纯库，被别人的进程加载

**这对读代码影响很大**：有 `services/` 的，从 SA 的 `OnStart` 读起；没有的，从对外接口的实现读起，往上找调用者。找错入口，会读到一个"永远不执行"的分支。

### 困惑八：为什么同一个部件有好几个编译目标？

因为一个部件可能同时产出：共享库（给别的进程加载）、静态库（给同进程内链接）、可执行文件（自己跑）、配置文件集合（预置到 `/system/etc`）。

`bundle.json` 的 `build.sub_component` 会把这些都列出来。**判断该读哪个**：看产物路径——`system/lib64` 下的是共享库，`system/bin` 下的是可执行文件，`/system/etc` 下的是配置。

**实用技巧**：改代码前先确认"我改的这个 target 编出来的东西，运行时被谁加载"。搞错了，改完不生效，还以为是缓存问题。

### 困惑九：README 里的编译命令和文章写的不一样

大概率是 README 写在旧版本。常见的三个差异：产品名不同（`wukong100` vs 厂商自定义名）、要不要加 `--patch`、有没有前置的 `prebuilts_download.sh`。

**判断基准只有一个**：`vendor/revoview/wukong100/config.json` 里的 `product_name` 字段。命令里的 `--product-name` 必须和它一致，否则直接报"找不到产品"。

### 10.1 一个判断：这行代码属于谁

读代码时最常见的问题不是"看不懂"，而是"不知道这行属于哪个部件"。给你三个判断问题：

**问题一：这个文件在哪个部件的目录下？**
看它的相对路径。`base/startup/init/...` 一定是 init 部件；`foundation/graphic/graphic_2d/...` 一定是图形部件。

**问题二：它的 `BUILD.gn` 属于哪个 target？**
同一个目录下可能有多个 target，产出的东西不一样。看清 `sources` 属于哪个 target，才知道这个文件编进了哪个产物。

**问题三：谁依赖这个部件？**
查它的 `bundle.json` 被谁写进了 `deps`。这决定了"改它会影响谁"。

**三个问题答完，你会得到一句话："这段代码属于 X 部件，编成 Y，被 Z 依赖。"** 有了这句话，改动的风险、验证的范围、要通知的人，全都清楚了。

> 这一节看似和方法论无关，其实是全篇最实操的部分。因为后面所有"改代码"的篇章，第一步都是先回答这三个问题。

### 10.2 三个反例：路径对，归属错

上面三问听起来简单，真上手时最容易在同一个地方摔三次。我把它写成三个具体的反例，你以后遇到类似的形状就能自己反应过来。

**反例一：看到 `lite` 后缀，就以为整个仓里都是轻量实现。**

`base/hiviewdfx/` 下面同时躺着 `hilog` 和 `hilog_lite`。名字很像，归属却不一样：前者服务标准系统，走 IPC、有独立的日志服务进程；后者服务轻量系统，是一套编译进调用方的库。如果你只按"目录前缀 `base/hiviewdfx`"去判断，就会得出"日志子系统只有一个实现"的错误结论，然后在标准系统上翻半天找不到 `hilog_lite` 里的那个函数——因为它压根没编进你的镜像。

正确的判法是看两个仓各自的 `bundle.json` 里 `adapted_system_type` 写了什么。写 `standard` 的只进标准系统，写 `small`/`mini` 的只进轻量，写多个值的是公用。这个字段比目录名可靠，因为它直接决定了构建时这个部件会不会被选中。

**反例二：以为"一个部件一个目录"。**

`foundation/arkui/ace_engine` 是一个部件，但它内部按渲染后端、按产品形态分了好几套实现，最终产出多个 target：给标准系统的完整版、给富设备的裁剪版、给轻量系统的 `ace_engine_lite`（另一个仓，路径是 `foundation/arkui/ace_engine_lite`）。所以"这个函数在哪"这个问题，光靠仓库定位还不够，必须再叠一层"哪个 target 编进去了"。方法就是看这个文件出现在哪个 `BUILD.gn` 的 `sources` 里。

这也是为什么第 6.1 节强调"先看它属于哪个 target"——同一个仓里，两个文件可能编进完全不同的产物，改错地方的现象就是"我明明改了，怎么没生效"。

**反例三：`bundle.json` 里找不到 `subsystem` 字段。**

少数仓的 `bundle.json` 只写了 `name`、`version`、`deps`，没写 `subsystem`，因为子系统归属是登记在上一层的 `subsystem_config.json`（标准系统在 `build/config` 或 `productdefine` 附近）。这时候按 `subsystem` 字段搜是搜不到它的。

退路有两条：一是搜 `subsystem_config.json` 里这个部件的名字，它会作为某个子系统的 `components` 成员出现；二是直接看你手上产品的 `config.json`，部件被列在哪一段 `subsystem` 下，就是哪一段。**产品配置永远是最权威的答案**，因为它就是构建系统实际读的那份清单。

三个反例指向同一条纪律：**目录名只提供线索，`bundle.json` 和产品配置才提供结论。** 线索能帮你缩小范围，结论才能拿来做决定。混用这两者，就会出现"路径看着对、归属完全错"的情况，而这类错误在跨子系统改动时最贵——你以为只动了自己家的一亩地，实际动了别人的地基。

---

## 11 动手清单

这一篇的作业很具体，做完你对目录就有肌肉记忆了。

**第一件**：打开 `vendor/revoview/wukong100/config.json`，数 `subsystems` 数组。7.0 这份文件显式是 26 个子系统、67 个部件，并且 `inherit` 了 `productdefine/common/inherit/rich.json` 和 `chipset_common.json`。只数显式列表，会漏掉继承进来的部件。

**第二件**：随便挑三个部件（建议 `init`、`samgr`、`ace_engine`），打开它们的 `bundle.json`，写下：所属子系统、适配的系统类型、依赖了哪些部件。三个写完，你会对"部件"有实感。

**第三件**：在 gitcode 搜 `"subsystem": "graphic"`，把结果列出来。这一步是练"按字段搜"的手感。

**第四件**：打开 `device/board/revoview/wukong100/config.gni`，看 `board_arch`、`board_cpu`、工具链这些编译期变量；芯片厂家和型号在同目录的 `device.gni` 里（`soc_company` / `soc_name`）。分区和部件清单不在这个文件，分别看分区配置和 `vendor/revoview/wukong100/config.json`。

四件事做完，大约一小时。**做完之后，再遇到"这个功能在哪"，你会有直觉。**

### 11.1 一周的目录训练

如果想把"目录感"练成本能，按这七天走：

| 天 | 任务 | 目的 |
| --- | --- | --- |
| 第 1 天 | 按 `ohos.xml` 的一级 `path` 各打开一次，确认没有根目录 `arkui/` | 建立空间记忆 |
| 第 2 天 | 读三个部件的 `bundle.json`（init、samgr、ace_engine） | 理解"部件"的边界 |
| 第 3 天 | 用 `"subsystem": "graphic"` 搜一遍 | 练字段检索 |
| 第 4 天 | 读 `device/board/revoview/wukong100/config.gni` 和 `device.gni` | 认识板级配置 |
| 第 5 天 | 尝试画一张依赖图（哪怕只有 20 个部件） | 理解依赖方向 |
| 第 6 天 | 用第 8.5 节的场景表，随便挑三个现象去定位 | 验证表格是否好用 |
| 第 7 天 | 复盘：写一页"我最容易混淆的三对目录" | 把模糊点固化 |

**七天之后，你会有一个别人没有的东西：一套自己的路径直觉。** 这个比任何目录说明都值钱，因为它是你亲手走出来的。

### 11.2 三句话带走

这一篇如果只记三句，记这三句：

**第一句：前缀定归属，后缀定角色，manifest 定范围。**
看到 `base/startup/init`，前缀 `base` 说明它是基础服务，末尾 `init` 说明它是启动链的第一环；它会不会被同步下来、会不会被编进镜像，由 manifest 和产品配置决定。

**第二句：`base` 是服务，`foundation` 是能力。**
服务是"系统自己在跑的东西"，能力是"应用来调的东西"。判断一个仓库属于哪边，看它是为谁而存在。

**第三句：`device` 是硬件有什么，`vendor` 是产品要什么。**
改完会影响别的板子 → `device`；只影响这一个产品 → `vendor`。这条判断能解决八成的"改错层"。

**再加一句方法论**：遇到不确定的，别看路径，看 `bundle.json` 的 `subsystem` 字段。那是唯一权威的归属声明。
