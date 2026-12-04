# 22｜图形内存：一块缓冲区，三种身份

> 系列：OpenHarmony 7.0 Release 源码走读（105 篇）
> 基线：`OpenHarmony-7.0-Release` / API 26 / 展锐 P7885（产品 `wukong100`）
> 本篇定位：渲染专题第 6 篇。21 篇讲完“谁执行”，本篇讲“执行用的那块内存是谁的”。
> 说明：源码走读；接口名与目录以 7.0 分支为准，路径给出仓库相对位置。

---

## 1 先说五句结论

**第一句：图形内存不是“一块内存”，是“三样东西共用一个名字”。** 句柄（fd）、物理页、虚拟地址，**在三个不同的坐标系里各自成立**。混着说，就一定会写出“传指针给别的进程”这种必挂的代码。

**第二句：跨进程传的永远只是“票”，不是“地”。** 传一次 fd，内核复制一张票、引用计数加一；**物理页一块没动，一个字节也没拷。**

**第三句：真正决定“能不能画”的不是内存够不够，是“池子里有没有空闲的票”。** 池子空了的典型表现不是崩溃，**是这一帧晚交，或者干脆复用上一帧。**

**第四句：七成“图形内存问题”出在两个环节：送票（共享）与还票（释放）。** 其余五步出错会报错，这两步出错**只会“偶发没画面”和“内存缓涨”**。

**第五句：优化图形内存，先看“每帧分配次数”和“每帧拷贝字节”，再看总量。** 总量大不一定卡，**每帧都在申请/释放一定卡。**

---

## 源码落点（OpenHarmony-7.0-Release）

图形缓冲区的队列在 graphic_surface。跨进程传递的是 buffer 句柄，不是进程内指针。

路径：`foundation/graphic/graphic_surface/surface/src/buffer_queue.cpp`

```cpp
static GSError DelegatorDequeueBuffer(sptr<ConsumerSurfaceDelegator>& delegator,
                                      const BufferRequestConfig& config,
                                      sptr<BufferExtraData>& bedata,
                                      struct IBufferProducer::RequestBufferReturnValue& retval)
{
    auto consumerDelegator = delegator;
    if (consumerDelegator == nullptr) {
        BLOGE("Consumer surface delegator has been expired");
        return GSERROR_INVALID_ARGUMENTS;
    }
    auto ret = consumerDelegator->DequeueBuffer(config, bedata, retval);
    if (ret != GSERROR_OK) {
        BLOGE("Consumer surface delegator failed to dequeuebuffer, err: %{public}d", ret);
        return ret;
    }

    ret = retval.buffer->Map();
    if (ret != GSERROR_OK) {
        BLOGE("Buffer map failed, err: %{public}d", ret);
        return ret;
    }
    retval.buffer->SetSurfaceBufferWidth(retval.buffer->GetWidth());
    retval.buffer->SetSurfaceBufferHeight(retval.buffer->GetHeight());

    return GSERROR_OK;
}
```

这是 OpenHarmony-7.0-Release 上该文件的原文。

## 2 定位与边界

**本篇讲四件事：一块缓冲区从申请到复用的完整生命周期、三种身份各自的有效范围、跨进程共享到底共了什么、以及“拿不到 buffer”为什么会变成掉帧。**

**边界一：不讲合成算法。** 图层怎么叠在 20 篇，本篇只讲“叠的东西从哪来”。

**边界二：不讲显示驱动。** DRM 提交、panel 时序在 40 篇与 85 篇，本篇到“把 buffer 交给显示侧”为止。

**边界三：不给具体内存占用数字。** 7885 上不同分辨率、不同格式差得很远，**给数字不如给算法**。

**为什么单列一篇？** 因为渲染链路里所有“莫名其妙”的现象——闪一帧旧画面、滑动偶发顿一下、跑一晚上内存缓涨——**根因八成在这块内存的所有权上**。它不报错，只在时序上体现，**所以必须先把模型建对**。

---

## 3 源码地图

图形内存横跨三个仓库，读的时候不要在一个仓库里找全：

| 层 | 仓库 / 目录 | 关键文件 | 关键符号 |
| --- | --- | --- | --- |
| 接口 | `foundation/graphic/graphic_surface/interfaces/inner_api/surface/` | `surface.h`、`surface_buffer.h`、`buffer_handle.h`、`native_buffer.h` | `Surface`、`SurfaceBuffer`、`BufferHandle`、`NativeBuffer` |
| 队列 | `foundation/graphic/graphic_surface/surface/src/` | `buffer_queue.cpp`、`buffer_queue_producer.cpp`、`buffer_queue_consumer.cpp` | `BufferQueue`、`BufferQueueProducer`、`BufferQueueConsumer` |
| 分配 | `foundation/graphic/graphic_surface/` 内分配服务与 `allocator` 相关实现 | 分配器客户端与 `AllocatorService` 侧 | `GraphicBufferAllocator`、`AllocatorService`、`RequestBuffer` |
| 消费（RS） | `foundation/graphic/graphic_2d/rosen/modules/render_service_base/src/platform/ohos/` | `rs_surface_ohos.cpp`、`rs_surface_handler.cpp` | `RSSurfaceHandler`、`SetBuffer`、`AcquireBuffer` |
| 消费（RS 主流程） | `foundation/graphic/graphic_2d/rosen/modules/render_service/core/pipeline/` | `rs_uni_render_processor.cpp`、`rs_uni_render_visitor.cpp` | `RSSurfaceRenderNode`、`ProcessSurfaceRenderNode` |
| 同步 | `foundation/graphic/graphic_surface/interfaces/inner_api/sync_fence/` | `sync_fence.h` | `SyncFence`、`Wait`、`GetTimeOut` |

**读法建议：** 先看 `buffer_handle.h` 的字段（决定“这块内存长什么样”），再看 `buffer_queue.cpp` 的状态机（决定“什么时候能拿到”），最后看 `rs_surface_handler.cpp`（决定“谁在等”）。**顺序反过来会陷进调用栈里出不来。**

---

## 4 核心数据结构

### 4.1 `BufferHandle`：对一块图形内存的“身份证”

| 字段 | 含义 | 一句话说明 |
| --- | --- | --- |
| `fd` | 文件描述符 | 内核里的门票，**本进程有效，可复制** |
| `width` / `height` | 逻辑宽高 | 你请求的尺寸 |
| `stride` | 步长（一行多少字节） | **可能大于 width×bpp**，对齐所致 |
| `format` | 像素格式 | RGBA_8888、YCBCR_420_888 等 |
| `usage` | 用途位掩码 | CPU 读写、DMA、GPU 纹理……**决定走哪条路** |
| `virAddr` | 映射后的虚拟地址 | **只在本进程有意义** |
| `phyAddr` | 物理地址（部分平台） | 显示侧/加速器可用，**不要当通用手段** |
| `reserveFds` | 附加 fd | 多平面格式的其余平面 |

**一句话：`stride` 不等于“宽 × 每像素字节”，这一条能省掉一半花屏问题。**

### 4.2 `SurfaceBuffer`：`BufferHandle` 的持有者与状态载体

`SurfaceBuffer` 把 `BufferHandle`、同步 fence、以及“这一帧属于谁”的元信息包在一起。它同时实现序列化接口——**这是它能跨进程的前提**：序列化时写的是 `fd` 与元数据，不是像素。

### 4.3 `BufferRequestConfig`：申请时就必须想清楚的四件事

- **宽高**：决定分配大小与步长对齐。
- **格式**：决定平面数与每像素字节。
- **usage**：决定分配器选哪一路，以及后续能不能直接给 GPU/显示用。
- **超时**：决定“池子空了是等还是失败”。**这是掉帧行为的开关。**

### 4.4 `BufferQueue` 的四个状态

一块 buffer 在队列里只会处于四种状态之一：

```
FREE  ──dequeue──▶ DEQUEUED ──queue──▶ QUEUING ──acquire──▶ ACQUIRED ──release──▶ FREE
```

**读这段状态机的价值：** 你能一眼看出“卡在哪”。`DEQUEUED` 卡住 = 生产者拿了不还；`ACQUIRED` 卡住 = 消费者拿了不放；`QUEUING` 卡住 = 没人来取。**三种卡法的现象完全不同。**

### 4.5 `SyncFence`：票之外的第二个许可

引用计数只回答“这块地还在不在”，**不回答“内容写完没有”**。写方在提交时附一个 fence，读方在真正读取前等它。**少了这个等待，就是“偶发半张旧图”。**

---

## 5 一块缓冲区的一生：七个环节

**环节一，定参数。** 宽高、格式、usage、超时。**这一步定错了，后面全部白做**——格式选错要转换，usage 选错要走慢路径，超时选错会“该等的时候失败”。

**环节二，选分配器。** 显示用、GPU 用、相机用，**往往不是同一个池子**。池子的划分是为了满足“物理连续/不可换页/带宽”这些硬件约束。

**环节三，分配得句柄。** 分配器在预留区切一块，返回 fd 与元数据。**此时还没有虚拟地址**。

**环节四，映射并初始化。** CPU 要写就得先 mmap。**新分配的 buffer 内容是不确定的**，不填一次就看到脏数据。

**环节五，送票。** 跨进程时内核复制 fd，引用计数加一。**物理页原地不动。**

**环节六，使用与同步。** CPU 写、GPU 读、显示侧扫，**三方靠 fence 排队**，不靠 sleep。

**环节七，还票与复用。** 消费者 release，状态回 `FREE`，**池子收回**。计数归零才真正释放物理页。

---

![图 22-1｜一块缓冲区，三种身份：权、地、窗](../images/22-01-三重身份.png)

这张图要读的是“三列不是三个东西，是同一个东西的三个面”。左列“权”是 fd：可以复制、可以传、引用计数加一，**但它本身不指向任何像素**；中列“地”是物理页与 IOMMU 映射：全系统只有一份，**不能换页、不能迁移，所以必须预留分池**；右列“窗”是每进程各自的虚拟地址：**只对 CPU 有效，传给别的进程就是一个错误的门牌号**。读图的顺序是从左往右，每往右一步问一句“这个东西能不能跨进程”：票能，地不能搬，窗不能传。图下方的三行小字是三种典型误用——把窗当地传、把票当许可、把地当无限量。把这三个误用记住，本篇后面所有的“坑”都能自己推出来。

---

## 6 分配：为什么图形内存“不能随便给”

普通 `malloc` 给你的是“虚拟地址 + 可换页的物理页”。图形内存的要求正好相反：

**要求一，物理上要能“被设备直接读”。** 显示控制器、GPU、相机 ISP 走的是 DMA，**它们看的是物理地址或 IOMMU 映射后的地址，不是你的虚拟地址**。所以这块内存必须“钉住”，不能换页。

**要求二，生命周期要跨进程。** 应用申请的 buffer，RS 要读，显示侧要扫。**三方不同进程，靠 fd 传。**

**要求三，访问模式要可预期。** 一块 1080p RGBA 就是 8MB 量级，**每帧重新分配就是每帧几 MB 的抖动**。所以图形内存几乎总是“池化 + 复用”，而不是“用时申请”。

**结论：图形内存的分配器本质上是一个“带硬件约束的池子管理器”。** 你申请的不是“内存”，是“池子里的一个位置 + 一张票”。**这也解释了为什么“内存还剩很多”却依然拿不到 buffer**——池子是按用途和尺寸切开的，空闲总量和可用块是两件事。

---

## 7 共享：传的是票，不是地

跨进程共享的完整动作只有三步：

1. **序列化**：把 `fd`、宽高、步长、格式、usage 写进 Parcel。
2. **内核复制 fd**：接收进程拿到一个新的 fd 号，**指向同一份内核对象**，引用计数加一。
3. **接收侧 mmap**：得到自己的虚拟地址。

**三步里没有一步在拷像素。** 所以“跨进程共享一块 8MB 的图”，成本是“几个字节的元数据 + 一次内核对象复制”，**不是 8MB 的 memcpy**。

**这条性质带来两个直接推论：**

- **推论一：共享很便宜，滥用很贵。** 便宜在传，贵在“谁负责改、谁负责等”。共享一块 buffer 而不约定 fence，就是给自己造一个竞态。
- **推论二：指针绝对不能传。** 虚拟地址是进程私有的，**传过去 100% 段错误或者读到别人家的数据**。这也是为什么所有跨进程图形接口都只认 fd。

**一个容易忽略的点：fd 也会泄漏。** 每复制一次就多一张票，**接收侧 close 掉只是还自己那张**；只要有一方不还，物理页就永远回收不了。**“内存缓涨”最常见的形态就是 fd 数缓慢上涨。**

---

## 8 使用：CPU、GPU、显示三条读者

同一块 buffer，三个读者，三种读法：

| 读者 | 靠什么访问 | 关键约束 |
| --- | --- | --- |
| CPU | `virAddr` | 要先 cache 同步，写完要 flush |
| GPU | texture 绑定（通常基于 fd 或 phyAddr） | usage 必须带 GPU 位，否则走慢路径 |
| 显示侧 | DMA / IOMMU 映射 | 格式与步长必须被硬件支持 |

**三条读者里最容易出错的是“CPU 写完直接给 GPU”。** CPU 写进的是 cache，GPU 读的是内存；**没有 flush 就是读到旧内容**。反过来 GPU 写完给 CPU 读，也要 invalidate。

**显示侧的特殊性：它会“异步地、整帧地”扫这块内存。** 所以“送显后立刻改这块 buffer”是经典错误——**你改的时候它正在扫，屏幕上是撕裂的**。正确做法是“送显的 buffer 在你手里就不该再动”，等它被 release 回来再用。

**在统一渲染下多了一层：RS 是消费方，应用是生产方。** 应用提交的是“指令 + 句柄”，RS 决定什么时候真正读。**所以应用侧“画完就改”在分离渲染里可能侥幸能跑，在统一渲染里更容易暴露。**

---

## 9 回收：池子与引用计数

**回收有两级：**

**第一级，逻辑回收（release）。** 消费者用完了，把 buffer 还给队列，状态回 `FREE`，**这块内存重新可被 dequeue**。这一步不释放物理页。

**第二级，物理回收（计数归零）。** 所有 fd 都关闭、所有引用都消失，**物理页才还给分配器/系统**。

**两级分开的意义：** 让“每帧复用”成为常态。**一帧 16.7ms，如果每帧都走物理回收，光分配开销就吃掉预算的一大块。**

**池子的深度决定行为：**

- **双缓冲**：生产与消费严格交替，**池子最容易空**，延迟低但抗抖动差。
- **三缓冲**：多一块周转，**能吸收一次抖动**，代价是多 8MB 量级的内存和最多一帧的延迟。
- **四缓冲以上**：只在特殊场景（高刷、多屏）有意义，**多数时候是白占内存**。

**“掉帧”在内存侧的准确表述是：** 这一帧需要一块空闲 buffer，池子里没有，**生产者要么阻塞等待（晚交），要么立即失败（复用上一帧）**。两种都不打日志，**只体现在帧时间与画面上**。

---

![图 22-2｜七个环节，两个会出事：送票与还票](../images/22-02-七环节与池子.png)

这张图把生命周期拆成横向七格，读法是“先看颜色，再看底部三张卡”。前四格与第六格是蓝的——参数、分配器、分配、映射、使用与同步，**这些步骤错了会报错，定位不难**；第五格（送票）与第七格（还票）是红的，**这两步错了不报错**：送票漏了 fence，读到半张旧图；还票漏了 release，池子慢慢枯竭。底部三张卡是全篇的浓缩：池子空了不报错（阻塞或复用上一帧）、三个指标不在默认面板里（每帧分配次数、每帧拷贝字节、等待时长）、票不等于许可（引用计数只管“地在不在”，fence 才管“写完没有”）。**读这张图的目标，是形成“先查红格”的条件反射。**

---

## 10 关键代码逐段注解

### 10.1 申请：先拿配置，再要 buffer

```
// 伪代码，语义取自 graphic_surface 的 BufferQueue 生产者路径
BufferRequestConfig cfg;
cfg.width  = w;
cfg.height = h;
cfg.strideAlignment = 0;                 // 交给分配器按格式对齐
cfg.format = GraphicPixelFormat::GRAPHIC_PIXEL_FMT_RGBA_8888;
cfg.usage  = BUFFER_USAGE_CPU_WRITE | BUFFER_USAGE_MEM_DMA;
cfg.timeout = 0;                         // 0 = 不等待，立刻返回
sptr<SurfaceBuffer> buf;
GSError ret = producer->RequestBuffer(buf, cfg);
```

**为什么 `timeout` 要显式写 0 或非 0？** 因为它是“这一帧的命运开关”。**写 0 意味着“拿不到就这一帧不画”**，适合可丢帧的动画；**写非 0 意味着“宁可晚交也要拿到”**，适合首帧与关键交互。**默认值往往是最糟的那个——它既等又不够久。**

**为什么 `usage` 要带 DMA？** 因为不带的话，分配器可能给你一块“只能 CPU 访问”的内存，**后续给 GPU 或显示侧时会被迫走一次拷贝**。拷贝在哪一层发生往往看不见，**只体现为“这一路怎么这么慢”**。

### 10.2 映射：`virAddr` 是懒得到的

`SurfaceBuffer` 拿到时 `virAddr` 常常是空的。**第一次访问才触发映射**。所以“分配完立刻 memset 一次”不只是为了清脏数据，**也是把映射成本从“渲染关键路径”挪到“准备阶段”**。

### 10.3 送票：序列化只写元数据

```
// 语义示意：SurfaceBuffer 的序列化
parcel.WriteInt32(handle->width);
parcel.WriteInt32(handle->stride);
parcel.WriteInt32(handle->format);
parcel.WriteInt32(handle->usage);
parcel.WriteFileDescriptor(handle->fd);   // 内核复制 fd，计数 +1
```

**注意最后一行：写的是 fd，不是地址。** 这一行就是“跨进程共享”的全部秘密。**任何试图 `WritePointer` 的实现都是错的。**

### 10.4 消费：RS 侧“取、等、用、还”

```
// 语义取自 render_service_base 的 RS 侧 Surface 消费路径
sptr<SurfaceBuffer> buffer;
int32_t fence = -1;
surface->AcquireBuffer(buffer, fence, timestamp, expectedPresentTime);
// 1) 等 fence：确保生产方写完了
// 2) 用 buffer 做绘制/合成
// 3) 用完之后 ReleaseBuffer，状态回 FREE
surface->ReleaseBuffer(buffer, -1);
```

**四步里最容易漏的是第 3 步。** 漏了不会立刻出问题：**前几十帧照常，第 N 帧开始“闪旧画面”，因为你把池子耗光了。** 这也是为什么这类问题总在“跑了一段时间之后”才出现。

---

## 11 走读自证：不打点也能确认的四处证据

**证据一：状态机只会往回走。** 读 `buffer_queue.cpp`，看 `RequestBuffer` 失败时返回的错误码。**如果存在 `NO_BUFFER` 这类返回值，就证明“池子空”是被设计成正常路径的**，而不是异常。

**证据二：序列化只写元数据。** 读 `SurfaceBuffer` 的序列化实现，**数一下写入了几个字节**。如果和“宽 × 高 × 4”无关，就证明跨进程不拷像素。

**证据三：release 与 acquire 成对出现。** 在 RS 侧消费路径里数 `AcquireBuffer` 与 `ReleaseBuffer` 的出现次数。**成对且在同一作用域内，说明“用完必还”是约定；不成对，说明有分支漏了。**

**证据四：fence 一定伴随 buffer 传递。** 看 `AcquireBuffer` 的签名里是否带 fence 出参。**带了就说明同步是协议的一部分**，不是调用方可选动作。

**这四条都不需要跑设备**：读签名、读返回值、读序列化字段，就能把“模型对不对”确认到八成。剩下两成（具体耗时、池子深度）**必须实机，但那是调优，不是理解**。

---

## 12 设计取舍与八个坑

**取舍一：为什么不给“无限池子”？** 因为图形内存不可换页，**总量是硬上限**。池子开大，等于把整机可用内存切走一块，**换来的只是“更抗抖动”**。

**取舍二：为什么用 fd 而不用共享内存 key？** fd 有明确的生命周期与引用计数，**内核帮你管“谁还活着”**；key 需要自己做引用管理，容易泄漏。

**取舍三：为什么默认双缓冲？** 延迟最低。**代价是抗抖动最差。** 三缓冲是“用内存与延迟换稳定”，**该不该换取决于场景，不是取决于默认值。**

**坑一：把 `stride` 当 `width × 4`。** 逐行拷贝必花屏。
**坑二：传指针跨进程。** 必崩或读到脏数据。
**坑三：忘记 release。** 池子枯竭，表现为“跑一会儿就开始闪”。
**坑四：送显后改 buffer。** 撕裂。
**坑五：CPU 写完不 flush。** GPU 读到旧内容。
**坑六：usage 缺位。** 悄悄走一次拷贝，慢得没道理。
**坑七：每帧新建大 buffer。** 分配抖动，帧时间毛刺。
**坑八：只看总内存不看 fd 数。** 泄漏被总量掩盖，直到某一刻突然拿不到。

**八个坑的共同点：** 它们**都不在编译期报错，也不在日志里喊**。所以图形内存这一块，**“知道有这几个坑”比“会调 API”重要得多**。

---

## 13 一页速记

一块图形内存有三种身份：fd 是票（可复制、可传、计数加一）、物理页是地（唯一、不可换页、必须预留）、虚拟地址是窗（每进程一份、不可传）。跨进程共享只复制票，不搬地。生命周期七个环节，只有送票与还票两步不报错，也正好是七成问题的来源。能不能画不取决于内存够不够，取决于池子里有没有空闲的票；池子空了只会晚交或复用上一帧。优化先看每帧分配次数与每帧拷贝字节，再看总量。

---

## 14 五个练习

**练习一：数一次 `stride` 与 `width` 的差。** 拿一个 1080p 的 buffer，算 `stride - width × 4`。**目标：能说出这个差值来自哪种对齐。**

**练习二：找出一次“acquire 没有 release”的分支。** 在任意消费路径里找异常返回。**目标：确认异常分支是否也还了票。**

**练习三：画出你这条链路上的三个池子。** 应用、RS、显示侧各用什么分配器。**目标：能说出“谁和谁共享同一个池子”。**

**练习四：把一次掉帧归到“算慢”还是“等 buffer”。** 看帧时间的分布：均匀拉长是算慢，**台阶式是等**。

**练习五：解释“内存还剩 2GB 却拿不到 buffer”。** 用池子切分与 usage 约束回答。**答不出来，说明第 6 节还没读透。**
