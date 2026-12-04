# 01｜开篇：OpenHarmony 7.0 是什么，以及怎么读它的源码

> 系列：《OpenHarmony 7.0 源码走读》第 01 篇
> 基线：OpenHarmony-7.0-Release｜设备：展锐 P7885（board `revoview/wukong100`）｜`config.json` 的 `api_version` 是 8，和文首旧稿里的“API 26”不是同一个字段
> 定位：全系列的地基篇。读完你应该能回答三个问题——这套系统由什么拼成、代码放在哪、下一步该去读哪个文件。

---

## 0 先给结论

OpenHarmony 不是"又一个 Linux 发行版"，也不是"鸿蒙手机系统"的另一个名字。它是一套**以部件（component）为最小交付单元、用 GN 描述依赖、用 Ninja 执行构建、可以裁到 128KiB 也能撑到 128MB 以上**的操作系统底座。

读懂它，不需要背下全部 520 个仓。官方 7.0 清单里一共 520 个 project（平台仓 `ohos.xml` 有 509 个，芯片仓再加 11 个），每个 project 对应一个 Git 仓。真正需要抓住的是三个坐标系：

**坐标系一：分层。** 内核层 / 系统服务层 / 框架层 / 应用层。它回答"这个功能该在哪一层实现"。

**坐标系二：系统类型。** mini / small / standard。它回答"同一份代码为什么能跑在 MCU 上，也能跑在手机上"。

**坐标系三：子系统 → 部件 → 模块。** 它回答"我要改的东西，到底在哪个仓库、哪个目录、哪个编译目标里"。

这三个坐标系立住了，后面 100 多篇都是在里面填细节。立不住，读源码就会变成"打开一个仓库，看一堆文件，合上，什么都没记住"。

---

## 源码落点（OpenHarmony-7.0-Release）

产品名、类型和 api_version 写在这份配置里。api_version 的值是 8。

路径：`vendor/revoview/wukong100/config.json`

```json
{
  "product_name": "wukong100",
  "device_company": "revoview",
  "device_build_path": "device/board/revoview/wukong100",
  "target_cpu": "arm64",
  "type": "standard",
  "version": "3.0",
  "board": "wukong100",
  "api_version": 8,
  "enable_ramdisk": true,
  "enable_absystem": false,
  "build_selinux": true,
  "build_seccomp": false,
  "device_stack_size": 8388608,
  "inherit": [ "productdefine/common/inherit/rich.json", "productdefine/common/inherit/chipset_common.json" ],
  "subsystems": [
    {
      "subsystem": "security",
      "components": [
        {
          "component": "selinux_adapter",
          "features": [
            "selinux_adapter_enforce = true",
            "selinux_adapter_extra_args = \"--product-args build_with_ohos=enable\"",
            "selinux_adapter_build_path = base/security/selinux_adapter/sepolicy/ohos_product:device/soc/unisoc/p7885/sepolicy/base:device/soc/unisoc/p7885/sepolicy/ext_policy:device/soc/unisoc/p7885/sepolicy/ohos_policy"
          ]
        }
      ]
    },
    {
      "subsystem": "device_wukong100",
      "components": [
        {
          "component": "device_wukong100",
          "features": [
            "device_wukong100_feature_preview_buffer_num = 8",
            "device_wukong100_feature_photo_buffer_num = 3",
            "device_wukong100_feature_return_timeout = 1500",
            "device_wukong100_feature_buffer_partial_usage = true"
          ]
        }
      ]
    },
```

这里只保留产品头。后面的 subsystems 列表还在同一文件里。

## 1 为什么这个系列锁 7.0 Release 和 7885

### 1.1 7.0 是当前唯一值得写"全链路"的版本

读这套源码，对齐的是 Git 分支 `OpenHarmony-7.0-Release`，不是某一句“API 26”。文首的 API 26 只是系列对公开接口等级的标记。产品配置里的 `api_version` 是另一个字段，`vendor/revoview/wukong100/config.json` 里它的值是 8：

```json
"product_name": "wukong100",
"device_company": "revoview",
"device_build_path": "device/board/revoview/wukong100",
"target_cpu": "arm64",
"type": "standard",
"api_version": 8,
```

用 26 去搜这份配置，什么也搜不到。路径、符号以这个分支上的文件为准。

7.0 清单能直接核对的结构事实有三条，后面第 7 节按源码写：

| 事实 | 依据 | 写作时怎么用 |
| --- | --- | --- |
| 开源清单里没有名为 apk、android、aosp 的仓库 | `manifest` 的 `ohos/ohos.xml`，这三类名字命中为 0 | 应用包按 HAP 讲。不要写成“7.0 把兼容层删了”，当前清单证明不了删除发生在这一版 |
| 应用主路径是 ArkTS，同时还有 JS 虚拟机和仓颉 | `config.json` 的 `arkcompiler` / `jsvm`；清单里的 `arkcompiler/cangjie_ark_interop`、`interface/sdk_cangjie` | 不要写成“方舟是唯一前端” |
| 标准系统图形在 `foundation/graphic/`，UI 在 `foundation/arkui/` | `graphic_graphic_2d` 等 project 的 `path` | 不要再用 surface、ui、utils 三个旧部件来概括图形子系统 |
| 7885 板级在 7.0 芯片清单里 | `chipsets/wukong100/wukong100.xml` | 主写板用 `wukong100`，同清单还有 dayu200、hispark、qemu |

同一份 `config.json` 把 `jsvm` 编进了参考产品：

```json
{
  "subsystem": "arkcompiler",
  "components": [
    { "component": "jsvm", "features": [] }
  ]
}
```

### 1.2 本系列为什么选 7885（官方产品 wukong100）

源码里能核对的板级事实在这两份文件，不在芯片宣传页：

`device/board/revoview/wukong100/config.gni`：

```gn
board_arch = "armv8-a"
board_cpu = "cortex-a76"
board_toolchain_type = "clang"
```

`device/board/revoview/wukong100/device.gni`：

```gn
soc_company = "unisoc"
soc_name = "p7885"
```

6nm、2.7GHz、8 TOPS、三路显示是芯片规格书上的数字，这两份 gni 里没有。写源码结论时不要把规格书数字当成从代码里读出来的。

**你想写的每一个子系统，这块板都有对应的硬件落点。** 这是写"整个系统"最稀缺的条件——很多 OpenHarmony 开发板只有显示和触摸，写不了蜂窝、写不了星闪、写不了多屏。

### 1.3 版本对齐的具体做法

系列统一约定：

```
分支     OpenHarmony-7.0-Release
产品     ./build.sh --product-name wukong100 --ccache --gn-args make_pac_format_image=true
产物     out/wukong100/packages/phone/images/
板卡     device/board/revoview/wukong100
芯片     device/soc/unisoc
```

读代码时，gitcode 上把分支切到 7.0，不要停在 master 默认页。这是最低成本、也最容易被忽略的一步——很多"代码对不上"的困惑，纯粹是因为看的是另一条分支。

---

## 2 四层架构：先建立"该在哪一层找"的直觉

官方文档给的分层是：内核层、系统服务层、框架层、应用层。这个分法看起来平淡，但它是排查问题的第一把尺子。

![图 1｜四层架构与各层职责](https://i-blog.csdnimg.cn/direct/28415e4cccc6406092d19cefce813d6e.png)

> 图 1：四层架构。左边是层名与职责，右边是每层的典型部件。注意"框架层"同时向上（给应用提供 API）和向下（调用系统服务）双向连接。

### 2.1 内核层：两个东西，不是一个

很多人把"内核层"当成"Linux 内核"。实际它包含两块互相独立的能力：

**（1）内核子系统，多内核并存。**

- `LiteOS-M`：面向 MCU，最小可到 128KiB 内存，任务调度、内存池都是为极小资源设计的
- `LiteOS-A`：面向 Cortex-A 的小型设备，有用户态/内核态、进程模型，接近 POSIX
- `Linux`：标准系统使用，OpenHarmony 在其上打了一套补丁集（binder、ashmem、电源管理、驱动适配等）

三套内核的 API 不一样，怎么办？靠 **KAL（Kernel Abstract Layer，内核抽象层）**。它把进程线程、内存、文件系统、网络、外设这几类能力抽象成统一接口，上层部件只认 KAL，不认具体内核。这是"一套代码多内核部署"的第一层魔法。

**（2）驱动子系统，也就是 HDF。**

HDF（Hardware Driver Foundation）不是一个"驱动集合"，而是一个驱动框架，分三层：

- **Host**：驱动宿主，一个 Host 是一个独立的驱动进程/线程环境，挂了可以只重启这个 Host
- **Device**：设备实例，对应一个具体的硬件节点，由 `.hcs` 配置描述
- **Driver**：驱动实现，通过 `HdfDriverEntry` 注册 Bind / Init / Release

它解决的核心问题是**平台解耦和内核解耦**：同一份触摸驱动，在 LiteOS-A 和 Linux 上都能跑，靠的是 HDF 把内核相关操作收进了适配层。这是第二层魔法。

**"这个功能跟硬件直接打交道吗？"** 是 → 内核层（内核子系统或 HDF）；否 → 往上走。

### 2.2 系统服务层：系统真正的"内脏"

这一层是 OpenHarmony 区别于普通 Linux 发行版的地方——它把大量"操作系统能力"做成了常驻服务，而不是塞进内核。

官方把它再分成四组：

**系统基本能力子系统集**：分布式软总线、分布式数据管理、分布式任务调度、公共基础库、多模输入、图形、安全、AI。这一组的关键词是"分布式"——跨设备发现、组网、数据同步、任务迁移都在这里。

**基础软件服务子系统集**：事件通知、电话、多媒体、DFX。这一组是"任何设备都要有的通用服务"。

**增强软件服务子系统集**：智慧屏、穿戴、IoT 的专有业务。按设备形态差异化。

**硬件服务子系统集**：位置服务、用户 IAM、穿戴/IoT 专有硬件服务。这一组是"硬件能力的服务化封装"。

这一层的裁剪粒度是**子系统级 + 功能级**：一个产品可以不要电话子系统，也可以保留电话子系统但去掉视频通话能力。这就是为什么同一套代码能既做手机又做冰箱面板。

从源码角度，这一层的共同特征是**每个服务都是一个 SystemAbility（SA）**，由 samgr 统一注册、按需加载、跨进程访问。第 10 篇会专门拆 samgr 与 IPC。现在只需要记住：**看到 `foundation/` 和 `base/` 下那些 `*_framework`、`*_service` 的仓库，基本都是 SA。**

### 2.3 框架层：应用看到的那个"操作系统"

框架层干两件事：

**一是提供应用编程框架。** 包括 Ability 框架（应用的生命周期、组件、任务栈）和 ArkUI 声明式 UI 框架（组件、布局、动画、渲染）。

**二是提供多语言 API。** C、C++、JS、ArkTS 都能调，底层通过 NAPI 桥接。一个 `@ohos.xxx` 的 TS 接口，往下通常经过：TS 声明 → NAPI 绑定 → C++ 实现 → SA 调用，这条链是第 37 篇的主题。

框架层最容易被误解的一点：**它不是"应用的一部分"，而是"系统的一部分"。** ArkUI 的 `ace_engine` 是系统进程里的代码，应用的 UI 线程跑的是系统库，不是应用自己打包进去的框架。这也解释了为什么统一渲染能把绘制搬到 RS——因为绘制本来就是系统侧的能力。

### 2.4 应用层：HAP 与"系统应用"

应用层是系统应用 + 三方应用。三个包格式要分清：

- **HAP**：应用的功能包，一个应用可以有多个 HAP（entry / feature）
- **HSP**：动态共享包，多个 HAP 共享代码和资源
- **HAR**：静态共享包，编译期就被打进 HAP

7.0 开源清单里的应用包是 HAP、HSP、HAR。`ohos.xml` 中没有 apk、android、aosp 仓库，所以这套树按 HAP 讲。这不能写成“7.0 删掉了 APK 兼容层”，因为当前清单只能证明现在没有这条仓，不能证明它是在 7.0 被删的。

### 2.5 三处关键接缝

层与层之间不是抽象的概念，是三条真实的接缝。后面所有篇章都要在这三条缝上穿来穿去：

| 接缝 | 上游 | 下游 | 交接物 | 对应篇目 |
| --- | --- | --- | --- | --- |
| 系统调用 / KAL | 系统服务层 | 内核层 | 进程、内存、文件、网络 | 81–83 篇 |
| SA / IPC | 框架层 | 系统服务层 | proxy 调用、Parcel 数据 | 18–21 篇 |
| 渲染事务 | 框架层（ArkUI） | 系统服务层（RS） | RenderNode 属性 + 绘制指令 | 28–44 篇 |



### 2.6 一个功能的完整上下行：以"拖动亮度滑块"为例

抽象讲完，用一个最短的完整链路把它落地。选"亮度"，因为它跨了全部四层，而且每一跳都有明确的落点。

**第 1 跳：应用层的组件。** 用户在设置里拖动 `Slider`，`onChange` 回调触发，设置应用的 ArkTS 代码拿到 0–1 的比例值，调用系统提供的亮度接口。这一跳完全在应用进程里，属于应用自己的代码。

**第 2 跳：NAPI 桥接。** ArkTS 调的是 `@ohos.*` 的声明，真正执行的是一个 C++ 函数。NAPI 层负责把 ArkTS 的值转成 C++ 类型、把 C++ 的返回值或异常转回去。这是 ArkTS 进系统服务的主通道，参数类型对不上、对象被提前回收，都会在这里炸。仓颉还有自己的 interop 仓，不要把 NAPI 说成全系统唯一的跨语言口。

**第 3 跳：跨进程到 SA。** NAPI 函数内部不直接干活，它持有一个 proxy，通过 IPC 调到服务侧的 stub。寻址靠 samgr：先 `GetSystemAbility(SA_ID)` 拿到 proxy，再调方法。中间的数据走 `Parcel` 序列化。

**第 4 跳：SA 的业务逻辑。** 服务侧收到请求，先做权限校验（改系统亮度是受限权限，普通应用调不动），再算亮度曲线（线性还是伽马、有没有夜间模式叠加），然后更新内部状态、通知所有订阅者。

**第 5 跳：HDI 到驱动。** SA 调 HDI 接口下发亮度值，HDI 实现转到 HDF 的 display 驱动，驱动最终写到背光控制节点（sysfs 文件或 ioctl）。

**第 6 跳：硬件。** 背光 IC 收到新的占空比，屏幕亮度变化。

反方向也有一条链：硬件状态变化（比如过热降亮度）→ 驱动上报 → HDI → SA → 通知订阅者 → 应用 UI 把滑块位置同步过去。

**这条链的实用价值在于定位。** "拖了滑块屏幕不变"，按六跳逐段排查：

- 滑块能拖但值不生效 → 第 4 跳权限被拒，或第 5 跳 HDI 没实现
- 值生效但重启后丢失 → 没写 `persist` 属性
- 值生效但曲线不对 → 第 4 跳的亮度曲线算错
- 应用里滑块自己跳回去 → 反向链路的订阅没接上

**一条链路，四五个可能的原因，每一段都有明确的代码归属。** 这就是四层架构真正的用处：不是背概念，是把现象切成段。

对应的篇目：亮度业务在第 68 篇，display 驱动在第 41 篇，IPC 在第 10 篇，NAPI 在第 37 篇。同一件事在不同篇章里各出现一次，读的时候自然会把它们连起来。

### 2.7 分层的纪律：三条不能破的线

分层不只是"画着好看"，它有三条硬纪律。破了任何一条，代码在真机上跑不起来，或者过不了评审。

**纪律一：上行只能走接口。**
应用想用系统能力，只能通过 API 或 SA 调用，不能直接打开设备节点、不能直接读写系统服务的内存。违反了会怎样？SELinux 直接拒绝，日志里一条 `avc: denied`，功能静默失效。

**纪律二：下行不能回调应用框架。**
系统服务不能依赖应用层的代码。反过来（应用依赖服务）是允许的，正着来就是循环依赖。这条纪律保证了"服务可以在没有应用的时候正常运行"——开机时桌面还没起来，服务已经全在了。

**纪律三：跨层依赖必须显式声明。**
一个部件依赖另一个部件，必须在 `bundle.json` 的 `deps` 里写清楚。不写也能编过？编不过。构建系统在 `gn gen` 阶段就会报"依赖未声明"。这条纪律的价值是让依赖关系变成可检查的图，而不是口口相传的默契。

**这三条线，本质上是把"架构"变成了"编译期可验证的约束"。** 这也是 OpenHarmony 的部件化比一般"模块化"更进一步的地方：它不靠文档约束，靠构建系统约束。

---

## 3 三种系统类型：一套代码怎么同时喂饱 MCU 和手机

### 3.1 三档定义

| 类型 | 硬件门槛 | 内核 | 图形能力 | 应用框架 | 典型设备 |
| --- | --- | --- | --- | --- | --- |
| mini（轻量） | MCU，最小 128KiB 内存 | LiteOS-M | 轻量图形、无完整窗口系统 | 轻量 JS 框架 | 模组、传感器、穿戴 |
| small（小型） | Cortex-A，最小 1MiB | LiteOS-A | 标准图形框架、视频编解码 | 精简应用框架 | IP Camera、路由器、行车记录仪 |
| standard（标准） | Cortex-A，128MiB 以上 | Linux | 完整 ArkUI + 3D GPU + 硬件合成 | 完整 Ability + ArkUI | 手机、平板、商显、7885 这类板 |

7885 属于 standard，而且是"手机级"的 standard：有 GPU、有多屏、有蜂窝。这让它成为写全链路最合适的样本。

### 3.2 一套代码怎么做到三档复用

这不是"三套代码分别维护"，而是三个机制叠加：

**机制一：部件可裁剪。** 每个部件在 `bundle.json` 里声明自己适配哪些系统类型（`adapted_system_type`），产品配置只挑自己要的部件。mini 产品的配置里根本不会出现 `ace_engine`，那它就不会被编进去。

**机制二：KAL 屏蔽内核差异。** 上层部件写代码时只用 KAL 接口，编译时按目标内核链接不同的实现。

**机制三：同一部件的多实现。** 有些能力在不同系统类型下实现完全不同，比如图形：mini 用轻量图形库，standard 用 Rosen + RenderService。它们对外可能是同一套接口，对内是两套代码。这种"同名不同实现"在源码里很常见，读的时候要看 `BUILD.gn` 里按 `adapted_system_type` 分支的那段。

### 3.3 对写文章的实际影响

写任何一个部件，都要先问一句：**它适配哪几档？** 这决定了：

- 它有没有 mini 版本（决定你读的目录是不是 `*_lite`）
- 它的依赖能不能在 mini 上成立（决定某些代码是不是被条件编译掉了）
- 它的测试用例跑在哪一档上

一个典型例子：图形子系统有 `graphic_2d`（standard）和轻量图形（mini/small）两套。如果不先确认适配范围，打开 `graphic_2d` 去解释"为什么 MCU 上也能画界面"，就会完全讲不通。

### 3.4 7885 在这条坐标轴上的位置

7885 是 standard，而且是 standard 里偏"重"的那一档：

| 维度 | 7885 的实际情况 | 决定了什么 |
| --- | --- | --- |
| 内存 | LPDDR4x，GB 级 | 可以跑完整 ArkUI + RS，不用做内存极限裁剪 |
| 图形 | Mali-G57 四核 | 支持 GPU 合成、支持统一渲染的真实负载 |
| 显示 | 三路独立输出 | 可以写多屏、可以写 DisplayManager |
| 通信 | 5G NSA/SA + WiFi + BT + 星闪 | 蜂窝与短距协议栈都有落点 |
| 传感器 | 五类板载 | 传感器框架可以实写而非纸上推演 |
| 总线 | PCIe 3.0 / USB 3.1 | 外设枚举、总线驱动有真实场景 |

对照一下：如果你手上是一块 mini 的模组（128KiB 内存），这套 105 篇里至少 60 篇你用不上——没有窗口系统、没有 ArkUI、没有多媒体。**这就是为什么"写整个系统"必须挑一块重配置的板子。** 7885 正好是这条坐标轴上"能覆盖全部子系统"的最低成本选项。

---

## 4 子系统 → 部件 → 模块：全系列的坐标系

![图 3｜子系统、部件、模块三级收窄](https://i-blog.csdnimg.cn/direct/2f11ad93c7c04b6d898f9bd421366b9f.png)

> 图 3：三级逐层收窄。子系统的边界在配置里（`subsystems` 分组），部件的边界在 `bundle.json` 里，模块的边界在 `BUILD.gn` 的 target 里。找代码就是在这三级里往下走。

这一节是全篇最重要的部分。后面 100 多篇，每一篇开头都会告诉你"本篇讲的是哪个子系统的哪个部件"，靠的就是这个模型。

### 4.1 子系统（subsystem）：逻辑概念，不是目录

子系统是"功能域"的划分，比如"启动""图形""多媒体""电话"。它有几个特点：

- **是逻辑概念**：一个子系统可以跨多个仓库。比如"启动"子系统对应 `base/startup/init`、`base/startup/appspawn` 等多个仓库
- **可以裁剪**：产品配置里可以整个不要某个子系统
- **有边界**：子系统之间不能随便互相依赖，依赖必须通过部件声明

所以看到"子系统"三个字，不要去找"子系统目录"，它在代码里体现为 `bundle.json` 的 `subsystem` 字段和产品配置的分组。

### 4.2 部件（component）：最小可交付单元

部件是 OpenHarmony 真正的"原子"。官方的定义是：**包含源码、配置文件、资源文件和编译脚本，能独立构建，以二进制方式集成，具备独立验证能力的单元。**

翻译成工程语言，一个部件的标志是：

- 有一个 `bundle.json`（描述自己是谁、依赖谁、怎么编）
- 在自己的目录里有 `BUILD.gn`（描述编成什么）
- 能被别的部件通过 `external_deps` 依赖
- 有自己的测试用例

这是全系列最重要的判断依据：**你要改的东西，几乎一定属于某个部件。找到它的 `bundle.json`，你就找到了它的边界。**

### 4.3 模块（module）：部件内的编译单元

模块是 `BUILD.gn` 里的一个 target，比如一个 `.so`、一个可执行文件、一个 `etc` 配置文件集合。一个部件可以有多个模块。

三者的关系，用一个真实例子说清：

```
子系统 startup
  └── 部件 init
        ├── 模块 init（可执行文件，system/bin/init）
        ├── 模块 init_utils（静态库）
        └── 模块 init_configs（配置文件集合）
```

`startup` 是功能域；`init` 是能独立编、独立验的部件；三个模块是它编出来的具体产物。

### 4.4 一个部件长什么样：bundle.json 的结构

不用记全字段，先记住"五段式"：

```json
{
  "name": "@ohos/init",
  "version": "1.0.0",
  "license": "Apache-2.0",
  "component": {
    "name": "init",
    "subsystem": "startup",
    "adapted_system_type": ["standard", "small"],
    "features": [],
    "deps": {
      "components": ["ipc", "hilog", "bounds_checking_function"],
      "third_party": ["libuv"]
    },
    "build": {
      "sub_component": ["//base/startup/init/services:init"],
      "inner_kits": [],
      "test": ["//base/startup/init/test:unittest"]
    }
  }
}
```

五段分别是：**身份**（name/version/license）、**归属**（subsystem/name）、**适配**（adapted_system_type/features）、**依赖**（deps）、**构建**（build）。

其中三个字段最影响你读代码：

- `adapted_system_type`：决定这个部件在哪些系统类型下参与编译
- `deps.components`：它依赖哪些其他部件（这是子系统之间的合法依赖路径）
- `build.sub_component`：它包含哪些编译目标（顺着这里能走到 `BUILD.gn`）

### 4.5 裁剪发生在哪一层

产品的 `config.json` 是裁剪的现场。结构大致是：

```json
{
  "product_name": "wukong100",
  "device_company": "revoview",
  "board": "wukong100",
  "target_cpu": "arm",
  "subsystems": [
    {
      "subsystem": "startup",
      "components": [
        { "component": "init", "features": [] },
        { "component": "appspawn", "features": [] }
      ]
    }
  ]
}
```

读法是：**子系统列表 → 部件列表 → 特性列表**，三级逐层收窄。一个产品不要电话，就在 `subsystems` 里不写 `telephony`；要电话但不要视频通话，就在 `features` 里关掉对应特性。

这就是"同一份源码编出不同设备"的物理实现。第 35 篇会拿 wukong100 的真实配置逐段讲。

### 4.6 为什么这个模型能省你一半时间

遇到一个需求"我想让开机时多起一个服务"，如果不知道三级模型，你会：全局搜关键词 → 找到一堆文件 → 不知道该改哪个。

知道三级模型，路径是确定的：

1. 这是"启动"子系统的事 → `base/startup/`
2. 启动子系统里，服务拉起归 `init` 部件 → `base/startup/init/`
3. `init` 部件的 `bundle.json` 告诉我它的编译入口 → 顺藤摸到 `BUILD.gn`
4. 服务配置在 `init.cfg` 这类文件里 → 定位到具体解析代码

**四步，从需求到文件。** 这就是坐标系的价值。

### 4.7 三个常见误区

**误区一：把子系统当成目录。**
`foundation/` 下有很多子系统混在一起，一个目录不等于一个子系统。判断靠 `bundle.json`，不靠路径。

**误区二：把部件当成仓库。**
大多数情况一个仓库一个部件，但也有一个仓库多个部件（如 `graphic_2d` 里可能拆出多个部件），也有多个仓库构成一个部件（较少）。以 `bundle.json` 为准。

**误区三：以为模块就是文件。**
模块是编译目标，一个模块可以包含几十个源文件。看 `BUILD.gn` 的 `sources` 才知道它到底编了哪些文件。

### 4.8 一次部件改动的完整路径：六个步骤

把模型变成动作。假设需求是"开机时多起一个自定义服务"，完整走法是这样：

**第一步，把需求翻译成子系统。**
"开机时起服务"属于启动域，对应 `startup` 子系统。这一步靠的是对架构的熟悉，不是搜索。

**第二步，找到具体部件。**
在 `startup` 子系统下，任务由谁执行？`init` 部件负责解析配置和拉起服务，`appspawn` 负责孵化应用，二者分工不同。判断办法：去 gitcode 搜 `"subsystem": "startup"` 的 `bundle.json`，会得到这个子系统的全部部件，再按职责挑。

**第三步，读 `bundle.json` 的 `build` 段。**
`sub_component` 列出的就是编译入口。顺着它打开 `BUILD.gn`，你能看到 `ohos_executable("init")` 这样的目标，`sources` 列出所有源文件。

**第四步，顺着 `BUILD.gn` 进源码。**
从 `sources` 挑主入口（通常有个 `main` 或 `*_service.cpp`），从这里往下读调用链。这一步才是真正读代码，前三步都是找路。

**第五步，如果要新增部件，改产品配置。**
在 `vendor/revoview/wukong100/config.json` 的 `subsystems` 里，找到对应子系统，追加 `{"component": "新部件名", "features": []}`。不改这一步，部件存在但不会进镜像——这是新手最常见的"改了没生效"。

**第六步，确认生效的方式。**
不依赖编译也能确认：看这个部件有没有在 `init.cfg` 里被列成服务、看它的日志 tag 会不会在 hilog 里出现、看它的产物路径是否符合预期（`system/bin`、`system/lib64`）。

**时间分配的经验值**：六步里，第 1、2、5 步占七成时间，真正读代码的第 3、4 步只占三成。很多人反过来，一上来就翻源码，结果读了三天发现读错了部件。

**这也是本系列每篇开头都写明"子系统 / 部件"的原因**——先把路找对，再谈读得深不深。

---

## 5 仓库地图：520 个仓怎么记

### 5.1 按职责分七组

不用记名字，记分组。每组只需要知道"这一组大概管什么"，找的时候按组找。

| 分组 | 代表仓库 | 一句话职责 |
| --- | --- | --- |
| 内核与驱动 | `kernel_liteos_m`、`kernel_liteos_a`、`kernel_linux_*`、`drivers_hdf_core`、`drivers_peripheral`、`drivers_interface` | 三套内核 + HDF 框架 + 外设驱动实现 |
| 构建与工具 | `build`、`developtools_*`、`prebuilts*` | GN/Ninja 构建框架、hdc 等工具链、预编译产物 |
| 启动与基础服务 | `startup_init`、`startup_appspawn`、`hiviewdfx_*`、`powermgr_*`、`security_*`、`account_os_account`、`useriam_*` | 开机、日志与 DFX、电源、安全、帐号、认证 |
| 框架与运行时 | `ability_*`、`arkui_ace_engine`、`arkcompiler_*`、`bundlemanager_*`、`systemabilitymgr_*`、`ipc_*` | 应用模型、UI 框架、ArkTS 运行时、包管理、SA 与 IPC |
| 图形与多媒体 | `graphic_*`、`window_*`、`multimedia_*`、`camera_*`、`image_*` | 渲染、窗口、音视频、相机、图像 |
| 连接与数据 | `communication_*`、`distributeddatamgr_*`、`filemanagement_*`、`netmanager_*` | 软总线、WiFi/蓝牙/星闪、分布式数据、文件、网络 |
| 应用与测试 | `applications_*`、`test_*`、`third_party_*` | 系统应用、测试套件、三方库 |

### 5.2 依赖关系：三个"根"

仓库之间不是平铺的，有三条主干：

**`build` 是构建的根。** 所有部件都要通过它定义的模板（`ohos_shared_library` 之类）来编，它一变，全系统受影响。

**`commonlibrary` 与 `third_party` 是代码的根。** C 库、JSON、日志基础、Skia、libuv 这些公共底座在最下面，几乎所有部件都依赖它们。

**`samgr` 与 `ipc` 是通信的根。** 任何跨进程的服务调用都走这条线。这两个仓库读透了，后面所有 `*_service` 的代码都能顺着看懂。

### 5.3 常改 vs 尽量别碰

| 类型 | 仓库 | 说明 |
| --- | --- | --- |
| 常改 | `applications_*`、`vendor/*`、`device/board/*`、`device/soc/*` | 换产品、改界面、调板级配置，第一线就在这 |
| 谨慎改 | `arkui_ace_engine`、`graphic_*`、`ability_*` | 牵一发动全身，改之前先读透调用链 |
| 别碰 | `third_party/*`、`prebuilts*`、`build/config` | 三方库和预编译产物，改了没法维护，也过不了门禁 |

这条经验很实用：**新手最容易一头扎进 `ace_engine` 改 UI，结果编译一天、效果没有。真正的活大多在 `vendor` 和 `device` 里。**

---

## 6 一次开机发生了什么

这一节是全书的目录。开机链路上每一跳，后面都有对应的篇章。

![图 2｜从按下电源到桌面显示](https://i-blog.csdnimg.cn/direct/473c42bf05424c199968946380ed3b34.png)

> 图 2：开机链路。左侧是阶段，右侧是该阶段主导的部件与对应篇目。注意 init 是分界线：init 之前是引导与内核，init 之后是用户态服务的世界。

### 6.1 六个阶段

**阶段一：引导（U-Boot）**
上电后先跑芯片固化的引导程序，加载 U-Boot，U-Boot 再把 boot 分区里的 kernel + ramdisk 读进内存并跳转。7885 这类板子是"二级启动"形态：先起一个极简的 ramdisk 环境，再由它挂载真正的系统分区。第 47 篇专门讲。

**阶段二：内核**
Linux 内核初始化：内存管理、调度器、驱动子系统注册、挂载根文件系统。此时 HDF 的驱动还没全起来，只有内核自带的基础驱动可用。第 39 篇。

**阶段三：init 登场**
内核起的第一个用户态进程就是 `/system/bin/init`，pid 固定为 1。它做四件事：

1. 解析 `/system/etc/init/` 下的 `*.cfg`，得到"要起哪些服务、什么条件起、起几次"
2. 启动 `ueventd` 处理设备节点（`/dev` 下的东西）
3. 启动参数服务，建立属性系统（`persist.xxx`、`const.xxx` 这类）
4. 按依赖关系并行拉起第一批服务

**阶段四：服务成群起来**
第一批里最关键的三个：

- `hdf_devhost`：驱动 Host 进程，把所有 HDF 驱动按 `.hcs` 配置加载起来
- `samgr`：SA 管理器，之后所有系统服务都在它这里注册
- 各 `foundation` 服务：窗口、渲染、多媒体、通信……它们各自是 SA，向 samgr 报到

**阶段五：应用世界就绪**
`appspawn` 负责孵化应用进程：拉起一个带沙箱、带 SELinux 上下文、带权限集的进程，再在里面加载应用。桌面（launcher）是第一个被孵化的系统应用。

**阶段六：第一帧**
launcher 完成布局、绘制、提交事务，RS 合成，送显，屏幕亮起。**这一帧就是第 17 篇讲的那条链路。**

### 6.2 每一跳对应哪些篇

| 阶段 | 主导部件 | 篇目 |
| --- | --- | --- |
| 引导 | bootloader、分区表 | 47、48 |
| 内核 | `kernel_linux` | 39、92 |
| 驱动加载 | `drivers_hdf_core` | 40–44 |
| init | `startup_init` | 47、98 |
| 服务管理 | `systemabilitymgr` | 10 |
| 跨进程 | `ipc_core` | 10 |
| 应用孵化 | `startup_appspawn` | 09 |
| 界面第一帧 | `arkui` + `graphic` + `window` | 17–31 |

把这张表贴在手边，读任何一篇的时候都知道自己站在开机的哪一段。

### 6.3 一个容易忽略的事实

**开机的大部分时间不在内核，在服务。**

内核启动通常几百毫秒到一秒级，而从 init 起到桌面可用，往往是几秒到十几秒。原因不是服务本身慢，而是**串行等待**：服务之间有依赖，A 没起来 B 就等着。第 55 篇会讲怎么用 bootevent 打点把这段拆开。

这也解释了一个常见现象：改了一个不起眼的服务，开机时间涨了两秒。因为它卡在了启动链的关键路径上。

### 6.4 开机的三个时间点

把开机拆成三段，每段有自己的观测方法和对症手段：

**T1：上电到 init 启动。** 这段是 bootloader 和内核的时间。看内核日志（`dmesg`），关注驱动 probe 的耗时——某个外设驱动探测失败会重试，一重试就是几百毫秒。对应第 39、40 篇。

**T2：init 启动到所有服务就绪。** 这段通常是整条链里最长的一段。看 `bootevent` 打点，关注服务之间的串行等待：A 服务等 B 服务，B 又等 C，链条一长，时间就叠上去。对应第 47、55 篇。

**T3：服务就绪到首帧上屏。** 这段是从 launcher 被孵化、到 RS 提交第一帧。看应用进程和 RS 的日志时间差。对应第 09、17 篇。

**三段里，T2 最有优化空间，也最容易被忽略。** 因为它不像 T1 有明确的内核日志，也不像 T3 有直观的"界面出来"，它是一堆服务在后台排队，慢得沉默。

---

## 7 7.0 清单上能核对的结构，对源码意味着什么

### 7.1 开源树里的应用包是 HAP

`manifest` 仓 `ohos/ohos.xml` 里，`apk`、`android`、`aosp` 的命中是 0。应用包按 HAP、HSP、HAR 读。旧文章里“怎么装安卓应用、兼容层怎么实现”在这棵树上没有对应仓库。

这只说明 7.0 Release 这份清单里没有那条仓。要说“是 7.0 删掉的”，需要 6.1 到 7.0 的删除记录，本篇不写这个结论。

### 7.2 ArkTS 是主路径，不是唯一前端

标准系统上，应用逻辑的主运行时是 `arkcompiler` 的 `ets_runtime`，字节码、解释器、GC 这条链要读透（第 16 篇）。ArkTS 调用系统能力的主通道是 NAPI（第 37 篇）。UI 主入口在 `foundation/arkui/ace_engine`（第 26 篇）。

同一版源码里还有另外两条，不能写成“唯一”：

- `vendor/revoview/wukong100/config.json` 的 `arkcompiler` 子系统列了部件 `jsvm`
- `ohos.xml` 里有仓颉组，例如 `arkcompiler/cangjie_ark_interop`、`interface/sdk_cangjie`、`docs_cangjie`

FA 模型和 Stage 模型仍然要按具体应用的配置看，不要用“7.0 只有一套”把模型差异盖掉。

### 7.3 统一渲染

这是对源码结构影响最大的一条。

7.0 在 7885 上启用统一渲染后：

- 应用进程不再维护独立的渲染线程，只产出渲染节点与绘制指令
- `RSUniRenderThread` 承担光栅化与合成
- 图形栈的责任重新划分：`ace_engine` 管"描述与录制"，`graphic_2d` 管"执行与合成"

对写作者来说，这意味着**渲染链路的讲解顺序要变**：过去是"应用渲染线程 + RS 两条线并讲"，现在是"UI 线程产出 → RS 消费"一条线讲到底。第 17 篇就是这么组织的。

### 7.4 版本影响

7.0 这份开源树的应用包是 HAP，应用主语言是 ArkTS，图形主路径在 `foundation/graphic/graphic_2d` 与 `foundation/arkui/ace_engine`。JS 虚拟机和仓颉还在清单里，读的时候主路和支路要分开，不要先把支路说成不存在。

### 7.5 7.0 新增能力落在哪些仓库

版本升级最实际的问题是"新功能在哪"。7.0 的几个重点新能力，落点大致如下（以 7.0 分支实际代码为准，这里给的是方向）：

| 新能力 | 大致落点 | 说明 |
| --- | --- | --- |
| 模块化对象（ModularObjectExtensionAbility） | `ability_runtime` / `ability_base` | 应用把自己的功能以"模块化对象"暴露给别的应用调用，是应用模型层的扩展 |
| 插件包管理（pluginBundleManager） | `bundlemanager` | 自分发插件的安装与卸载，包管理多了一条插件线 |
| 音频 PCM 处理与播出、广告插播、离线缓存 | `multimedia`（audio / media） | 音频通路能力增强，媒体侧多了业务能力 |
| 文件压缩解压 | `filemanagement` | 应用侧可直接调用压缩能力，不用自带库 |
| HiDebug 内存导出监听 | `hiviewdfx` | 内存快照导出，配合 hidumper 使用 |
| 统一 SDK | `developtools` / SDK 相关仓 | 应用开发套件扩展，偏工具链 |

读这些新能力的正确顺序：**先读接口声明（给应用看的那一层）→ 再读 NAPI 绑定 → 最后读 SA 实现**。倒着读会一头雾水，因为 SA 实现里满是内部状态，看不出这个能力对外是什么样。

---

## 8 怎么读这套源码

### 8.1 三种读法，按目的选

**读法一：先跑通，再读。**
适合建立整体感。先让系统在你手上跑起来（哪怕只是别人的镜像），再回头读代码。人对"见过的现象"理解力远高于抽象代码。

**读法二：沿调用链读。**
适合解决具体问题。从一个现象（点击无响应、开机慢、花屏）出发，顺着日志和调用链一路往下，读到哪算哪。缺点是没有体系，优点是记得牢。

**读法三：按部件读。**
适合系统学习。一次只读一个部件，把它读完：`bundle.json` → `BUILD.gn` → 对外接口 → 内部实现 → 测试用例。

本系列的安排是：**总纲和构建篇用读法一，渲染专题用读法二，子系统篇用读法三。** 三种混着来，才不会读完就忘。

### 8.2 六件工具

**工具一：分支切换。** 在 gitcode 上把分支切到 `OpenHarmony-7.0-Release`。这一步不做，后面全白搭。

**工具二：代码搜索。** gitcode 有仓库内搜索，按符号名搜比按文件名搜有效得多。搜 `RSUniRenderThread` 比搜 `render` 精准一百倍。

**工具三：`BUILD.gn` 当地图。** 想知道一个目录编出了什么，直接看 `BUILD.gn` 的 target 和 `sources`。这比看 README 可靠。

**工具四：`bundle.json` 当边界。** 想知道一个部件依赖谁、被谁依赖，看 `deps` 和 `inner_kits`。

**工具五：日志当路标。** `hilog` 里的 domain 和 tag 是天然的调用链标记。看到一个 tag，搜这个 tag 在代码里的位置，等于顺着路标走。

**工具六：`grep` 关键词。** 找一个功能的入口，最快的办法是搜它在配置里的名字，再搜这个名字被谁读。

### 8.3 一个完整示范

假设现象是"点桌面图标，进入应用要等两秒"。

**第一步，定位阶段。** 两秒的等待，发生在点击之后、界面出现之前。按第 17 篇的十段图，这一段跨了 ①–⑩，但最可能慢的是 ⑥（UI 线程干活）和 ⑨（RS 合成）。

**第二步，看日志。** 拿 hilog 里应用进程的 tag，找点击后的时间戳，看第一个日志和最后一个日志之间隔了多久，中间有没有大段空白。空白在哪一段，问题就在哪一段。

**第三步，进代码。** 如果空白在 UI 线程，去看这个应用的首页布局：是不是一次创建了上百个节点、有没有在 `aboutToAppear` 里做耗时操作。如果是 RS 侧空白，去看这一帧的合成图层数量。

**第四步，验证假设。** 把首页的节点数减半，再点一次。快了 → 假设成立，问题在布局规模。

这个示范里，真正起作用的不是代码知识，是**十段图 + 日志时间戳**。这也是本系列反复强调"先有图，再看代码"的原因。

### 8.4 读代码时问四个问题

任何一个类、任何一个函数，读完问四句：

1. **谁创建它？**（构造点决定了它的生命周期起点）
2. **谁持有它？**（持有者决定了它的作用域）
3. **谁调用它？**（调用者决定了它的输入从哪来）
4. **什么时候释放？**（析构点决定了它会不会泄漏）

这四个问题答完，一个模块基本就通了。答不出来，说明还没读到关键那几行。

### 8.5 六种读错的方式

这一节是"反向经验"，比正面方法更值钱。下面六种姿势，每一种我都见人踩过。

**错误一：从 `main` 函数开始读。**
`main` 通常只做三件事：解析参数、初始化、进主循环。真正的业务在别处。正确入口是**配置**：`init.cfg` 决定起什么服务，`.hcs` 决定加载什么驱动，产品 `config.json` 决定编什么部件。从配置往下读，才知道"为什么会有这个函数"。

**错误二：只读头文件。**
头文件告诉你"有什么"，不告诉你"怎么做的"。更关键的是，头文件里的接口可能有一半在标准系统上根本不会被调用。**读实现，并且读调用者**——调用者才能证明这个接口是活的。

**错误三：无限深追。**
顺着调用链能追到内核，但没必要。给自己设一个边界：**追三层就停**。第一层是本部件的入口，第二层是它调的下游部件，第三层是下游的公共库。第四层开始，除非你有具体问题，否则先记下来，别追。

**错误四：忽略条件编译。**
`#ifdef`、`adapted_system_type`、`features` 这三样东西会让人读到一个"看起来对但实际不生效"的分支。看到一段代码，先确认它在 standard 上编不编、在当前产品上开不开。

**错误五：不看测试用例。**
测试用例是最好的用法文档。一个部件怎么初始化、怎么调用、边界条件是什么，测试里全写着，而且是最新的——因为不过测试就过不了门禁。

**错误六：不看提交记录。**
看不懂一个设计为什么这么写，去看它的引入提交。提交信息里常有"为什么不用另一种方案"。这是官方文档不会告诉你的东西。

**六条合起来一句话：从配置进，从调用者验证，给自己设边界，先确认编不编，看测试，看历史。**

---

## 9 系列路线图

105 篇，八个板块。你不必按顺序读，但建议按板块读。

| 板块 | 篇数 | 内容 | 适合谁 |
| --- | --- | --- | --- |
| 0 总纲 | 4 | 全景、仓库地图、7.0 变化 | 所有人，先读 |
| 1 构建与工程 | 10 | 环境、源码、GN、bundle.json、编译链路、镜像 | 想改代码的人 |
| 2 系统基座 | 13 | init、samgr、IPC、Ability、ArkTS、NAPI、包管理 | 想做系统层的人 |
| 3 渲染专题 | 17 | 一帧十段，从输入到送显 | 想做 UI/图形的人 |
| 4 子系统 | 33 | 通信、数据、安全、DFX、多媒体、应用 | 按需查阅 |
| 5 内核与硬件 | 12 | 三套内核、HDF、SoC、板卡、启动链 | 做移植的人 |
| 6 7885 专属 | 8 | 5G、星闪、GNSS、传感器、PCIe、多屏 | 有这块板的人 |
| 7 调试与贡献 | 6 | hdc、崩溃、测试、性能、PR | 想提代码的人 |

### 9.1 为什么是 105 篇，而不是 30 篇

30 篇能做到"每篇一个话题"，但做不到"每个部件读透"。差别在这三处：

**一个部件至少要两篇。** 一篇讲"它是什么"（职责、源码地图、对外接口），一篇讲"它怎么运转"（内部流程、关键数据结构、坑）。一篇塞完，必然有一半是概念介绍。

**渲染必须拆段。** 一帧跨五个进程，塞进一篇只能写成"应用→框架→系统→屏幕"这种空话。拆成 10 段 17 篇，每一段才讲得动文件级细节。

**板级必须单列。** 7885 的启动链、5G、星闪、GNSS、多屏，这些既不属于通用子系统，也不能塞进"硬件"一章，只能单独成篇。

**但 105 篇不是让你从头读到尾。** 按第 9 章的三条路线走，任何一条路线实际只涉及 20–30 篇。剩下的当手册查。

三条推荐路线：

- **应用侧深入**：01 → 03 → 28–44 → 30/31/32 → 100/101
- **系统侧深入**：01 → 05–14 → 15–27 → 18–21 → 63–65
- **板级移植**：01 → 05–14 → 83–92 → 93–99

---

## 10 术语表与写作约定

后面每篇都会用这些缩写，先统一：

| 缩写 | 全称 | 说明 |
| --- | --- | --- |
| SA | System Ability | 系统能力，由 samgr 管理的服务单元 |
| samgr | System Ability Manager | SA 的注册与查找中心 |
| HDF | Hardware Driver Foundation | 驱动框架 |
| KAL | Kernel Abstract Layer | 内核抽象层 |
| RS | Render Service | 渲染服务进程 |
| WMS | Window Manager Service | 窗口管理服务 |
| MMI | Multimodal Input | 多模输入 |
| DFX | Design for X | 可维可测能力集合（日志、故障、打点、trace） |
| XTS | X Test Suite | 兼容性测试套件 |
| HDI | Hardware Driver Interface | 硬件驱动接口 |

写作约定三条：

1. 路径一律写仓库相对路径（如 `base/startup/init/services/init/main.c`），不写本机绝对路径
2. 不标行号，只标文件与关键类/函数名——行号随版本漂移，反而误导
3. 涉及"必须跑一次才知道"的结论，明确标注是推测还是可推知

---

## 11 第一篇的作业

读三个文件，每个写三句话：它创建了什么、持有什么、对外暴露什么。

1. `base/startup/init/services/init/main.c` —— 看懂 init 作为 pid 1 的第一件事是什么
2. `foundation/systemabilitymgr/samgr/services/samgr/native/source/system_ability_manager.cpp` —— 看懂 SA 注册表长什么样
3. `foundation/arkui/ace_engine/frameworks/core/pipeline_ng/pipeline_ng.cpp` —— 看懂一条 UI 管线由哪些阶段组成

写不出来也不要紧。这三个文件是后面 100 篇里出现频率最高的入口，先把路径记住。
