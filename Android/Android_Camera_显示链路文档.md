# Android Camera 显示链路文档（Surface / BufferQueue / SurfaceFlinger 与相机预览显示）

> 本文档回答一个串联图形栈与相机的问题：**相机帧从 HAL 出来之后，是怎么一步步走到屏幕上的？** 前半部分讲图形显示体系的四个核心对象（Surface / BufferQueue / SurfaceFlinger / HWC）与两大预览消费端（SurfaceView / TextureView），后半部分把它们落到相机预览上：两条显示路径的完整时序、时延对比、旋转处理、首帧账、背压与坑位。
>
> 整理日期：2026-11-29。材料按仓库惯例分层：**A 层** = AOSP 官方图形文档 / 官方 API 参考；**B 层** = 通行工程知识；**C 层** = 实测经验（Camera2Demo 等，显式标注）。
>
> **与已有文档的分工（避免重复）**：BufferQueue/BLASTBufferQueue/SurfaceFlinger/vsync 三相位的**源码级逐段分析**在《Android_Camera_源码链路文档》第 5 章；trace 上怎么观察各消费端在《Android_Camera_Trace分析文档》1.7 与 4.6；本文是**显示体系全景图 + 相机预览关系**的专题整合，凡深入细节处均指路对应章节。

## 文档结构

| 章节 | 内容 | 适合 |
|---|---|---|
| 第 1 章 图形栈全景 | 三方角色、UI 帧与相机帧的两条生命线、三要素（buffer/fence/vsync）、Surface 的诞生链、新旧提交流程对比 | 建立全局图 |
| 第 2 章 核心对象 | Surface/SurfaceControl、BufferQueue 状态机、BLASTBufferQueue、Fence 双视角、单/双/三缓冲取舍 | 弄懂机制 |
| 第 3 章 SurfaceFlinger 与合成 | Layer、HWC vs GPU 合成与判定因素、pre-rotation、相机层在 SF 里的两种形态 | 系统向 |
| 第 4 章 消费端家族 | 六大消费端八维对比、SurfaceView 生命周期与开流时机、多流并发组合 | 选型 |
| 第 5 章 相机预览显示 | 直通与 GL 中转两条路径时序图、时延帧数账与选型决策、旋转两套解法、首帧上屏账、帧率匹配、背压、坑位清单 | **核心章** |
| 第 6 章 定位与优化 | dumpsys 输出判读、trace 观察点、症状速查表、优化清单 | 排障 |
| 第 7 章 面试速记 | 10 条一句话结论 | 冲刺 |

## 与其它文档的关系

- 配套题集：《Android_Camera_显示链路面试题》（56 题，8 板块：图形栈/BufferQueue/Fence/SF 合成/消费端选型/预览实战/定位/场景设计），用于自测与面试准备，答案逐题回溯本文章节；
- **源码级细节**：BufferQueue 生命周期/gralloc/三对生产消费者（《源码链路文档》5.1）、BLASTBufferQueue 逐成员（5.2.2）、SF 工作循环（5.2.3）、直通全链时序（5.2.4）、VSync 三相位（5.4.3）——本文只给概览并指路；
- **trace 观测**：四类消费端的 track 特征（《Trace分析文档》1.7）、ImageReader 背压传导链（4.6）、掉帧判读（第 3~4 章）；
- **接口语义**：ImageReader/maxImages（《接口文档》1.8）、相机预览 API（《接口文档》第 1 章）；
- **性能与算法**：TTFF/首帧 t0~t6 与帧预算分账（《性能分析文档》第 3~4 章）、内存峰值算例（第 6 章）、GL 中转的完整实现（《算法集成文档》第 2 章）；
- **实测经验**：TextureView 旋转补偿的踩坑与修正、surfaceDestroyed 立即关流（`demo/Camera2Demo`，C 层）。

## 建议阅读路径

1. 第 1~2 章建立"生产者-消费者 + 合成"的图形语言（20 分钟）；
2. 选型直接看第 4 章对比表与 5.3 决策表；
3. 做相机预览必读第 5 章（两条路径时序 + 旋转 + 首帧 + 背压）；
4. 排障用第 6 章 dumpsys/trace/速查表；
5. 面试前过第 7 章速记，再用配套题集（56 题）逐板块自测。

---

# 第 1 章 图形栈全景

## 1.1 三方角色（A 层：[AOSP 图形架构](https://source.android.com/docs/core/graphics/architecture)）

| 角色 | 所在进程 | 职责 |
|---|---|---|
| 生产者（App/相机 HAL/解码器） | 各自进程 | 持有 Surface，dequeue→写入图形缓冲→queue |
| **SurfaceFlinger（SF）** | 独立 native 进程（init 启动，进程名 `surfaceflinger`） | 收集所有 Layer，按 vsync 节拍决定合成策略并送显 |
| **HWC（Hardware Composer）** | SF 进程内的 HAL 模块 | 用显示控制器 overlay 硬件合成（能合成的层直通，合不了的回退 GPU） |
| BufferQueue / BLAST | 跨进程（frameworks/native libgui） | 生产者与消费者之间的缓冲区环形队列 + 跨进程通信 |
| WMS（WindowManagerService） | system_server | 窗口管理者：为每个窗口创建 SurfaceControl/Layer，管理 z 序与窗口动画 |

```mermaid
flowchart LR
    subgraph APP["App / 相机进程"]
        P1["View 树绘制<br/>(RenderThread)"]
        P2["相机 HAL/解码器<br/>(直接产出帧)"]
        S1["窗口 Surface<br/>(BLASTBufferQueue)"]
        S2["预览 Surface<br/>(SurfaceView/SurfaceTexture)"]
    end
    subgraph SYS["系统侧"]
        WMS["WMS<br/>窗口/SurfaceControl"]
        L["SF Layer 状态收集<br/>(transactions)"]
        HWC["HWC 合成策略<br/>overlay / GPU 回退"]
    end
    DISP["Display<br/>(屏幕)"]
    P1 --> S1 --> L
    P2 --> S2 --> L
    WMS -.->|"创建/管理"| L
    L --> HWC --> DISP
```

## 1.2 两条"生命线"：UI 帧与相机帧

| | UI 帧（View 体系） | 相机预览帧（直通路径） |
|---|---|---|
| 生产者 | App RenderThread | 相机 HAL（ISP 管线） |
| 途经 | View 树 → 窗口 Surface → BLAST → SF | HAL → SurfaceView 的 BufferQueue → SF |
| App 主线程参与 | 是（Choreographer/Traversal） | **否**（App 只持有 Surface，绘制零参与） |
| 节拍 | 跟随 VSYNC app 相位（Choreographer） | 跟随 sensor 出帧率，与 vsync 不对齐（→《源码链路文档》5.4.2） |

**关键认知**：相机预览的直通路径里，"App 的 UI 渲染管线"根本不在数据通路上——这正是它低时延的原因，也是 SurfaceView"动画受限"的原因（它不在 View 层级里）。

## 1.3 三要素：buffer / fence / vsync

1. **buffer**：gralloc 分配的图形缓冲（DMA-buf 句柄可跨进程映射，→《源码链路文档》5.1.2）；
2. **fence**：跨进程的"读写完成"信号量，保证异步流水线不撕裂帧（→ 2.4）；
3. **vsync**：屏幕刷新节拍，SF 与 App 各有一个相位（→《源码链路文档》5.4.3 三相位）。

## 1.4 Surface 的诞生链：App 怎么拿到"能画的东西"（B 层通行结论）

以普通窗口为例（SurfaceView 的独立层同理，只是申请入口不同）：

```text
App: WindowManager.addView(view, params)
  └→ ViewRootImpl.setView()
      └→ binder: Session.addToDisplay() → WMS
          └→ WMS 创建 WindowSurfaceController + SurfaceControl（SF 侧 Layer 随之建立）
          └→ 把 SurfaceControl 的句柄回传 App
App: ViewRootImpl 持有 Surface → performTraversals 用它作为绘制目标
```

- **SurfaceControl 在 SF 侧，Surface 在 App 侧**：前者是"图层遥控器"（z 序/位置/alpha），后者是"画布入口"（BufferQueue 生产端）；
- **SurfaceView 的独立层**：View 挂载后由 ViewRootImpl 代替它向 WMS 申请**自己的 SurfaceControl**（与宿主窗口平级的 Layer），所以它的内容不经过 View 绘制（→ 4.2）；
- 相机 App 拿到的预览 `Surface`（来自 `SurfaceHolder.getSurface()` / `TextureView.getSurfaceTexture()` / `ImageReader.getSurface()`）就是这条链创建好的生产端——**App 只是把它递给相机框架，帧由 HAL 直接写**。

## 1.5 新旧提交流程对比：旧 latch vs BLAST（概览，源码级→《源码链路文档》5.2.2）

| | 旧流程（Android 11-） | BLAST（Android 12+ 默认） |
|---|---|---|
| BufferQueue 归属 | App（生产者）与 SF（消费者）**共享同一个跨进程队列** | App 自己既是生产者也是消费者（单进程队列） |
| 提交方式 | `queueBuffer` 跨进程，SF 在下一个周期 latch | buffer 直接塞进 `SurfaceControl.Transaction`，one-way binder **原子提交** |
| 缓冲语义 | 多缓冲 + SF 持有 | **单缓冲**（`mMaxAcquiredBuffers=1`）+ `releaseBufferCallback` 闭环 |
| 原子性 | 窗口属性与 buffer 分离提交（可能出现"位置变了内容还没变"） | 属性与 buffer 同一 Transaction，**严格原子** |
| 收益 | — | 省一次跨进程往返、动画一致性、FrameTimeline 可靠锚点（`transactionCommittedCallback`） |

> 相机预览不受此变化影响的表象：SurfaceView 的内容仍由 HAL 直接 queue——但预览层的几何属性（位置/大小/transform）提交同样走了 Transaction 通道。

---

# 第 2 章 核心对象

## 2.1 Surface 与 SurfaceControl（A 层）

| 对象 | 是什么 | 谁持有 |
|---|---|---|
| **Surface** | 生产者侧入口：实现 `ANativeWindow`，内部持 `IGraphicBufferProducer`（BufferQueue 的生产端） | 生产者（App View 树 / HAL / 编解码器） |
| **SurfaceControl** | SF 侧图层的"遥控器"：z 序、位置、尺寸、alpha、transform、buffer | 由 WMS/SF 创建（→ 1.4），经 `WindowManager` 交给 SurfaceView；App 可用 `SurfaceControl.Transaction` 调整 |
| **SurfaceTexture** | BufferQueue 的**消费者**实现：把 queue 进来的缓冲转成 GL 外部纹理（`GL_TEXTURE_EXTERNAL_OES`） | TextureView / 相机 App 的 GL 中转路径 |

> 一句话辨析：**Surface 是"往里写"，SurfaceControl 是"管它在屏幕哪/多高"，SurfaceTexture 是"从里读出来给 GL 用"**。

## 2.2 BufferQueue：生产者与消费者的解耦层（概览，源码级→《源码链路文档》5.1）

- 接口两侧：`IGraphicBufferProducer`（生产端，App/HAL 持有）与 `IGraphicBufferConsumer`（消费端，SF/SurfaceTexture/ImageReader 实现）；Binder 句柄双向分发，两侧可跨进程；
- 缓冲槽状态机（A 层：[BufferQueue 官方文档](https://source.android.com/docs/core/graphics/bufferqueue)）：

| 状态 | 含义 | 允许操作 |
|---|---|---|
| FREE | 空闲 | 生产者 `dequeueBuffer` |
| DEQUEUED | 生产者持有，写入中 | 生产者 `queueBuffer`（或 `cancelBuffer`） |
| QUEUED | 已填充待消费 | 消费者 `acquireBuffer` |
| ACQUIRED | 消费者持有（显示/读出） | 消费者 `releaseBuffer`（或 `detachBuffer`） |

- 环形槽复用（`BufferQueueCore.mSlots`），缓冲总数由创建方设定（相机预览流常见 3~4 个，HAL 侧按 `maxBuffers` 约束）；
- **队列满 = 生产者阻塞**（Blocking 模式）：预览时消费端（SF 或 SurfaceTexture）不释放，HAL `dequeueBuffer` 就卡住——预览"越走越慢"类问题的机制根源（→ 5.6 与《Trace分析文档》4.6）；
- 相机链路的三对生产者-消费者（ImageReader/预览 Surface/录制 Surface）对照表见《源码链路文档》5.1.3。

## 2.3 BLASTBufferQueue：App 侧的"消费者代理"（概览，源码级→《源码链路文档》5.2.2）

- Android 12 起 App 窗口默认走 **BLAST（Batched Latched Abridge Surface Transactions）**：应用渲染完成后不再走旧 `BufferQueue` 的跨进程 latch 流程，而是**自己作为唯一消费者**，把 buffer 直接塞进 SF 的 `Transaction`（one-way binder）原子提交；
- 单缓冲语义（`mMaxAcquiredBuffers=1`）+ `releaseBufferCallback` 闭环——SF 显示完/消费完回调归还，App 端才能 dequeue 下一块；
- `transactionCommittedCallback` 与 FrameTimeline 衔接（jank 归因的锚点）；
- 相机预览的 SurfaceView 层同样经 SF transaction 提交，但**内容生产者仍是 HAL**——BLAST 只改变 App 窗口自身 buffer 的提交方式。

## 2.4 Fence：两个视角的同一件事（面试易混，A 层语义）

图形通用语义（[BufferQueue 文档](https://source.android.com/docs/core/graphics/bufferqueue)）：

| 交接 | 附带的 fence | 信号含义 |
|---|---|---|
| 生产者 `queueBuffer` | acquire fence | 生产者**已写完**这块缓冲 |
| 消费者 `releaseBuffer` | release fence | 消费者**已读完**，可复用 |
| 生产者 `dequeueBuffer` | 等上一轮 release fence | 上一个消费者读完才能写 |

相机 HAL3 语境（《系统面试题》审校过的语义）：

| HAL 收/发 | 名称 | 含义 |
|---|---|---|
| 收到输出缓冲 | **acquire fence** | 上一个消费者（框架侧）**已完成读取**，HAL 可以写 |
| 归还输出缓冲 | **release fence** | HAL **已完成写入**，框架/显示侧才能读 |

> 视角差异正是考点：图形文档以"队列"为视角命名，camera3.h 以"HAL 拿到/交还"为视角命名——**同一块缓冲交接，名字相反**。

fence 的工程意义：**等待发生在"真正需要数据/真正可以复用"的那一刻**（SF 合成前才等 acquire fence；生产者复用前才等 release fence），等待期间流水线其他环节照常并行——这是异步图形管线能叠加多帧的关键。等待超时（fence 一直不来）通常是驱动/HAL 卡死，会以 `onError` 或系统 watchdog 形式暴露（B 层）。

## 2.5 单缓冲、双缓冲与三缓冲：预览流为何常用 3 个（B 层）

| 配置 | 优点 | 代价 | 典型场景 |
|---|---|---|---|
| 单缓冲 | 最省内存、时延最低 | 生产与消费必须严格互斥，无流水线 | BLAST 窗口缓冲（App 渲染快、节拍齐） |
| 双缓冲 | 生产/消费可并行一帧 | 生产慢于节拍时 dequeue 阻塞（掉帧） | 简单 UI 层 |
| **三缓冲** | 再解耦一帧：生产慢一拍也不阻塞（有"存粮"） | 多一块内存、**理论时延 +1 帧** | 相机预览/视频（生产节拍与 vsync 不对齐，必须有余量） |

相机预览选 3 个以上的原因：sensor 出帧相位与屏幕 vsync 相位不对齐（《源码链路文档》5.4.2），若只有 2 个缓冲，相位差会让 HAL 频繁等待，帧率抖动；三缓冲用一点内存与时延余量换稳定吞吐。缓冲数在配流时确定（流 `max_buffers`），**运行期不可改**。

## 2.6 gralloc 一句话

缓冲区分配器（[gralloc 官方文档](https://source.android.com/docs/core/graphics/gralloc)）：按 usage/format 分配物理连续或 IOMMU 映射内存，DMA-buf 句柄跨进程传递（相机 HAL 与 App 各自映射同一块物理内存），零拷贝共享是预览低开销的物理基础。

---

# 第 3 章 SurfaceFlinger 与合成

## 3.1 SF 的职责与 Layer（A 层）

- SF 是**全系统唯一的合成者**：每个窗口/预览/overlay 在 SF 里是一个 **Layer**（缓冲 + 几何/变换属性）；
- Layer 属性更新经 `Transaction`（原子批量提交：z 序/位置/透明度/buffer 一起生效）；
- SF 每个 Invalidate/Refresh 消息周期：收集 Layer 状态 → 询问 HWC 合成方案 → 提交到 Display（工作循环细节→《源码链路文档》5.2.3）；
- **WMS 与 SF 的分工**：WMS（system_server）决定"有哪些窗口、什么 z 序、窗口动画怎么走"，并通过 Transaction 调整 SurfaceControl；SF 只按 Layer 状态做合成——层级上 WMS 是窗口策略层，SF 是合成执行层（B 层）。

## 3.2 合成两策略（A 层：[HWC 文档](https://source.android.com/docs/core/graphics/hwc)）

| 策略 | 执行者 | 代价 | 何时发生 |
|---|---|---|---|
| **HWC/Device 合成（overlay）** | 显示控制器硬件 | 零 GPU 带宽、省电 | 层数少、格式/变换/alpha 在硬件能力内 |
| **Client 合成（GPU）** | SF 进程用 GPU 渲到 framebuffer | 消耗 GPU 带宽/功耗 | 层多、复杂变换、硬件不支持的格式 |

**HWC 能否直通一层（标记 `HWC_OVERLAY`）的判定因素**（B 层通行清单）：

| 因素 | 有利于 overlay | 会导致回退 Client |
|---|---|---|
| 像素格式 | 常见 RGB/相机输出格式 | 罕见格式（硬件不支持） |
| 变换 | 90° 倍数旋转/翻转（硬件可做） | 任意角度/透视变换 |
| alpha | 全层透明度（硬件 blend） | 逐像素复杂混合/特殊 blend 模式 |
| 尺寸 | 与屏幕同源可缩放 | 超出 overlay 平面数（层太多） |
| 裁剪/遮罩 | 简单矩形裁剪 | 圆角/异形遮罩（部分硬件不支持） |

- SF 按"client composition 次数最少"原则分配，合成类型在 trace 的 SF track 可见（→《Trace分析文档》1.7）；
- **相机预览直通层是最理想的 overlay 候选**：单层、全屏、无 alpha——好的设备上预览常年走 HWC 直通；
- **pre-rotation**：把旋转作为 transform 交给 HWC（而非先渲染成旋转后的缓冲），省一次 GPU 重采样——旋转处理的两套方案之一（→ 5.4，《源码链路文档》5.2.3）。

**transform 常用枚举**（`eTransform` / camera3 buffer transform 通用语义，A/B 层）：

| 值 | 含义 |
|---|---|
| ROTATE_0 / ROTATE_90 / ROTATE_180 / ROTATE_270 | 90° 倍数旋转 |
| FLIP_H / FLIP_V | 水平/垂直镜像（前摄预览镜像的载体） |
| ROT_180 配合 FLIP | 组合出任意 90° 系变换 |

## 3.3 相机层在 SF 里的两种形态

| 形态 | 对应消费端 | 在 SF 中 |
|---|---|---|
| 独立 Layer | SurfaceView | 自己的 SurfaceControl/Layer，与 App 窗口平级（z 序可调），内容 = HAL 产的 buffer |
| 窗口 Layer 的一部分 | TextureView | 内容先经 GL 画进 App 窗口的 buffer，SF 看到的仍是普通窗口层 |

这一形态差异决定了第 4/5 章的全部行为差异（动画、时延、黑块、trace 形态）。

---

# 第 4 章 消费端家族

## 4.1 总对比表

| 维度 | **SurfaceView** | **TextureView** | SurfaceTexture（裸用） | ImageReader | 录制 Surface | PreviewView（CameraX） |
|---|---|---|---|---|---|---|
| 定位 | 独立显示层 | View 层级内的显示 | GL 纹理源 | CPU 读帧 | 编码输入 | 封装二者 |
| 数据通路 | HAL→BQ→**SF 直通** | HAL→ST→**GL→窗口→SF**（两跳） | HAL→ST→GL（自管） | HAL→BQ→App 内存 | HAL→编码器 | 内部二选一 |
| GPU 拷贝 | 0 | 1（GL 绘制） | 0~N | 0（CPU 侧） | 0 | 视模式 |
| 时延 | **最低** | +约 1 帧 | 取决于自管 | 不上屏 | — | PERFORMANCE≈SV |
| 动画/变换 | 受限（transaction 同步） | **自由**（普通 View） | 无 UI | 无 | — | 随模式 |
| 硬件加速窗口要求 | 不要求 | **必须** | — | — | — | — |
| 典型坑 | 黑块/z 序/位置动画 | 首帧黑/多一跳掉帧 | 需自建 EGL | maxImages 泄漏 | — | 模式切换闪烁 |
| 相机场景 | 预览默认 | 需叠加动画/贴纸 | GL 特效管线 | 拍照/分析流 | 录像 | 统一封装 |

## 4.2 SurfaceView：独立层与"挖洞"

- View 部分只是**透明洞**（挖洞，hole punching），真实内容在独立 Layer——所以它可以"绕过" View 绘制管线（A 层：[SurfaceView 参考](https://developer.android.com/reference/android/view/SurfaceView)）；
- `setZOrderedOnTop(true)` 可放到窗口之上（默认之下，靠挖洞露出）；
- **黑块的三个来源**（B 层）：① Surface 尚未创建/首次 buffer 未到（洞已挖、内容未上）；② z 序切换瞬间；③ 位置/尺寸动画期间 transaction 与 buffer 提交不同步；
- 位置/尺寸动画：Android 7+ 支持经 transaction 与 SF 同步移动，但仍不如 View 层级内动画自然——需要内容随 View 动画时选 TextureView。

**生命周期回调与相机开流时机（C 层，Camera2Demo 实战模式）**：

| 回调 | 时机 | 相机侧动作 |
|---|---|---|
| `surfaceCreated` | Layer 已建立、Surface 可用 | 可开始 openCamera（此时才拿得到有效 Surface） |
| `surfaceChanged(format,w,h)` | 尺寸/格式变化（含旋转重建） | 按新尺寸选流、**重建会话**（配流尺寸取决于此） |
| `surfaceDestroyed` | Layer 即将销毁（回调后 Surface 无效） | **必须立即关会话/停流**，否则 HAL 写入无效缓冲 → 卡死/异常 |

```java
// Camera2Demo 的关键纪律（完整实现见 demo/Camera2Demo/MainActivity.java）
holder.addCallback(new SurfaceHolder.Callback() {
    @Override public void surfaceCreated(SurfaceHolder h) { openCameraIfNeeded(); }
    @Override public void surfaceChanged(SurfaceHolder h, int f, int w, int ht) { reopenSession(); }
    @Override public void surfaceDestroyed(SurfaceHolder h) { closeSessionImmediately(); }
});
```

> 高频崩溃反模式：在 `surfaceDestroyed` 里"异步慢慢关"——回调返回后 Surface 已失效，HAL 下一次 `queueBuffer` 直接失败。**关流动作必须在此回调内同步完成**（C 层）。

## 4.3 TextureView：View 级的 GL 纹理（A 层：[TextureView 参考](https://developer.android.com/reference/android/view/TextureView)）

- 内部持一个 **SurfaceTexture**（消费者）+ `updateTexImage()` 把新帧绑成 GL 外部纹理 → App 用普通 GL 渲染进窗口 buffer → 再走 BLAST→SF（**两跳**，→《源码链路文档》5.3）；
- 收益：普通 View 的动画/裁剪/多视图混合全部可用；代价：多一次 GPU 绘制 + 参与 App 渲染管线（Choreographer/主线程布局影响）；
- `getTransformMatrix()`：ST 对缓冲做的归一化变换矩阵，GL 采样时必须乘上（相机方向补偿的关键输入，→ 5.4）；
- 硬件加速窗口是硬前提（软件渲染窗口直接不显示）；
- 监听入口是 `TextureView.SurfaceTextureListener`（`onSurfaceTextureAvailable/Destroyed/Updated/onSurfaceTextureSizeChanged`）——相机 App 在 `onSurfaceTextureAvailable` 里拿 `getSurfaceTexture()` 包装成 Surface 开流，销毁回调同样要立即关流（同 4.2 纪律）。

## 4.4 其余成员一句话

- **SurfaceTexture 裸用**：不接 TextureView，自建 EGL 环境做特效/推理预处理（完整实现→《算法集成文档》第 2 章）；`getTimestamp()` 返回纳秒单调时间，相机源与 `SENSOR_TIMESTAMP` 同一时基（= 曝光开始时刻，→《Android_Camera_ISP_3A文档》），做帧对齐/轨迹同步直接可比；
- **ImageReader**：CPU 可读（YUV_420_888/JPEG/PRIVATE），拍照与图像分析流（接口语义→《接口文档》1.8；背压机制→《Trace分析文档》4.6）；`PRIVATE` 格式为"仅 GPU/合成器可读"的直通缓冲（可交 SurfaceView 二次显示，典型于 HDR 视频 pipeline）；
- **录制 Surface**：MediaCodec 的输入 Surface，HAL 直通编码器（零拷贝录像）；
- **PreviewView**：CameraX 封装，模式见 5.5。

## 4.5 多流并发：一套相机、多条 BufferQueue（B 层）

典型三流相机（预览 + 拍照 + 录像）是**三对独立的生产者-消费者**，但共享 HAL 的总缓冲池：

```mermaid
flowchart LR
    HAL["相机 HAL<br/>(ISP 管线)"]
    BQ1["BQ① 预览<br/>3~4 buffers"]
    BQ2["BQ② JPEG<br/>2~3 buffers"]
    BQ3["BQ③ 录制<br/>3~4 buffers"]
    C1["SF/HWC<br/>(SurfaceView)"]
    C2["ImageReader<br/>(App 内存)"]
    C3["MediaCodec<br/>(编码器)"]
    MEM["gralloc 总缓冲池<br/>(全流共享，内存峰值在此)"]
    HAL --> BQ1 --> C1
    HAL --> BQ2 --> C2
    HAL --> BQ3 --> C3
    BQ1 & BQ2 & BQ3 -.-> MEM
```

- **任何一条流的消费者变慢，只阻塞该流的 dequeue**；但池被挤占时，其余流的 `dequeueBuffer` 也会等待分配（→《性能分析文档》第 6 章内存峰值算例）；
- 拍照瞬间 ImageReader `acquireLatestImage` 持帧 + JPEG 编码耗时，是池压力的典型来源——及时 `close()` 是纪律（《Trace分析文档》4.6）。

---

# 第 5 章 相机预览显示（核心章）

## 5.1 路径 A：直通（HAL → SurfaceView → SF/HWC）

```mermaid
sequenceDiagram
    autonumber
    participant Sensor as Sensor/ISP
    participant HAL as 相机 HAL
    participant BQ as SurfaceView 的<br/>BufferQueue
    participant BBQ as BLASTBufferQueue<br/>（App 侧消费者代理）
    participant SF as SurfaceFlinger/HWC
    participant Disp as Display

    Note over Sensor,Disp: App 只在配流时把 SurfaceView 的 Surface 交给框架，此后主线程零参与
    HAL->>BQ: dequeueBuffer（等 release fence）
    Sensor->>HAL: 出帧 → ISP 处理 → 写入缓冲
    HAL->>BQ: queueBuffer（附 acquire fence = HAL 写完）
    BQ-->>BBQ: onFrameAvailable()
    BBQ->>BQ: acquireNextBufferLocked()
    BBQ->>SF: Transaction.setBuffer（one-way binder，mApplyToken）
    SF->>SF: 下个 vsync latch → 收集 Layer → HWC 判定 overlay/CLIENT
    SF->>Disp: vsync 到点 → HWC 直通送显（含 pre-rotation transform）
    SF-->>BBQ: transactionCommittedCallback(latchTime, presentFence)
    BBQ->>BQ: releaseBufferCallback → 缓冲回 FREE
    BQ-->>HAL: 槽位回到 FREE，可 dequeue 下一帧
```

特征：**全程无 CPU/GPU 拷贝、无 App 渲染参与**——注意 App 进程里的 BLASTBufferQueue 只是"消费者代理"，它用 one-way 事务转发缓冲、不触碰像素（源码级逐成员分析见《源码链路文档》5.2.2/5.2.4）；时延下限 = sensor/ISP 流水线深度 + 1~2 个 vsync（相位账见《源码链路文档》5.4.3）。

## 5.2 路径 B：GL 中转（HAL → SurfaceTexture → GL → 窗口 → SF）

```mermaid
sequenceDiagram
    autonumber
    participant HAL as 相机 HAL
    participant ST as SurfaceTexture<br/>(BufferQueue 消费者)
    participant App as App GL<br/>(EGL/RenderThread 或自管线程)
    participant Win as 窗口 Surface<br/>(BLAST)
    participant SF as SurfaceFlinger
    participant Disp as Display

    HAL->>ST: queueBuffer（相机帧）
    ST-->>App: onFrameAvailable 回调
    App->>ST: updateTexImage() 绑定 OES 外部纹理
    App->>App: 用 getTransformMatrix() 采样<br/>（方向/缩放补偿，可叠加特效 pass）
    App->>Win: 渲染进窗口 buffer → Transaction 提交
    Win->>SF: BLAST one-way 提交（单缓冲 + release 回调）
    SF->>Disp: vsync 到点合成送显
    Win-->>App: releaseBufferCallback → 下一帧可绘制
```

特征：**两跳**（相机 BQ + 窗口 BQ）、多一次 GPU 绘制、参与 App 渲染节拍；换来的是任意 GL 特效与完全的 View 动画能力（特效管线实现→《算法集成文档》第 2 章）。

## 5.3 时延对比与路径选择决策

时延帧数账（B 层）：

| | 直通（A） | GL 中转（B） |
|---|---|---|
| 相机到显示的跳数 | 1 次 queue→acquire | 2 次 queue→acquire |
| 额外 GPU 工作 | 0（HWC overlay） | 1 次纹理采样绘制 |
| 与 App 渲染节拍的关系 | 无关 | 排队等 Choreographer/vsync |
| 典型差值 | 基准 | **慢约 1 帧（60Hz ≈ 16.7ms）+ 抖动** |

选型决策表：

| 需求 | 选择 |
|---|---|
| 只要低时延预览 | SurfaceView（直通），CameraX 用 PERFORMANCE 模式 |
| 预览要随 View 动画/圆角/遮罩 | TextureView（接受 1 帧代价） |
| 要做 GL 滤镜/美颜/AI 预处理 | SurfaceTexture 裸用 + 自建 EGL 管线 |
| 要拿帧做分析（扫码/人脸） | 不上屏：ImageReader 独立流（YUV_420_888） |
| 同屏多需求 | 组合：预览 SurfaceView + 分析 ImageReader + 拍照 ImageReader（→ 4.5 池压力注意） |

结论：**追预览时延选 A；要特效/动画选 B；分析流独立成流，别挤预览**。

## 5.4 旋转的两套解法（预览方向正确性的根源）

| | 路径 A（直通） | 路径 B（GL 中转） |
|---|---|---|
| 谁处理方向 | HAL/HWC：缓冲带 **transform**（pre-rotation），SF 按 transform 合成 | **App/GL**：`getTransformMatrix()` + 视图变换做纹理级补偿 |
| 显示旋转变化 | SF 更新 transform，无需 App 重配流（设备支持时） | App 层重新设置 TextureView 变换 |
| App 侧责任 | 基本为零 | 必须正确乘矩阵，否则画面翻转/镜像 |

C 层实测经验（`demo/Camera2Demo`）：TextureView 路径下 **预览方向 = 仅补偿显示旋转**（`(360 - displayRotation) % 360`），不要叠加 `SENSOR_ORIENTATION`（TextureView 已自动纠正 sensor 方向）；JPEG 方向才用 sensorOrientation 公式。这是双公式混用导致"预览转 90°"的经典坑。

| 显示旋转变化时 | 直通路径 | TextureView 路径 |
|---|---|---|
| 竖屏 → 横屏 | SF/HWC 更新 layer transform（或框架重配流），画面由 transform 转正 | `surfaceChanged`/布局变化后 App 重新计算并设置纹理变换 |
| 旋转瞬间 | 可能出现一帧 transform 未更新的拉伸（B 层） | 同样有一帧补偿空窗（C 层） |

## 5.5 CameraX PreviewView 的两种模式（A 层：[CameraX Preview](https://developer.android.com/media/camera/camerax/preview)）

| 模式 | 实现 | 何时用 |
|---|---|---|
| **PERFORMANCE**（默认） | 优先 SurfaceView + 硬件叠层 | 常规预览（低时延省电，→《性能分析文档》第 4 章） |
| **COMPATIBLE** | TextureView | 需要预览内容参与 View 动画/遮挡兼容场景 |

切换经 `PreviewView.ImplementationMode` 显式指定；两模式切换瞬间有重新建流的闪烁（C 层）。

## 5.6 背压：消费慢如何拖死相机（机制链）

消费端慢（GL pass 重/主线程忙/SF 合成重）→ 缓冲不归还 → BufferQueue 队列满 → HAL `dequeueBuffer` 阻塞 → **相机流水线 stall（预览帧率下降/出图延迟增大）**：

- ImageReader 的对应机制是 `maxImages` 拿满不还（→《Trace分析文档》4.6 背压传导链图）；
- 拍照流（JPEG）与预览流的缓冲是**独立的**——但 HAL 总缓冲池有限，多流并发时互相挤占（→ 4.5 与《性能分析文档》第 6 章）；
- 帧率不匹配问题：sensor 30fps vs 显示 60/90/120Hz 的节拍差与 `CONTROL_AE_TARGET_FPS_RANGE`（→《性能分析文档》第 4 章 AE FPS range 语义）。

## 5.7 首帧上屏的阶段账（与 TTFF 衔接）

从 `openCamera` 到"第一帧预览出现在屏幕上"，直通路径要过五道栅栏（B 层归纳，TTFF 的 t0~t6 定义→《性能分析文档》第 3 章）：

| 阶段 | 发生什么 | 显示链路视角 |
|---|---|---|
| ① 配流 | `configureStreams`（HAL 分配各流缓冲，gralloc 此刻 alloc） | 缓冲池建立，SF 侧 Layer 已就位 |
| ② 填管道 | HAL 按 pipeline depth 连续产出前 N 帧填满流水线 | 队列内出现前几帧（此阶段屏幕无更新） |
| ③ 首帧 queue | 第一帧完整 buffer queue 进预览 BQ | SF 收到 Layer buffer 更新 |
| ④ 合成提交 | SF 在下个 vsync 收集 → HWC 合成 | 首次合成该 Layer |
| ⑤ 上屏 | vsync 送显 | **用户看到第一帧** |

优化锚点：①② 占大头（HAL 配流 + 管道填充，机型差异大）；显示侧能做的有限——**别在 ④⑤ 引入额外等待**（预览层动画/alpha/异形遮罩都可能把 overlay 打回 Client 合成，加一个合成周期，C 层经验）。

## 5.8 帧率匹配与高刷屏

| 项 | 语义 | 要点 |
|---|---|---|
| sensor 侧 | `CONTROL_AE_TARGET_FPS_RANGE`（AE 收敛范围内达到的帧率区间） | 30/60 固定区间、`[30,30]` vs `[0,30]` 语义差异→《性能分析文档》第 4 章 |
| 流侧 | `SENSOR_FRAME_DURATION` / 流 `minFrameDuration`（StreamConfigurationMap 查询） | 该流配置下每帧最短曝光-读出时间，决定流的理论帧率上限 |
| 显示侧 | `Surface.setFrameRate(frameRate, compatibility)`（API 30+） | 告知 SF 该层期望帧率，参与刷新率决策（高刷屏 60/90/120 自适应） |
| 节拍差 | sensor 30fps vs 屏幕 90Hz | SF 以"最新可用 buffer"合成，帧会被重复显示 2~3 个 vsync——**正常现象**，不是掉帧（B 层） |

排查口诀：先看流侧 `minFrameDuration`（流上限）→ 再看 AE range（sensor 实际）→ 再看显示侧刷新率与 setFrameRate 是否匹配；三段任何一段不齐都表现为"预览不够顺滑"。

## 5.9 预览显示坑位清单

| # | 坑 | 根因 | 对策 |
|---|---|---|---|
| 1 | 预览转了 90° | TextureView 路径双公式混用（叠加了 SENSOR_ORIENTATION） | 只补偿显示旋转（→ 5.4） |
| 2 | SurfaceView 黑块 | Surface 未就绪/z 序/动画不同步 | `surfaceCreated` 后再开流；动画敏感场景换 TextureView |
| 3 | 预览掉帧且越拍越慢 | GL pass 重/消费线程忙 → 背压 | 简化 pass、独立渲染线程、看 trace 确认 stall 位置 |
| 4 | 切后台回来黑屏/卡死 | Surface 销毁后相机未停 | `surfaceDestroyed` 立即 `session.close()`（Camera2Demo 模式） |
| 5 | TextureView 首帧黑 | 窗口渲染先于第一帧到达 | 保持 SurfaceView 或加占位帧（C 层） |
| 6 | 多流内存峰值暴涨 | 每 Surface 一套缓冲 × 总池共享 | 按《性能分析文档》第 6 章预算算例控流 |
| 7 | 高刷屏预览只有 30fps | sensor/AE 上限或 FPS range | `CONTROL_AE_TARGET_FPS_RANGE` + `setFrameRate` 对齐（→ 5.8） |
| 8 | 旋转瞬间画面拉伸一帧 | transform/补偿的更新晚于布局变化 | 直通查 SF transform 是否跟上；GL 路径在 surfaceChanged 同步更新补偿（→ 5.4） |
| 9 | 拍照时预览顿一下 | 拍照流挤占缓冲池 + precapture 收敛 | 控拍照流缓冲数、`acquireLatestImage` 后立即 close（→ 4.5） |

---

# 第 6 章 定位与优化

## 6.1 dumpsys 快查与输出判读

```bash
adb shell dumpsys SurfaceFlinger --list            # 所有 layer 名（找预览层）
adb shell dumpsys SurfaceFlinger                   # Layer 详情/合成策略/z 序/transform
adb shell dumpsys SurfaceFlinger --timestats -dump # 各层帧统计（近窗口期）
adb shell dumpsys Surface                          # 各进程 Surface/BufferQueue 状态
```

输出判读要点（B 层）：

| 字段/区域 | 看什么 |
|---|---|
| Layer 列表中预览层（常含 `SurfaceView`/包名） | 是否存在、z 序是否正确（黑块先查这里） |
| `Composition type` | `Device`（HWC overlay）vs `Client`（GPU）——直通预览应尽量 Device |
| transform / bufferTransform | 旋转是否已作为 transform（pre-rotation 生效） |
| buffer 槽数与 queued/acquired 计数 | 长期满槽 = 消费慢（背压佐证） |
| `--timestats` 各层 present 间隔 | 判断该层实际显示节拍 |

## 6.2 trace 观察点（指路《Trace分析文档》）

- **1.7 消费端地图**：四类消费端各自出现在哪些 track、正常/异常形态对照表；
- **SF 进程 track**：composite 合成切片、HWC 类型、FrameTimeline jank 分类（App vs SF vs HWC 责任划分）；
- **App 侧**：直通路径 App track 应"安静"（若预览期 App 渲染很忙，说明走了 TextureView/GL 中转）；
- **4.6**：ImageReader 背压的传导链判读三要点。

## 6.3 症状 → 定位 → 修复速查表（B 层归纳）

| 症状 | 先采集 | 定位特征 | 修复方向 |
|---|---|---|---|
| 预览黑屏（有预览流） | dumpsys --list | 预览 Layer 不存在 | surfaceCreated 前勿开流；检查 Surface 有效性 |
| 预览黑屏（Layer 在） | dumpsys 详情 | Layer 无 buffer/queued=0 | HAL 未出帧：查相机侧（权限/另一 client 占用） |
| 预览方向不对 | dumpsys transform + 实拍 | transform 与屏幕方向不符 | 按路径选解法（→ 5.4），勿双公式 |
| 预览卡顿 | trace SF+App | App 渲染忙 → TextureView 路径重；SF composite 重 → 合成回退 | 简化 pass / 减层让 overlay 直通 |
| 越拍越慢 | trace HAL+App | HAL dequeue 长阻塞 → 背压 | 消费纪律（close 时机）/减流 |
| 首帧慢 | trace + t0~t6 | 配流/管道填充占大头 | 前置建流/预热（→《性能分析文档》第 3 章） |
| 高刷屏不跟手顺滑 | 流 minFrameDuration + 刷新率 | 三段节拍不齐 | FPS range / setFrameRate（→ 5.8） |

## 6.4 优化清单

| 目标 | 手段 |
|---|---|
| 最低时延/最省电 | SurfaceView 直通 + 确认 HWC overlay（dumpsys 看 composition type） |
| 必须动画 | TextureView（接受 1 帧代价）或 SF transaction 动画 |
| GL 特效 | 独立渲染线程 + SurfaceTexture（→《算法集成文档》第 2 章），pass 控制在帧预算内 |
| 高刷屏匹配 | FPS range + `Surface.setFrameRate` |
| 首帧加速 | 提前建流/预热 + 避免 overlay 回退（→ 5.7） |
| 旋转正确性 | 直通交给 HAL transform；GL 路径乘好 transform matrix；勿双公式 |
| 排查背压 | trace 确认 stall 位置（HAL dequeue 阻塞 vs 消费端 busy） |

---

# 第 7 章 面试速记

1. 图形栈四件套：**Surface（写）+ BufferQueue（队列）+ SurfaceFlinger（合成）+ HWC（硬件 overlay）**；fence 保证异步交接不撕裂，vsync 是节拍；
2. BufferQueue 四状态：FREE/DEQUEUED/QUEUED/ACQUIRED，环形槽复用；**队列满则生产者阻塞**——预览背压的机制根源；
3. BLAST（Android 12+）：App 自己当消费者、单缓冲 + Transaction one-way 原子提交，替代旧 latch 流程；属性与 buffer 从此原子一致；
4. fence 双视角：图形文档"acquire=生产者写完 / release=消费者读完"；camera3.h 里 HAL 收 acquire（框架读完）发 release（HAL 写完）——**名字相反，面试高频坑**；
5. SF 合成两策略：HWC overlay（省电直通）与 Client GPU 合成；判定看格式/变换/alpha/层数；相机直通预览是最理想的 overlay 层；
6. SurfaceView = 独立 Layer + 挖洞，**App 主线程零参与**，时延最低；黑块/动画受限是其代价；`surfaceDestroyed` 内必须同步关流；
7. TextureView = SurfaceTexture + View：多一跳 GPU（慢约 1 帧），换来 View 动画能力；必须硬件加速窗口；
8. 相机预览旋转两套解法：直通靠 HAL/HWC transform（pre-rotation），GL 路径靠 `getTransformMatrix()` + 视图变换——双公式混用是"预览转 90°"的经典根因；
9. 相机多流 = 多条独立 BufferQueue + 共享 gralloc 总池：一条流消费慢拖自己，池耗尽拖全部；预览常配 3 缓冲（相位差余量，运行期不可改）；
10. 消费慢 → 缓冲不还 → HAL dequeue 阻塞 → 流水线 stall：一切"越拍越慢"都先查背压（trace + dumpsys 定位）；高刷屏三段节拍（流上限/AE range/刷新率）逐段对齐。

---

## 附录 A：官方源索引（A 层出处）

| 内容 | 链接 |
|---|---|
| AOSP 图形架构总览 | <https://source.android.com/docs/core/graphics/architecture> |
| BufferQueue 与缓冲区流 | <https://source.android.com/docs/core/graphics/bufferqueue> |
| gralloc | <https://source.android.com/docs/core/graphics/gralloc> |
| Hardware Composer | <https://source.android.com/docs/core/graphics/hwc> |
| SurfaceView API 参考 | <https://developer.android.com/reference/android/view/SurfaceView> |
| TextureView API 参考 | <https://developer.android.com/reference/android/view/TextureView> |
| SurfaceTexture API 参考 | <https://developer.android.com/reference/android/graphics/SurfaceTexture> |
| Surface.setFrameRate（API 30+） | <https://developer.android.com/reference/android/view/Surface#setFrameRate(float,%20int)> |
| CameraX Preview 指南 | <https://developer.android.com/media/camera/camerax/preview> |
| PreviewView API 参考 | <https://developer.android.com/reference/androidx/camera/view/PreviewView> |
| BLASTBufferQueue.h（AOSP main） | <https://android.googlesource.com/platform/frameworks/native/+/refs/heads/main/libs/gui/include/gui/BLASTBufferQueue.h> |
| SurfaceFlinger.cpp（AOSP main） | <https://android.googlesource.com/platform/frameworks/native/+/refs/heads/main/services/surfaceflinger/SurfaceFlinger.cpp> |

> 源码级逐段核对（BLASTBufferQueue 成员、SF 工作循环、三相位推导）见《Android_Camera_源码链路文档》第 5 章与其附录。

## 修改记录

- 2026-11-29：首次成文（7 章）。图形栈全景（三方角色/UI 帧与相机帧两条生命线/三要素）、核心对象（Surface/SurfaceControl/BufferQueue 状态机/BLAST/fence 双视角辨析）、SurfaceFlinger 与合成（HWC vs Client/pre-rotation/相机层两种形态）、消费端家族八维对比、相机预览两条路径（直通与 GL 中转）时序图与时延帧数账、旋转两套解法（含 Camera2Demo 实测经验）、背压机制链、7 条坑位清单、dumpsys/trace 定位与优化清单、面试速记 10 条；与《源码链路文档》第 5 章、《Trace分析文档》1.7/4.6、《接口文档》1.8、《性能分析文档》第 4/6 章、《算法集成文档》第 2 章逐处交叉引用，不重复源码级细节。
- 2026-11-29：细化补充（383 → 558 行）：新增 1.4 Surface 诞生链（addView→WMS→SurfaceControl）、1.5 旧 latch vs BLAST 对比表、2.5 单/双/三缓冲取舍（预览为何 3 缓冲）、3.2 HWC overlay 判定因素表与 eTransform 枚举、3.1 WMS 分工、4.2 SurfaceView 生命周期与开流时机（Java 模板 + surfaceDestroyed 同步关流纪律）、4.3 SurfaceTextureListener 补充、4.4 getTimestamp 与 SENSOR_TIMESTAMP 同基、4.5 多流并发三队列图（总池共享）、5.3 路径选型决策表、5.7 首帧上屏五阶段账（TTFF 衔接）、5.8 帧率匹配与高刷屏（minFrameDuration/AE range/setFrameRate）、5.9 坑位清单扩至 9 条（旋转拉伸一帧/拍照顿挫）、6.1 dumpsys 输出判读表、6.3 症状→定位→修复速查表；fence 工程意义、WMS/SF 分工补述。
