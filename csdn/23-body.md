# 23｜窗口与 Surface：一个窗口的三张脸

> 系列：OpenHarmony 7.0 Release 源码走读（105 篇）
> 基线：`OpenHarmony-7.0-Release` / API 26 / 展锐 P7885（产品 `wukong100`）
> 本篇定位：渲染专题第 7 篇。22 篇讲“画在哪块内存”，本篇讲“这块内存挂在哪、归谁管、什么时候不画”。
> 说明：源码走读；会话/节点/图层的命名是职责概括，具体类名以 7.0 分支为准。

---

## 1 先说五句结论

**第一句：窗口不是“一块画布”，是三张脸。** 应用侧的**会话**、系统侧的**窗口树节点**、渲染侧的**渲染节点**。**三张脸同名不同物，错一张就出怪现象。**

**第二句：“窗口在”与“有画面”是两件事。** 会话建好了、位置也对，**只要渲染节点没提交，屏幕就是白的**。

**第三句：可见性不是布尔值，是一组判定。** 遮挡、最小化、alpha、裁剪，**四个条件各自独立，任何一个判错都表现为“该画没画”或“不该画还在画”。**

**第四句：窗口属性的每一次修改都是一次跨进程事务。** 拖动时每帧改一次 bounds，**就是每帧一次 IPC + 一次树更新**，这是“拖动比滑动更费”的常见原因。

**第五句：多屏不是“多画几份”，是“一棵树映射到多个目标”。** 三路显示真正贵的地方在**每块屏各自一套合成与送显**，不在窗口本身。

---

## 源码落点（OpenHarmony-7.0-Release）

窗口服务侧的会话管理在 window_manager。应用侧会话和渲染节点不是同一个对象。

路径：`foundation/window/window_manager/window_scene/session_manager/src/scene_session_manager.cpp`

```cpp
sptr<SceneSession::SpecificSessionCallback> SceneSessionManager::CreateSpecificSessionCallback()
{
    sptr<SceneSession::SpecificSessionCallback> specificCb = sptr<SceneSession::SpecificSessionCallback>::MakeSptr();
    specificCb->onCreate_ = [this](const SessionInfo& sessionInfo, sptr<WindowSessionProperty> property) {
        return this->RequestSceneSession(sessionInfo, property);
    };
    specificCb->onDestroy_ = [this](const int32_t persistentId) {
        WSErrorResult result = this->DestroyAndDisconnectSpecificSessionInner(persistentId);
        return result.errCode;
    };
    specificCb->onCameraFloatSessionChange_ = [this](uint32_t accessTokenId, bool isShowing) {
        this->UpdateCameraFloatWindowStatus(accessTokenId, isShowing);
    };
    specificCb->onGetSceneSessionVectorByTypeAndDisplayId_ = [this](WindowType type, uint64_t displayId) {
        return this->GetSceneSessionVectorByTypeAndDisplayId(type, displayId);
    };
    specificCb->onGetSceneSessionVectorByType_ = [this](WindowType type) {
        return this->GetSceneSessionVectorByType(type);
    };
    specificCb->onUpdateAvoidArea_ = [this](int32_t persistentId) {
        this->UpdateAvoidArea(persistentId);
    };
    specificCb->onGetStatusBarDefaultVisibilityByDisplayId_ = [this](DisplayId displayId) {
        return this->GetStatusBarDefaultVisibilityByDisplayId(displayId);
    };
    specificCb->onWindowInfoUpdate_ = [this](int32_t persistentId, WindowUpdateType type) {
        this->NotifyWindowInfoChange(persistentId, type);
    };
    specificCb->onWindowInputPidChangeCallback_ = [this](int32_t windowId, bool startMoving) {
        this->NotifyMMIWindowPidChange(windowId, startMoving);
    };
    specificCb->onSessionTouchOutside_ = [this](int32_t persistentId, DisplayId displayId) {
        this->NotifySessionTouchOutside(persistentId, displayId);
    };
    specificCb->onGetAINavigationBarArea_ = [this](uint64_t displayId, bool ignoreVisibility) {
        return this->GetAINavigationBarArea(displayId, ignoreVisibility);
    };
    specificCb->onGetNextAvoidAreaRectInfo_ = [this](
        DisplayId displayId, AvoidAreaType type, std::pair<WSRect, WSRect>& nextSystemBarAvoidAreaRectInfo) {
        return this->GetNextAvoidRectInfo(displayId, type, nextSystemBarAvoidAreaRectInfo);
    };
    specificCb->onGetFloatNavigationInfo_ = [this](
        DisplayId displayId, std::tuple<bool, WSRect, WSRect>& floatNavagationInfo) {
```

这里截到这个函数的前半段，剩余分支还在同一个文件里。

## 2 定位与边界

**本篇讲四件事：窗口从声明到出画面的七跳、三张脸各自的所有权、可见性四问、以及多屏/分屏为什么把问题放大。**

**边界一：不讲 buffer 分配。** 那是 22 篇。本篇到“拿到一块可写的 Surface”为止。

**边界二：不讲合成算法。** 图层怎么叠在 20 篇，本篇只讲“图层从哪来、什么时候该存在”。

**边界三：不讲输入命中测试。** 触摸怎么找到窗口在 25 篇，本篇只讲“可见性与命中判定为什么必须一致”。

**为什么必须单独讲？** 因为渲染链路上最典型的一类 bug 是“**画面不对但代码没错**”——代码只声明了会话，**另外两张脸没跟上**。不把三张脸分开看，就只能靠猜。

---

## 3 源码地图

窗口横跨三个进程，仓库也是三块：

| 层 | 仓库 / 目录 | 关键文件 | 关键符号 |
| --- | --- | --- | --- |
| 应用接口 | `foundation/window/window_manager/interfaces/kits/` | 窗口与窗口舞台的对外接口 | `WindowStage`、`Window`、`WindowAvoidArea` |
| 应用侧实现 | `foundation/window/window_manager/wm/` | 客户端代理与回调分发 | `WindowImpl`、`WindowSceneSessionImpl`、`WindowSessionImpl` |
| 服务侧（会话） | `foundation/window/window_manager/wmserver/` | `scene_session_manager.cpp`、`scene_session.cpp`、`session_stage.cpp` | `SceneSessionManager`、`SceneSession`、`SessionStage` |
| 服务侧（窗口树） | `foundation/window/window_manager/wmserver/` | 窗口节点与根节点相关实现 | `WindowNode`、`WindowRootNode`、`WindowManagerService` |
| 渲染侧 | `foundation/graphic/graphic_2d/rosen/modules/render_service_base/` | `rs_surface_node.cpp`、`rs_transaction_proxy.cpp` | `RSSurfaceNode`、`RSTransactionProxy` |
| 渲染侧（主流程） | `foundation/graphic/graphic_2d/rosen/modules/render_service/core/pipeline/` | `rs_uni_render_visitor.cpp` | `RSSurfaceRenderNode`、`RSUniRenderVisitor` |
| 多屏 | `foundation/window/window_manager/` 内屏幕会话管理 | 屏幕会话与显示绑定 | `ScreenSessionManager`、`RSScreenRenderNode` |

**读法建议：** 先在客户端找到“声明窗口”的那一行，再顺着 IPC 找服务端的 `CreateWindow` 分支，最后到 RS 找 `RSSurfaceNode::Create`。**三段各读一遍，比从头到尾顺着调用栈读快得多。**

---

## 4 核心数据结构

### 4.1 `WindowOption`：申请窗口时必须交代的六件事

| 字段 | 作用 | 选错的后果 |
| --- | --- | --- |
| 窗口类型 | 决定层级区间与能否获得焦点 | 层级不可控，被系统窗口盖住 |
| 宽高 / 位置 | 初始 bounds | 首帧错位，随后被一次事务纠正（也就是“闪一下”） |
| 是否全屏 | 是否参与避让区计算 | 状态栏压住内容 |
| 是否透明 | 决定像素格式是否带 alpha | 透明窗口出现黑底 |
| 是否可聚焦 | 决定输入归属 | 点击穿透或点不动 |
| 屏幕 ID | 落在哪块屏 | 三路显示下窗口跑到别的屏 |

**一句话：窗口类型是第一决策，它决定了后面所有约束的上限。**

### 4.2 三张脸对应的三个核心对象

| 脸 | 对象 | 持有者 | 生命周期起点 |
| --- | --- | --- | --- |
| 会话 | `SceneSession` | WMS | 应用请求创建窗口舞台时 |
| 窗口节点 | `WindowNode` | WMS 窗口树 | 会话请求显示时 |
| 渲染节点 | `RSSurfaceNode` | RS 树 | 窗口节点创建 Surface 时 |

**关键点：三者不是一对一绑死。** 一个会话可以先后创建多个窗口节点（子窗、弹窗），**一个窗口节点在销毁重建时会换一个渲染节点**。所以“窗口 ID 没变”不代表“渲染对象没变”。

### 4.3 `WindowNode` 上真正影响渲染的四个属性

- **bounds**：位置与大小的唯一真相。
- **zOrder**：层级，**只在同类型区间内有效**。
- **visible**：是否参与本帧的遍历与合成。
- **focusable / focused**：影响输入与视觉焦点态，**不直接决定画不画**。

**这四个属性里，前三个都在事务里；第三个最容易“慢一帧”。**

### 4.4 `RSSurfaceRenderNode`：渲染侧唯一的入口

它在 RS 的树里是一个**带 Surface 的叶子节点**，下面挂着这一窗口自己的子树。它记录 bounds、变换、alpha、可见区域，以及**它消费的那块 buffer 从哪来**。

**读它的价值：** 所有“窗口级”的渲染问题——位置偏了、缩放糊了、圆角没裁、阴影缺失——**最终都落在这个节点的属性上**。

---

## 5 一次建窗的七跳

**第一跳，应用声明。** 应用通过窗口舞台请求一个窗口，**带上 `WindowOption`**。此时应用手里只有“将来会有一个窗口”的期待。

**第二跳，WMS 建会话。** `SceneSessionManager` 建 `SceneSession`，**分配会话 ID，登记到会话表**。这一步不涉及像素。

**第三跳，WMS 建窗口节点。** 会话请求显示时，WMS 在窗口树里挂一个 `WindowNode`，**算层级、算避让区、定初始 bounds**。

**第四跳，WMS 请求 RS 建节点。** 通过事务在 RS 树里创建 `RSSurfaceNode`，**同时把 bounds、zOrder、可见性带过去**。

**第五跳，RS 落树。** RS 在帧开始的一次遍历里把新节点接进树，**并把它标记为“本帧新增”**，需要完整绘制一次。

**第六跳，应用拿到可写的 Surface。** 生产者句柄回到应用，**应用开始录制、提交第一帧 buffer**。

**第七跳，合成与送显。** RS 消费 buffer，按 z 序合成，交给显示侧。

**七跳里最容易断的是第四跳与第五跳之间。** 因为它是**跨进程 + 帧边界**的双重异步：事务发出去了，但本帧的遍历可能已经开始。**这就是“窗口创建后第一帧是白/黑”的机制来源**，不是 bug。

---

![图 23-1｜一个窗口的三张脸：会话、节点、图层](../images/23-01-窗口三张脸.png)

这张图横向四格，其实是“一条声明怎么变成像素”的四个阶段。第一格是应用侧：它只声明属性、拿到句柄，**“不决定在第几层”**——这句是全文最容易被忽略的边界。第二格是服务侧：会话与窗口树在这里合流，**层级、焦点、可见性、避让区**都在这一步定下来，同一棵树上还站着状态栏、导航栏、弹窗，**所以“全屏”永远不等于“最上层”**。第三格是渲染侧：每个窗口在 RS 树里有一个入口节点，**属性变化走事务、帧末统一生效**，这解释了“为什么改完位置要等一帧”。第四格才第一次出现像素：按 z 序合成、按 bounds 裁剪、按屏幕输出。读图时盯住每格底部那句小字，四句话连起来就是“声明 → 定层级 → 建节点 → 出像素”，**任何一格断了，现象都是“窗口在、没画面”**。

---

## 6 窗口类型与层级：为什么“全屏”不等于“最上层”

窗口层级不是一个连续的数字，**是分段区间**。系统窗口（状态栏、导航栏、锁屏、来电）占着高区间，应用窗口只能在低区间里排。

**这带来三个实际后果：**

**后果一：应用设置再大的 zOrder 也盖不住系统窗口。** 想盖住，只能改窗口类型，**而类型往往需要权限**。

**后果二：同区间内才比较 zOrder。** 两个应用窗口之间调层级是有效的；**跨区间调层级是无效的，但不会报错**——这是“调了没反应”的常见来源。

**后果三：子窗口跟着父窗口走。** 弹窗、下拉、悬浮层的层级通常是“父窗口 + 偏移”，**父窗口一动，子窗口整体跟着动**。

**一个实用判断：** 如果你的窗口“偶尔被盖住”，先看**类型**，再看**是否被系统窗口判为遮挡**，最后才看 zOrder。**顺序反了会白查半天。**

---

## 7 焦点、可见性、避让区：三个属性决定“画不画”

这三个属性常被混为一谈，其实职责完全不同：

| 属性 | 回答的问题 | 判错的现象 |
| --- | --- | --- |
| 焦点 | 键盘和输入给谁 | 点得动但打不了字 |
| 可见性 | 这一帧画不画 | 该显示时白屏，或已切走后还在耗电 |
| 避让区 | 内容要避开哪块 | 内容被挖孔/手势条压住 |

**焦点不决定绘制。** 一个窗口可以“可见但失焦”（比如分屏的另一半），**它照样要画**。

**避让区不是“裁剪”，是“约束”。** 它告诉应用“这块你别放关键内容”，**但不会替你把内容挪开**。所以“状态栏压住标题”不是系统 bug，是应用没处理避让区。

**可见性最复杂，因为它有四个独立来源。** 见下图。

---

![图 23-2｜不画，也是正确行为：四种该跳过的窗口](../images/23-02-可见性四问.png)

这张图是全篇最实用的一页：**“不画”不是优化技巧，是正确性的一部分**——一个被完全遮挡的窗口还在满帧出图，就是纯耗电。四格的读法一致：先看“判定依据”，再看“正确动作”，最后看红底的“误判”。第一格考的是“不透明 + 全覆盖”两个条件必须同时成立，只按 z 序判会把该露的盖掉；第二格区分“不可见”与“不在前台”，后者仍可能要出图（比如画中画）；第三格是 alpha 要按整棵子树乘，只乘自己会继续白画；第四格是滚动容器最容易犯的错——只挪内容不改裁剪，边缘残留。**四格的共同点：判定都发生在帧开始时的一次遍历里，所以状态必须在一帧内自洽**；不自洽的表现就是“切走了又闪一下”。

---

## 8 Surface 的创建与所有权

**Surface 是“一块可写的缓冲区队列”的入口，不是一块内存。** 它有三方：

- **生产方**：应用（拿到 producer 句柄）。
- **消费方**：RS（拿到 consumer 句柄）。
- **仲裁方**：队列本身（管状态机与池子）。

**所有权链是这样的：** WMS 决定“这个窗口该有 Surface”，RS 创建节点并持有消费者，**应用拿到生产者**。窗口销毁时，**生产方与消费方都要放**，否则就是 22 篇说的“票不还”。

**一处容易忽略的细节：旋转。** 旋转不是“把画面转 90 度”，而是**窗口 bounds 变了、buffer 尺寸要跟着变**。如果应用仍按旧尺寸提交，**系统只能拉伸**，结果就是“旋转后字体发虚”。

**第二处：透明窗口。** 透明不是“背景设成透明色”，是**像素格式必须带 alpha，且合成时按 alpha 混合**。少了前者，透明区域是黑的。

---

## 9 三路显示与分屏：一窗多屏的放大效应

7885 支持三路显示。这带来三种完全不同的形态：

**形态一，镜像。** 一块内容送多块屏。**成本主要在送显，不在绘制**——绘制一次，合成多次。

**形态二，扩展。** 不同屏显示不同内容。**每个屏一棵目标树**，窗口按屏幕 ID 归属。

**形态三，分屏。** 同一屏内多个窗口分摊空间。**每个窗口各自的 bounds 变小，但层级与焦点关系变复杂**。

**三种形态的共性：窗口本身没变，但“目标”变了。** 所以判断性能问题时要先问一句：**这是“画得慢”，还是“送得多”？**

**一个具体推论：** 三路显示下，**每帧的合成次数是屏数级别**。所以“单屏很流畅、三屏就掉帧”往往不是应用的问题，**是合成与带宽的问题**。这也是为什么本篇要把“目标”和“窗口”分开讲。

---

## 10 关键代码逐段注解

### 10.1 建节点：属性一次带齐

```
// 语义取自 WMS 侧窗口节点创建 Surface 节点的路径
auto surfaceNode = RSSurfaceNode::Create(surfaceNodeConfig, true);
surfaceNode->SetBounds(winRect);            // 位置与大小
surfaceNode->SetFrame(winRect);             // 内容区域
surfaceNode->SetBackgroundColor(argb);
surfaceNode->SetVisible(visible);
parentNode->AddChild(surfaceNode);
```

**为什么 `SetBounds` 与 `SetFrame` 要分开？** 因为**“节点占多大”与“内容铺多大”可以不同**。阴影、圆角、缩放都靠这个差值实现。**只设一个，就会出现“位置对但内容被拉伸”。**

**为什么属性一次带齐？** 每一次设置都可能产生一次属性变更记录，**最后统一提交**。分批设不会更慢，但**漏设一个就会用默认值**，而默认值往往不是你要的。

### 10.2 提交：帧末统一生效

```
// 语义示意：属性变更最终由事务代理统一提交
RSTransactionProxy::GetInstance().FlushImplicitTransaction();
```

**“隐式事务”这四个字的含义是：** 你不需要手工 begin/commit，**框架把一帧内的所有变更攒起来，帧末一次性发**。好处是少 IPC，**代价是“改完不会立刻生效”**。

**这条性质直接影响调试：** 你改了 bounds，**截图里没变，不代表代码没执行**，可能只是还没到提交点。

### 10.3 可见性：一次遍历里判四次

```
// 语义示意：帧开始时的可见性判定
if (IsFullyOccluded(node))   { skip; }   // 完全遮挡
if (!node->GetVisible())     { skip; }   // 显式隐藏
if (GetAlpha(node) == 0)     { skip; }   // 整体透明
if (Intersect(node->GetBounds(), parentClip).IsEmpty()) { skip; } // 裁剪为空
```

**四行的顺序不是随便排的：** 从最便宜的判定开始（遮挡判定依赖上层已算好的不透明区域），**到最贵的（裁剪求交）为止**。**这也是读这段代码能学到的“判定顺序即性能”**。

---

## 11 走读自证：四处证据

**证据一：接口里没有“立即生效”。** 看客户端设置属性的方法，**返回值只有错误码，没有“已应用”**——说明它是异步的，帧末才生效。

**证据二：`Create` 与 `AddChild` 成对出现。** 只 `Create` 不 `AddChild`，节点不在这棵树上，**自然不参与遍历**。这是“对象创建成功但没画面”的经典写法错误。

**证据三：可见性判定有四个分支。** 数一下跳过绘制的条件分支数，**和本篇的四问对得上**，说明这四类是设计内的。

**证据四：屏幕 ID 出现在节点属性里。** 说明“节点归属哪块屏”是节点自身的属性，**不是全局状态**——这直接推出“多屏 = 多目标树”。

**四条都不需要跑设备**：看签名、看调用是否成对、数分支、看字段。**能把“模型对不对”确认到八成。**

---

## 12 设计取舍与八个坑

**取舍一：为什么窗口属性走事务而不是立即 apply？** 因为一帧内可能有几十次修改（拖动、动画），**逐次 IPC 会把 UI 线程拖死**。

**取舍二：为什么层级分段而不是全局有序？** 因为**安全边界**。系统窗口必须永远在上面，**不能让应用靠数字越权**。

**取舍三：为什么可见性由系统判而不是应用报？** 因为应用不知道自己是否被遮挡，**系统才有完整信息**。

**坑一：只建会话不建节点。** 白屏。
**坑二：`Create` 了不 `AddChild`。** 一样白屏，但更难查。
**坑三：拖动时每帧改 bounds。** UI 线程被 IPC 拖慢，**表现为“拖动比滑动卡”**。
**坑四：忽略避让区。** 内容被挖孔或手势条压住。
**坑五：旋转后不重建 buffer。** 拉伸发虚。
**坑六：透明窗口不带 alpha 格式。** 黑底。
**坑七：销毁后仍持有 Surface。** 池子泄漏 + 野提交。
**坑八：跨屏用固定分辨率。** 三路显示下必错。

**八个坑的共同点：** 它们都发生在“三张脸之间”，**不在任何一张脸内部**。所以查问题时**先问“是哪张脸没跟上”**，比读代码有效。

---

## 13 一页速记

一个窗口三张脸：会话（要什么）、窗口节点（放哪、层级、可见性）、渲染节点（怎么画）。三张脸通过 IPC + 帧末事务连接，**任何一张慢一帧，现象都是“白一下”或“错一下”**。窗口类型决定层级区间，**全屏不等于最上层**。焦点、可见性、避让区各管一件事，**只有可见性决定画不画，且有四个独立来源**。Surface 是队列不是内存，旋转要重建 buffer，透明要带 alpha。多屏是“多目标”，成本在合成与送显。

---

## 14 五个练习

**练习一：画出一个弹窗的三张脸。** 它的会话、窗口节点、渲染节点分别由谁创建？**目标：说出弹窗销毁时三者谁先没。**

**练习二：解释“全屏但被状态栏盖住”。** 用层级区间回答。**目标：能说出“该改类型还是改 zOrder”。**

**练习三：数一次拖动中的事务次数。** 拖动 100px，改了几次 bounds？**目标：判断是否该改用“一次提交 + 节点内平移”。**

**练习四：找一个“可见性慢一帧”的现象。** 比如切后台瞬间还闪一帧。**目标：把它归到“判定时机”而不是“代码 bug”。**

**练习五：说出三路显示下“合成次数”与“屏数”的关系。** **目标：区分“画得慢”和“送得多”。**

下面把前面的判断做成可以直接对照的材料。

## 窗口的三张脸，一张对照表

同一个窗口，在源码里会以三种身份出现：应用侧拿到的窗口对象、系统侧的窗口记录、以及真正承载像素的缓冲队列。三者不是“三个东西”，而是“同一件事的三个视角”。排障时最常犯的错，就是拿着应用侧的对象去解释系统侧的记录，或者反过来。判据很简单：如果现象是“尺寸不对”，先看系统侧记录的几何；如果现象是“画了没显示”，先看缓冲队列有没有被提交；如果现象是“动画卡”，先看这三者是不是每帧都在同步。三张脸对不上，才是真问题；对得上而现象仍在，问题多半在下游的合成与上屏，不在窗口层。

一个问题值得单独说：为什么窗口层的问题常常“看起来像别层的问题”。因为窗口只负责“摆放”，不负责“内容”。内容不对，窗口记录完全正常；位置不对，内容可能完全正常。所以判“是窗口还是内容”，最省事的办法是做一次极端对照：把窗口摆到一个空旷位置，只画一个纯色块。如果纯色块的位置、大小、层级都对，那么窗口层是好的，后面所有疑虑都该往内容与合成上移。这个对照只需要改几行，却能省掉“翻三张脸”的全部时间。

第二件事：层的顺序与裁剪。窗口记录的层级决定谁压谁，裁剪决定谁看得见谁。很多“突然不见了”，其实是层级被另一个窗口抢了；很多“边缘被切了”，其实是裁剪区域算错了。判据是看“记录里的层级与裁剪是否与现象一致”，一致就往合成去，不一致就在这里改。

第三件事：生命周期。窗口的创建、显示、隐藏、销毁，每一步都有对应状态。现象若是“偶发空白”，往往是在某个状态切换的中间态画了东西。判据是看“绘制发生时窗口处于什么状态”，这一步能把“偶发”变成“条件”。

三张脸的对照，最后可以压缩成一句可执行的话：先看现象落在“摆、画、合成”哪一段，再看对应那张脸是否自相矛盾，最后才去翻源码。现象、记录、源码这个顺序，比从源码开始猜要快得多。

一句话记住：窗口只决定“在哪、多大、谁在上”，其余都归别人。把这句话贴在排查入口，能省掉大量跨界猜测。

再补一句：窗口的记录是可以“读出来”的，不要靠猜。先把三个视角的记录各取一份，摆在一起看哪一处不一致，这比反复改代码要快，也不会引入新问题。

所以三张脸这件事，说到底是在提醒：同一个东西有多种“事实版本”，而排障就是找出哪两个版本互相矛盾。找到矛盾点，问题就自己露出了一半。
