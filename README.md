# OpenHarmony 7.0 源码走读

> 基线：OpenHarmony-7.0-Release（API 26）｜设备：展锐 P7885（board `hardmony/oriole`）
> 以部件为最小交付单元、沿调用链逐跳走读源码的系列。路径到文件级，时序图逐跳标注文件名与函数名。

## 专栏目录

| 篇号 | 标题 | 链接 |
| --- | --- | --- |
| 01 | 01｜开篇：OpenHarmony 7.0 是什么，以及怎么读它的源码 | [阅读](articles/01-开篇-7.0全景与阅读方法.md) |
| 02 | 02｜仓库全景与源码目录解剖 | [阅读](articles/02-仓库全景与目录解剖.md) |
| 03 | 03｜GN 与 Ninja：两条命令背后发生了什么 | [阅读](articles/03-GN与Ninja-构建系统解剖.md) |
| 04 | 04｜编译产物解剖：out 目录里到底有什么 | [阅读](articles/04-编译产物解剖.md) |
| 05 | 05｜代码修改的第一原则：改什么、改哪里、怎么验证 | [阅读](articles/05-代码修改的第一原则.md) |
| 06 | 06｜日志系统：一条日志从代码走到你眼前 | [阅读](articles/06-日志系统-hilog.md) |
| 07 | 07｜崩溃与异常：从一次 SIGSEGV 到一份可读的栈 | [阅读](articles/07-崩溃与异常.md) |
| 08 | 08 进程与线程：一个应用是怎么被拉起来的 | [阅读](articles/08-进程与线程.md) |
| 09 | 09 应用启动全链路：从点击图标到首帧上屏 | [阅读](articles/09-应用启动全链路.md) |
| 10 | 10 IPC 与 SAMgr：跨进程通信的地基 | [阅读](articles/10-IPC与SAMgr.md) |
| 11 | 11 内存：从申请到回收的一条链 | [阅读](articles/11-内存管理.md) |
| 12 | 12 存储与文件系统：数据落在哪里 | [阅读](articles/12-存储与文件系统.md) |
| 13 | 13 电源与性能：谁在决定跑多快 | [阅读](articles/13-电源与性能.md) |
| 14 | 14 包管理：一个 HAP 从安装到运行 | [阅读](articles/14-包管理与签名.md) |
| 15 | 15 应用框架：Ability 与生命周期 | [阅读](articles/15-Ability与生命周期.md) |
| 16 | 16｜ArkTS 运行时：字节码怎么跑起来 | [阅读](articles/16-ArkTS运行时-字节码怎么跑起来.md) |
| 17 | 17｜渲染全景：一次点击，怎么变成屏幕上亮起的一帧 | [阅读](articles/17-渲染全景-一次点击到屏幕亮起.md) |
| 18 | 18｜图形栈：Rosen 节点树与 RenderService 的服务化 | [阅读](articles/18-图形栈-Rosen节点树与RenderService.md) |
| 19 | 19｜布局与绘制流水线：两趟测量，一次录制 | [阅读](articles/19-布局与绘制流水线.md) |
| 20 | 20｜合成与上屏：从图层到点亮屏幕 | [阅读](articles/20-合成与上屏.md) |
| 21 | 21｜统一渲染：7.0 把责任重新划了一遍 | [阅读](articles/21-统一渲染-责任重新划分.md) |

## 系列约定

```
分支     OpenHarmony-7.0-Release
产品     ./build.sh --product-name oriole --ccache
产物     out/oriole/packages/phone/images/
板卡     device/board/hardmony/oriole
芯片     device/soc/spreadtrum
```
