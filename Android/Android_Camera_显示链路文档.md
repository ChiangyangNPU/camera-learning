# Android Camera 显示链路文档（Surface / BufferQueue / SurfaceFlinger 与相机预览显示）

> 本文档回答一个串联图形栈与相机的问题：**相机帧从 HAL 出来之后，是怎么一步步走到屏幕上的？** 前半部分讲图形显示体系的四个核心对象（Surface / BufferQueue / SurfaceFlinger / HWC）与两大预览消费端（SurfaceView / TextureView），后半部分把它们落到相机预览上：两条显示路径的完整时序、时延对比、旋转处理、背压与坑位。
>
> 整理日期：2026-11-29。材料按仓库惯例分层：**A 层** = AOSP 官方图形文档 / 官方 API 参考；**B 层** = 通行工程知识；**C 层** = 实测经验（Camera2Demo 等，显式标注）。
>
> **与已有文档的分工（避免重复）**：BufferQueue/BLASTBufferQueue/SurfaceFlinger/vsync 三相位的**源码级逐段分析**在《Android_Camera_源码链路文档》第 5 章；trace 上怎么观察各消费端在《Android_Camera_Trace分析文档》1.7 与 4.6；本文是**显示体系全景图 + 相机预览关系**的专题整合，凡深入细节处均指路对应章节。

## 文档结构

| 章节 | 内容 | 适合 |
|---|---|---|
| 第 1 章 图形栈全景 | 三方角色、UI 帧与相机帧的两条生命线、三要素（buffer/fence/vsync） | 建立全局图 |
| 第 2 章 核心对象 | Surface/SurfaceControl、BufferQueue 状态机、BLASTBufferQueue、Fence 语义（图形与相机两个视角） | 弄懂机制 |
| 第 3 章 SurfaceFlinger 与合成 | Layer、HWC vs GPU 合成、pre-rotation、vsync 循环、相机层在 SF 里的两种形态 | 系统向 |
| 第 4 章 消费端家族 | SurfaceView/TextureView/SurfaceTexture/ImageReader/录制 Surface/PreviewView 八维对比与各自通路 | 选型 |
| 第 5 章 相机预览显示 | 直通与 GL 中转两条路径时序图、时延帧数账、旋转两套解法、PreviewView 模式、背压、坑位清单 | **核心章** |
| 第 6 章 定位与优化 | dumpsys 命令、trace 观察点、优化清单 | 排障 |
| 第 7 章 面试速记 | 10 条一句话结论 | 冲刺 |

## 与其它文档的关系

- **源码级细节**：BufferQueue 生命周期/gralloc/三对生产消费者（《源码链路文档》5.1）、BLASTBufferQueue 逐成员（5.2.2）、SF 工作循环（5.2.3）、VSync 三相位（5.4.3）——本文只给概览并指路；
- **trace 观测**：四类消费端的 track 特征（《Trace分析文档》1.7）、ImageReader 背压传导链（4.6）、掉帧判读（第 3~4 章）；
- **接口语义**：ImageReader/maxImages（《接口文档》1.8）、相机预览 API（《接口文档》第 1 章）；
- **性能与算法**：帧预算分账与 AE FPS range（《性能分析文档》第 4 章）、GL 中转的完整实现（《算法集成文档》第 2 章）；
- **实测经验**：TextureView 旋转补偿的踩坑与修正（`demo/Camera2Demo`，C 层）。

## 建议阅读路径

1. 第 1~2 章建立"生产者-消费者 + 合成"的图形语言（20 分钟）；
2. 选型直接看第 4 章对比表；
3. 做相机预览必读第 5 章（两条路径时序 + 旋转 + 背压）；
4. 排障用第 6 章 dumpsys/trace 命令清单。

---

# 第 1 章 图形栈全景

## 1.1 三方角色（A 层：[AOSP 图形架构](https://source.android.com/docs/core/graphics/architecture)）

| 角色 | 所在进程 | 职责 |
|---|---|---|
| 生产者（App/相机 HAL/解码器） | 各自进程 | 持有 Surface，dequeue→写入图形缓冲→queue |
| **SurfaceFlinger（SF）** | 独立 native 进程（init 启动，进程名 `surfaceflinger`） | 收集所有 Layer，按 vsync 节拍决定合成策略并送显 |
| **HWC（Hardware Composer）** | SF 进程内的 HAL 模块 | 用显示控制器 overlay 硬件合成（能合成的层直通，合不了的回退 GPU） |
| BufferQueue / BLAST | 跨进程（frameworks/native libgui） | 生产者与消费者之间的缓冲区环形队列 + 跨进程通信 |

```mermaid
flowchart LR
    subgraph APP["App / 相机进程"]
        P1["View 树绘制<br/>(RenderThread)"]
        P2["相机 HAL/解码器<br/>(直接产出帧)"]
        S1["窗口 Surface<br/>(BLASTBufferQueue)"]
        S2["预览 Surface<br/>(SurfaceView/SurfaceTexture)"]
    end
    subgraph SF["surfaceflinger 进程"]
        L["Layer 状态收集<br/>(transactions)"]
        HWC["HWC 合成策略<br/>overlay / GPU 回退"]
    end
    DISP["Display<br/>(屏幕)"]
    P1 --> S1 --> L
    P2 --> S2 --> L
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

---

# 第 2 章 核心对象

## 2.1 Surface 与 SurfaceControl（A 层）

| 对象 | 是什么 | 谁持有 |
|---|---|---|
| **Surface** | 生产者侧入口：实现 `ANativeWindow`，内部持 `IGraphicBufferProducer`（BufferQueue 的生产端） | 生产者（App View 树 / HAL / 编解码器） |
| **SurfaceControl** | SF 侧图层的"遥控器"：z 序、位置、尺寸、alpha、transform、buffer | 由 WMS/SF 创建，经 `WindowManager` 交给 SurfaceView；App 可用 `SurfaceControl.Transaction` 调整 |
| **SurfaceTexture** | BufferQueue 的**消费者**实现：把 queue 进来的缓冲转成 GL 外部纹理（`GL_TEXTURE_EXTERNAL_OES`） | TextureView / 相机 App 的 GL 中转路径 |

> 一句话辨析：**Surface 是"往里写"，SurfaceControl 是"管它在屏幕哪/多高"，SurfaceTexture 是"从里读出来给 GL 用"**。

## 2.2 BufferQueue：生产者与消费者的解耦层（概览，源码级→《源码链路文档》5.1）

缓冲槽状态机（A 层：[BufferQueue 官方文档](https://source.android.com/docs/core/graphics/bufferqueue)）：

| 状态 | 含义 | 允许操作 |
|---|---|---|
| FREE | 空闲 | 生产者 `dequeueBuffer` |
| DEQUEUED | 生产者持有，写入中 | 生产者 `queueBuffer`（或 `cancelBuffer`） |
| QUEUED | 已填充待消费 | 消费者 `acquireBuffer` |
| ACQUIRED | 消费者持有（显示/读出） | 消费者 `releaseBuffer`（或 `detachBuffer`） |

- 环形槽复用（`BufferQueueCore.mSlots`），缓冲总数由创建方设定（相机预览流常见 3~4 个，HAL 侧按 `maxBuffers` 约束）；
- **队列满 = 生产者阻塞**：预览时消费端（SF 或 SurfaceTexture）不释放，HAL `dequeueBuffer` 就卡住——预览"越走越慢"类问题的机制根源（→ 5.6 与《Trace分析文档》4.6）；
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

## 2.5 gralloc 一句话

缓冲区分配器（[gralloc 官方文档](https://source.android.com/docs/core/graphics/gralloc)）：按 usage/format 分配物理连续或 IOMMU 映射内存，DMA-buf 句柄跨进程传递（相机 HAL 与 App 各自映射同一块物理内存），零拷贝共享是预览低开销的物理基础。

---

# 第 3 章 SurfaceFlinger 与合成

## 3.1 SF 的职责与 Layer（A 层）

- SF 是**全系统唯一的合成者**：每个窗口/预览/overlay 在 SF 里是一个 **Layer**（缓冲 + 几何/变换属性）；
- Layer 属性更新经 `Transaction`（原子批量提交：z 序/位置/透明度/buffer 一起生效）；
- SF 每个 Invalidate/Refresh 消息周期：收集 Layer 状态 → 询问 HWC 合成方案 → 提交到 Display（工作循环细节→《源码链路文档》5.2.3）。

## 3.2 合成两策略（A 层：[HWC 文档](https://source.android.com/docs/core/graphics/hwc)）

| 策略 | 执行者 | 代价 | 何时发生 |
|---|---|---|---|
| **HWC/Device 合成（overlay）** | 显示控制器硬件 | 零 GPU 带宽、省电 | 层数少、格式/变换/alpha 在硬件能力内 |
| **Client 合成（GPU）** | SF 进程用 GPU 渲到 framebuffer | 消耗 GPU 带宽/功耗 | 层多、复杂变换、硬件不支持的格式 |

- SF 按"client composition 次数最少"原则给每层标记 `HWC_OVERLAY / CLIENT`（合成类型在 trace 的 SF track 可见，→《Trace分析文档》1.7）；
- **相机预览直通层是最理想的 overlay 候选**：单层、全屏、无 alpha——好的设备上预览常年走 HWC 直通；
- **pre-rotation**：把旋转作为 transform 交给 HWC（而非先渲染成旋转后的缓冲），省一次 GPU 重采样——旋转处理的两套方案之一（→ 5.4，《源码链路文档》5.2.3）。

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

## 4.3 TextureView：View 级的 GL 纹理（A 层：[TextureView 参考](https://developer.android.com/reference/android/view/TextureView)）

- 内部持一个 **SurfaceTexture**（消费者）+ `updateTexImage()` 把新帧绑成 GL 外部纹理 → App 用普通 GL 渲染进窗口 buffer → 再走 BLAST→SF（**两跳**，→《源码链路文档》5.3）；
- 收益：普通 View 的动画/裁剪/多视图混合全部可用；代价：多一次 GPU 绘制 + 参与 App 渲染管线（Choreographer/主线程布局影响）；
- `getTransformMatrix()`：ST 对缓冲做的归一化变换矩阵，GL 采样时必须乘上（相机方向补偿的关键输入，→ 5.4）；
- 硬件加速窗口是硬前提（软件渲染窗口直接不显示）。

## 4.4 其余成员一句话

- **SurfaceTexture 裸用**：不接 TextureView，自建 EGL 环境做特效/推理预处理（完整实现→《算法集成文档》第 2 章）；
- **ImageReader**：CPU 可读（YUV/JPEG），拍照与图像分析流（接口语义→《接口文档》1.8；背压机制→《Trace分析文档》4.6）；
- **录制 Surface**：MediaCodec 的输入 Surface，HAL 直通编码器（零拷贝录像）；
- **PreviewView**：CameraX 封装，模式见 5.5。

---

# 第 5 章 相机预览显示（核心章）

## 5.1 路径 A：直通（HAL → SurfaceView → SF/HWC）

```mermaid
sequenceDiagram
    autonumber
    participant Sensor as Sensor/ISP
    participant HAL as 相机 HAL
    participant BQ as SurfaceView 的<br/>BufferQueue
    participant SF as SurfaceFlinger/HWC
    participant Disp as Display

    Note over Sensor,Disp: App 只在配流时把 SurfaceView 的 Surface 交给框架，此后主线程零参与
    HAL->>BQ: dequeueBuffer（等 release fence）
    Sensor->>HAL: 出帧 → ISP 处理 → 写入缓冲
    HAL->>BQ: queueBuffer（附 acquire fence = HAL 写完）
    BQ->>SF: buffer 经 Transaction 提交为 Layer 内容
    SF->>SF: 收集 Layer → HWC 判定 overlay/CLIENT
    SF->>Disp: vsync 到点 → HWC 直通送显（含 pre-rotation transform）
    Disp->>SF: 显示完成 → release fence 回流
    SF->>BQ: 归还缓冲（releaseBufferCallback 闭环）
    BQ->>HAL: 槽位回到 FREE，可 dequeue 下一帧
```

特征：**全程无 CPU/GPU 拷贝、无 App 渲染参与**；时延下限 = sensor/ISP 流水线深度 + 1~2 个 vsync（《源码链路文档》5.2.4 有全链时序与 5.4.3 有相位账）。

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

## 5.3 时延对比（帧数账，B 层）

| | 直通（A） | GL 中转（B） |
|---|---|---|
| 相机到显示的跳数 | 1 次 queue→acquire | 2 次 queue→acquire |
| 额外 GPU 工作 | 0（HWC overlay） | 1 次纹理采样绘制 |
| 与 App 渲染节拍的关系 | 无关 | 排队等 Choreographer/vsync |
| 典型差值 | 基准 | **慢约 1 帧（60Hz ≈ 16.7ms）+ 抖动** |

结论：**追预览时延选 A；要特效/动画选 B**。CameraX PreviewView 的默认选择与此一致（→ 5.5）。

## 5.4 旋转的两套解法（预览方向正确性的根源）

| | 路径 A（直通） | 路径 B（GL 中转） |
|---|---|---|
| 谁处理方向 | HAL/HWC：缓冲带 **transform**（pre-rotation），SF 按 transform 合成 | **App/GL**：`getTransformMatrix()` + 视图变换做纹理级补偿 |
| 显示旋转变化 | SF 更新 transform，无需 App 重配流（设备支持时） | App 层重新设置 TextureView 变换 |
| App 侧责任 | 基本为零 | 必须正确乘矩阵，否则画面翻转/镜像 |

C 层实测经验（`demo/Camera2Demo`）：TextureView 路径下 **预览方向 = 仅补偿显示旋转**（`(360 - displayRotation) % 360`），不要叠加 `SENSOR_ORIENTATION`（TextureView 已自动纠正 sensor 方向）；JPEG 方向才用 sensorOrientation 公式。这是双公式混用导致"预览转 90°"的经典坑。

## 5.5 CameraX PreviewView 的两种模式（A 层：[CameraX Preview](https://developer.android.com/media/camera/camerax/preview)）

| 模式 | 实现 | 何时用 |
|---|---|---|
| **PERFORMANCE**（默认） | 优先 SurfaceView + 硬件叠层 | 常规预览（低时延省电，→《性能分析文档》第 4 章） |
| **COMPATIBLE** | TextureView | 需要预览内容参与 View 动画/遮挡兼容场景 |

切换经 `PreviewView.ImplementationMode` 显式指定；两模式切换瞬间有重新建流的闪烁（C 层）。

## 5.6 背压：消费慢如何拖死相机（机制链）

消费端慢（GL pass 重/主线程忙/SF 合成重）→ 缓冲不归还 → BufferQueue 队列满 → HAL `dequeueBuffer` 阻塞 → **相机流水线 stall（预览帧率下降/出图延迟增大）**：

- ImageReader 的对应机制是 `maxImages` 拿满不还（→《Trace分析文档》4.6 背压传导链图）；
- 拍照流（JPEG）与预览流的缓冲是**独立的**——但 HAL 总缓冲池有限，多流并发时互相挤占（内存账→《性能分析文档》第 6 章）；
- 帧率不匹配问题：sensor 30fps vs 显示 60/90/120Hz 的节拍差与 `CONTROL_AE_TARGET_FPS_RANGE`（→《性能分析文档》第 4 章 AE FPS range 语义）。

## 5.7 预览显示坑位清单

| # | 坑 | 根因 | 对策 |
|---|---|---|---|
| 1 | 预览转了 90° | TextureView 路径双公式混用（叠加了 SENSOR_ORIENTATION） | 只补偿显示旋转（→ 5.4） |
| 2 | SurfaceView 黑块 | Surface 未就绪/z 序/动画不同步 | `surfaceCreated` 后再开流；动画敏感场景换 TextureView |
| 3 | 预览掉帧且越拍越慢 | GL pass 重/消费线程忙 → 背压 | 简化 pass、独立渲染线程、看 trace 确认 stall 位置 |
| 4 | 切后台回来黑屏/卡死 | Surface 销毁后相机未停 | `surfaceDestroyed` 立即 `session.close()`（Camera2Demo 模式） |
| 5 | TextureView 首帧黑 | 窗口渲染先于第一帧到达 | 保持 SurfaceView 或加占位帧（C 层） |
| 6 | 多流内存峰值暴涨 | 每 Surface 一套缓冲 × 总池共享 | 按《性能分析文档》第 6 章预算算例控流 |
| 7 | 高刷屏预览只有 30fps | sensor/AE 上限或 FPS range | `CONTROL_AE_TARGET_FPS_RANGE` + `setFrameRate` 对齐 |

---

# 第 6 章 定位与优化

## 6.1 dumpsys 快查

```bash
adb shell dumpsys SurfaceFlinger          # Layer 列表/合成策略/z 序
adb shell dumpsys SurfaceFlinger --latency <layer>  # 层级帧时间（旧机制）
adb shell dumpsys SurfaceFlinger --list   # 所有 layer 名（找预览层）
```

看什么（B 层）：预览 Layer 是否存在、`Composition type`（Device/HWC vs Client/GPU）、transform 值（确认 pre-rotation 生效）、buffer slot 数。

## 6.2 trace 观察点（指路《Trace分析文档》）

- **1.7 消费端地图**：四类消费端各自出现在哪些 track、正常/异常形态对照表；
- **SF 进程 track**：composite 合成切片、HWC 类型、FrameTimeline jank 分类（App vs SF vs HWC 责任划分）；
- **App 侧**：直通路径 App track 应"安静"（若预览期 App 渲染很忙，说明走了 TextureView/GL 中转）；
- **4.6**：ImageReader 背压的传导链判读三要点。

## 6.3 优化清单

| 目标 | 手段 |
|---|---|
| 最低时延/最省电 | SurfaceView 直通 + 确认 HWC overlay（dumpsys 看 composition type） |
| 必须动画 | TextureView（接受 1 帧代价）或 SF transaction 动画 |
| GL 特效 | 独立渲染线程 + SurfaceTexture（→《算法集成文档》第 2 章），pass 控制在帧预算内 |
| 高刷屏匹配 | FPS range + `Surface.setFrameRate` |
| 旋转正确性 | 直通交给 HAL transform；GL 路径乘好 transform matrix；勿双公式 |
| 排查背压 | trace 确认 stall 位置（HAL dequeue 阻塞 vs 消费端 busy） |

---

# 第 7 章 面试速记

1. 图形栈四件套：**Surface（写）+ BufferQueue（队列）+ SurfaceFlinger（合成）+ HWC（硬件 overlay）**；fence 保证异步交接不撕裂，vsync 是节拍；
2. BufferQueue 四状态：FREE/DEQUEUED/QUEUED/ACQUIRED，环形槽复用；**队列满则生产者阻塞**——预览背压的机制根源；
3. BLAST（Android 12+）：App 自己当消费者、单缓冲 + Transaction one-way 提交，替代旧 latch 流程；
4. fence 双视角：图形文档"acquire=生产者写完 / release=消费者读完"；camera3.h 里 HAL 收 acquire（框架读完）发 release（HAL 写完）——**名字相反，面试高频坑**；
5. SF 合成两策略：HWC overlay（省电直通）与 Client GPU 合成；相机直通预览是最理想的 overlay 层；
6. SurfaceView = 独立 Layer + 挖洞，**App 主线程零参与**，时延最低；黑块/动画受限是其代价；
7. TextureView = SurfaceTexture + View：多一跳 GPU（慢约 1 帧），换来 View 动画能力；必须硬件加速窗口；
8. 相机预览旋转两套解法：直通靠 HAL/HWC transform（pre-rotation），GL 路径靠 `getTransformMatrix()` + 视图变换——双公式混用是"预览转 90°"的经典根因；
9. CameraX PreviewView：PERFORMANCE=SurfaceView 优先，COMPATIBLE=TextureView；默认性能优先；
10. 消费慢 → 缓冲不还 → HAL dequeue 阻塞 → 流水线 stall：一切"越拍越慢"都先查背压（trace + dumpsys 定位）。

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
| CameraX Preview 指南 | <https://developer.android.com/media/camera/camerax/preview> |
| PreviewView API 参考 | <https://developer.android.com/reference/androidx/camera/view/PreviewView> |
| BLASTBufferQueue.h（AOSP main） | <https://android.googlesource.com/platform/frameworks/native/+/refs/heads/main/libs/gui/include/gui/BLASTBufferQueue.h> |
| SurfaceFlinger.cpp（AOSP main） | <https://android.googlesource.com/platform/frameworks/native/+/refs/heads/main/services/surfaceflinger/SurfaceFlinger.cpp> |

> 源码级逐段核对（BLASTBufferQueue 成员、SF 工作循环、三相位推导）见《Android_Camera_源码链路文档》第 5 章与其附录。

## 修改记录

- 2026-11-29：首次成文（7 章）。图形栈全景（三方角色/UI 帧与相机帧两条生命线/三要素）、核心对象（Surface/SurfaceControl/BufferQueue 状态机/BLAST/fence 双视角辨析）、SurfaceFlinger 与合成（HWC vs Client/pre-rotation/相机层两种形态）、消费端家族八维对比、相机预览两条路径（直通与 GL 中转）时序图与时延帧数账、旋转两套解法（含 Camera2Demo 实测经验）、背压机制链、7 条坑位清单、dumpsys/trace 定位与优化清单、面试速记 10 条；与《源码链路文档》第 5 章、《Trace分析文档》1.7/4.6、《接口文档》1.8、《性能分析文档》第 4/6 章、《算法集成文档》第 2 章逐处交叉引用，不重复源码级细节。
