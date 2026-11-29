# Android Camera 显示链路面试题（图形栈 / SurfaceFlinger / 预览显示方向）

> 依据《Android_Camera_显示链路文档》整理：图形栈全景、BufferQueue 与缓冲管理、Fence 同步、SurfaceFlinger 合成与 VSync、SurfaceView/TextureView 选型、相机预览显示实战、trace/dumpsys 定位、综合场景设计。源码级深挖可回溯《Android_Camera_源码链路文档》第 5 章；trace 判读手法见《Android_Camera_Trace面试题》。
> 难度标注：★ 基础 / ★★ 中级 / ★★★ 高级（显示/系统方向加分项）。

## 目录

- [一、图形栈全景与基础](#一图形栈全景与基础)
- [二、BufferQueue 与缓冲管理](#二bufferqueue-与缓冲管理)
- [三、Fence 与同步](#三fence-与同步)
- [四、SurfaceFlinger 合成与 VSync](#四surfaceflinger-合成与-vsync)
- [五、SurfaceView / TextureView / 消费端选型](#五surfaceview--textureview--消费端选型)
- [六、相机预览显示实战](#六相机预览显示实战)
- [七、trace 与 dumpsys 定位](#七trace-与-dumpsys-定位)
- [八、综合与场景设计](#八综合与场景设计)

---

## 一、图形栈全景与基础

### Q1. 一帧画面从 App 到屏幕亮起，完整经历了什么？ ★

四个阶段（→《显示链路文档》1.1）：

1. **生产**：生产者（App RenderThread 或相机 HAL）写入一块 gralloc 图形缓冲；
2. **提交**：buffer 经 BufferQueue/BLAST 提交——App 窗口走 `Transaction` 原子提交给 SF；
3. **合成**：SurfaceFlinger 按 vsync 节拍收集所有 Layer，决定 HWC overlay 还是 GPU 合成；
4. **送显**：HWC/显示控制器在 vsync 到点时把合成结果送屏幕。

贯穿三要素：**buffer（数据）、fence（异步读写信号）、vsync（节拍）**。面试时按"生产→提交→合成→送显"四段说，每段点名一个核心对象，层次立刻清晰。

### Q2. Surface、SurfaceControl、SurfaceTexture 三个对象各是什么？谁持有谁？ ★★★

一句话辨析（→《显示链路文档》2.1）：

| 对象 | 本质 | 持有者 |
|---|---|---|
| **Surface** | "往里写"：实现 `ANativeWindow`，持 `IGraphicBufferProducer`（BufferQueue 生产端） | 生产者（App 绘制树 / 相机 HAL / 解码器） |
| **SurfaceControl** | "管位置"：SF 侧图层的遥控器（z 序/位置/尺寸/alpha/transform/buffer） | WMS 创建；App 经 WindowManager/SurfaceView 持有句柄 |
| **SurfaceTexture** | "读出来给 GL"：BufferQueue 的**消费者**实现，把新帧转成 `GL_TEXTURE_EXTERNAL_OES` 纹理 | TextureView 内部 / 自建 GL 管线的 App |

追问点：SurfaceControl 与 Surface 是**配对关系**（一个 Layer 两面）；SurfaceView 之所以有独立层，就是因为它拿到了**自己的 SurfaceControl**（→ Q29）。

### Q3. WMS 和 SurfaceFlinger 的分工是什么？窗口动画是谁做的？ ★★

- **WMS（system_server）= 窗口策略层**：决定有哪些窗口、z 序、焦点、大小位置策略；为每个窗口创建 SurfaceControl/Layer；窗口动画（打开/关闭/转场）由 WMS 通过修改 SurfaceControl 属性（alpha/scale/position 的 Transaction 序列）驱动；
- **SF（surfaceflinger 进程）= 合成执行层**：不关心"这是不是窗口"，只按 Layer 状态合成；
- 内容绘制则又是第三件事：App 自己画进窗口 buffer。

面试加分：三者对应"**策略（WMS）— 绘制（App）— 合成（SF）**"三层职责分离，任何显示问题先归层再排查（→《显示链路文档》3.1）。

### Q4. 一个 View 的内容怎么变成屏幕上的像素？ ★★

链路：View.invalidate → ViewRootImpl.scheduleTraversals（插同步屏障等 VSYNC）→ Choreographer 收 VSYNC app 相位 → performTraversals（measure/layout/draw，DisplayList 录制）→ RenderThread 执行 GL 渲染写入窗口 buffer → BLAST Transaction 提交 → SF 合成 → HWC 送显（→《显示链路文档》1.2/《源码链路文档》5.4.3）。

两个易考细节：

1. 同步屏障让"绘制消息"插队（→ 系统题 Handler 板块）；
2. 主线程只录制 DisplayList，真正的 GPU 调用在 RenderThread——主线程卡不代表 GPU 卡，trace 上要分开看。

### Q5. 旧 BufferQueue 提交流程和 BLAST 有什么区别？为什么要引入 BLAST？ ★★★

四维对比（→《显示链路文档》1.5）：

| | 旧 latch（Android 11-） | BLAST（12+ 默认） |
|---|---|---|
| 队列归属 | App 与 SF 共享跨进程队列 | App 自为消费者，单进程队列 |
| 提交 | queueBuffer 跨进程 + SF 下周期 latch | buffer 进 Transaction，one-way 原子提交 |
| 缓冲语义 | 多缓冲 | 单缓冲（`mMaxAcquiredBuffers=1`）+ releaseBufferCallback 闭环 |
| 原子性 | 属性与 buffer 分离提交 | 属性与 buffer 同一 Transaction |

引入动机：①省一次跨进程往返（时延）；②**窗口属性与 buffer 原子一致**——旧流程可能出现"位置已变、内容未变"的撕裂帧；③`transactionCommittedCallback` 给 FrameTimeline 提供可靠锚点（jank 归因）。加分点：说出 BLAST 全称 **B**atched **L**atched **A**bridge **S**urface **T**ransactions。

### Q6. UI 帧和相机预览帧在显示链路上有什么本质区别？ ★★

三个"不在"：相机直通帧的生产者不在 App（在 HAL）、不经 App 渲染管线（无 View 树/RenderThread 参与）、节拍不跟 VSYNC app 相位（跟 sensor 出帧率，与 vsync 有相位差，→《源码链路文档》5.4.2）。

推论两连：①预览时延下限低（无 App 绘制排队）；②SurfaceView 动画受限的根源（内容不在 View 层级里，动画只能靠 SurfaceControl transaction 同步）。这一题答好，能同时解释后面 Q31/Q40 的现象。

### Q7. 图形缓冲是怎么分配和跨进程共享的？为什么预览能做到零拷贝？ ★★

- **gralloc** 按 format+usage 分配缓冲，返回 **DMA-buf 句柄**（ION 时代的替代，A 层：[gralloc](https://source.android.com/docs/core/graphics/gralloc)）；
- 句柄经 binder 传递（fd 跨进程），接收方对同一物理内存做 IOMMU 映射——**两边映射的是同一块物理内存**，不是拷贝；
- 相机 HAL 写入、SF/合成器读取，全程零 CPU 拷贝；HWC overlay 时连 GPU 都不碰。

追问：usage 位（`GRALLOC_USAGE_HW_CAMERA_*` / `HW_RENDER` / `HW_COMPOSER`）决定分配器选哪种内存，相机流 usage 错了会分配出合成器读不了的缓冲（→《接口文档》HAL 部分）。

### Q8. VSync 是什么？没有它会怎样？ ★★

VSync 是显示控制器的刷新同步信号（60Hz ≈ 16.67ms 一拍）。作用：①给 App 一个稳定的绘制节拍（Choreographer 回调）；②给 SF 一个稳定的合成节拍；③配合三缓冲实现"显示 N / 合成 N+1 / 渲染 N+2"的流水线并行（→《源码链路文档》5.4.3）。

没有它的世界：生产者各自为政地写屏幕 → 撕裂（tearing，上半屏新帧下半屏旧帧）。加分：说出演示——AOSP 用 DispSync 软件锁相环把硬件 vsync 拆成 VSYNC（app 相位）与 SF_VSYNC（合成相位）两路信号，相机是唯一不对齐任何相位的生产者（→《源码链路文档》5.4.3）。

---

## 二、BufferQueue 与缓冲管理

### Q9. 画出 BufferQueue 的四种状态与完整迁移。 ★★★

状态机（→《显示链路文档》2.2）：

```text
        dequeueBuffer                 queueBuffer               acquireBuffer
FREE ───────────────▶ DEQUEUED ───────────────▶ QUEUED ───────────────▶ ACQUIRED
 ▲                        │                        │                        │
 │      cancelBuffer      │                        │                        │  releaseBuffer
 └────────────────────────┘                        └──（异常 detach）────────┘
```

- **FREE**：空闲，可被生产者 dequeue；
- **DEQUEUED**：生产者持有，写入中（可 cancel 回 FREE）；
- **QUEUED**：已填充待消费；
- **ACQUIRED**：消费者持有（显示/读出），release 后回 FREE。

面试要求口头走一圈：**dequeue→写→queue→消费→release→再 dequeue**，闭环即缓冲复用的本质；槽位复用（`mSlots`）意味着总数固定、无分配抖动。

### Q10. dequeue / queue / acquire / release 各由谁调用、各做什么？ ★

| 调用 | 谁 | 动作 |
|---|---|---|
| dequeueBuffer | 生产者 | 从 FREE 槽取一块（等上一轮 release fence）；拿到后可写入 |
| queueBuffer | 生产者 | 写完提交（附 acquire fence），进入待消费队列 |
| acquireBuffer | 消费者 | 取走 QUEUED 缓冲（等 acquire fence 保证写完） |
| releaseBuffer | 消费者 | 消费完归还（附 release fence），回 FREE |

配对记忆：**生产者管 dequeue/queue，消费者管 acquire/release**；四操作构成环形闭环（→《显示链路文档》2.2）。

### Q11. 为什么队列满时生产者会阻塞？阻塞具体发生在哪一步？ ★★★

- BufferQueue 默认 **Blocking 模式**：FREE 槽耗尽时，`dequeueBuffer` 挂起等待，直到消费者 release 出空槽；
- 阻塞点在**生产者取缓冲这一步**，不是写入那一步——所以表现是"HAL 出帧变慢/流水线 stall"，而不是"某帧数据损坏"；
- 相机链路的表现：消费端（SF/SurfaceTexture/ImageReader）慢 → 缓冲不归还 → HAL `dequeueBuffer` 阻塞 → **预览帧率下降、出图延迟增大、甚至请求超时**——这就是"越拍越慢"的机制根源（→《显示链路文档》5.6、《Trace分析文档》4.6）。

加分：说 NonBlocking 模式（dequeue 失败返回错误，供 HAL 快速失败）与 Triple-Buffer（2.5 题）是两种"缓解"而非消除。

### Q12. 单缓冲/双缓冲/三缓冲的取舍？相机预览为什么常用 3 个？ ★★★

（→《显示链路文档》2.5）

| 配置 | 优点 | 代价 |
|---|---|---|
| 单缓冲 | 最省内存、时延最低 | 生产消费严格互斥，无流水线 |
| 双缓冲 | 生产消费并行一帧 | 生产慢于节拍时 dequeue 阻塞 |
| 三缓冲 | 再解耦一帧，慢一拍也不阻塞 | 多一块内存、理论时延 +1 帧 |

预览选 3 个的核心理由：**sensor 出帧相位与屏幕 vsync 相位不对齐**。若只有 2 个缓冲，相位差会让 HAL 频繁等槽，帧率抖动；三缓冲用余量换稳定吞吐。追问：缓冲数配流时确定、**运行期不可改**——想改只能重建会话。

### Q13. max buffers 由谁决定？运行期能改吗？ ★

- 由配流时的流配置决定：框架按流用途给出建议值，HAL 可在 `configureStreams` 里调整（camera3 流的 `max_buffers`），最终 gralloc 按此分配；
- ImageReader 例外：`newInstance(w, h, format, maxImages)` 的 maxImages 是**App 可同时持有的 Image 数**（消费侧纪律，不是队列长度，→《接口文档》1.8）；
- 运行期不可改，改了要重建会话——所以配流前的流设计与缓冲数规划要一次做对（→《性能分析文档》第 6 章内存算例）。

### Q14. 预览+拍照+录像三流并发，缓冲怎么分配？一条流慢会拖累谁？ ★★★

三条**独立的** BufferQueue（各自生产者=HAL，消费者=SF/ImageReader/编码器），但共享 **gralloc 总缓冲池**（→《显示链路文档》4.5）：

- 一条流消费慢只阻塞**该流**的 dequeue（各自队列独立）；
- 但池是共享的：某流持大量缓冲（如 ImageReader 拿满不还）会挤占分配额度，其余流 dequeue 等待**分配**而非等待归还——表现相同（stall），根因不同；
- 排查意义：trace 上区分"等归还"（该流消费慢）与"等分配"（池耗尽），修复方向完全不同——前者治理消费端，后者控流/减缓冲数（→《性能分析文档》第 6 章）。

### Q15. BLASTBufferQueue 的单缓冲语义怎么工作？releaseBufferCallback 闭环是什么？ ★★★

（源码级→《源码链路文档》5.2.2）

- BLAST 下 App 自己是 BufferQueue 的消费者：渲染完一块缓冲 → 直接塞进 `SurfaceControl.Transaction` 原子提交给 SF，不再跨进程 latch；
- **单缓冲**：`mMaxAcquiredBuffers=1`——SF 同一时刻只"持有"一块正在显示的缓冲；
- **闭环**：SF 显示完成（或被新 buffer 顶替）后经 `releaseBufferCallback` 把旧 buffer 归还 App，App 才能渲染下一帧——借"显示完才复用"保证不撕裂；
- `transactionCommittedCallback` 是提交成功的锚点，FrameTimeline 用它对齐 jank 判定。

追问：单缓冲会不会更容易掉帧？会——App 必须等 release 才能画下一帧，相当于把背压前移到 App 侧；所以 BLAST 配合的是"App 渲染必须赶上节拍"这个前提，这也是它先出现在 App 窗口（渲染快）而非相机流（生产节拍不可控）的原因。

### Q16. Transaction 的原子性解决什么问题？App 能不能直接用 SurfaceControl.Transaction？ ★★

- 解决：多项变更（位置/大小/alpha/z 序/buffer）**要么同时生效、要么都不生效**——旧流程里逐项跨进程提交，动画中间帧可能"位置变了内容没变"；
- API 层面向 App 开放：`new SurfaceControl.Transaction().setPosition(...).setAlpha(...).apply()` 可直接操作自己拥有的 SurfaceControl（SurfaceView 场景合法）；
- 合并语义：多个 Transaction 可 merge 后一次 apply；window 动画就是 WMS 逐帧发 Transaction 序列实现的（→ Q3）。

---
## 三、Fence 与同步

### Q17. fence 是什么？解决什么问题？ ★

fence（sync file，内核 `sync_file` fd）是**可跨进程传递的"将来会完成的信号量"**：一个执行单元（GPU/HAL/编码器）宣布"我正在写这块缓冲，写完这个 fd 会变成有信号状态"，等待方在**真正需要数据时**才阻塞等它（→《显示链路文档》2.4）。

解决的问题：异步流水线里"生产者还没写完，消费者就想读"会撕裂帧；用同步（等写完再交接）又会串行化。fence 让**交接立刻发生、等待延后到必要时刻**——生产/消费/合成三个环节得以流水线并行。

### Q18. 图形语境和 camera3.h 语境里，acquire/release fence 语义有什么差异？（高频坑） ★★★

同一块缓冲交接，**命名视角相反**（→《显示链路文档》2.4）：

| 交接 | 图形文档（以队列视角） | camera3.h（以 HAL 拿/还视角） |
|---|---|---|
| 生产者 → 消费者 | **acquire fence**：生产者写完时置信号 | **release fence**：HAL 归还缓冲时附，"HAL 已写完" |
| 消费者 → 生产者（复用） | **release fence**：消费者读完 | **acquire fence**：HAL 收到缓冲时等，"框架（上一消费者）已读完" |

记忆锚点：图形语境 fence 名字描述**它的信号含义**；camera3.h 的 fence 名字描述**HAL 对它的操作**（acquire=拿过来要等它、release=还回去带上它）。系统题审校时专门核对过这一点——答反了等于暴露没用过 Camera2。

### Q19. fence 的等待发生在什么时刻？为什么这样设计？ ★★

四个等待点（→《显示链路文档》2.4）：

1. 生产者 `dequeueBuffer`：等上一轮 release fence（读完才能写）；
2. 消费者 `acquireBuffer` 后**使用前**（SF 合成该层时）：等 acquire fence（写完才能读）；
3. SF 提交 HWC：fence 随层下传，HWC 硬件等待；
4. 复用缓冲前：等本轮 release fence。

设计思想：**等待延后到"数据真正被需要"的那一刻**，等待期间其他环节照常跑——GPU 可以开始画下一帧、CPU 可以继续录 DisplayList，整条流水线才能并行叠加多帧。若在交接点就同步等待，流水线直接退化成串行。

### Q20. fence 永远不来（超时）会怎么样？怎么排查？ ★★★

后果分层：

- 消费侧等待超时 → SF 放弃该帧/强制合成旧帧，trace 出现 `fence timeout` 类告警，表现为卡一帧或黑一瞬；
- HAL 侧 fence 死等 → 流水线 stall，后续请求全部堆积，相机 App 侧表现为"预览冻住"、最终 `onError` 或 framework watchdog 报 `ERROR_CAMERA_DEVICE`；
- 驱动级死锁 → 系统 watchdog（如 SF 的 `SurfaceFlinger` watchdog / HWComposer fence 唤醒）可能杀进程/重启 HAL。

排查：trace 里找 `sync wait` / fence 相关 slice 与缺失的信号事件；dumpsys SurfaceFlinger 看是否卡在旧 buffer；`/sys/kernel/debug/sync/dump`（debugfs 可用时）列所有未触发 fence 及所属 timeline——能直接指出哪个驱动单元没完成（B 层）。

### Q21. 相机 HAL 收到输出缓冲时能立即写入吗？要等什么？ ★★

不能无条件写。HAL 收到的每个输出 buffer 带 **acquire fence**（camera3 语义）——含义是"上一个消费者（框架/显示侧）已经读完"。正确姿势：

1. 用 `sync_wait(fenceFd, timeout)`（或 poll EPOLLIN）等 fence 触发；
2. 触发后才能写；写完 `process_capture_result` 归还时附上自己的 release fence；
3. 超时未触发按错误处理（返回 ERROR_BUFFER），不能强行写。

反例：HAL 无视 acquire fence 直接写 → 上个消费者还没读完 → 撕裂帧/数据竞争，且这类问题只在特定负载下偶现，极难复现（B 层）。

---

## 四、SurfaceFlinger 合成与 VSync

### Q22. SurfaceFlinger 的工作循环每帧做什么？ ★★

SF 的消息循环两类消息（源码级→《源码链路文档》5.2.3）：

1. **INVALIDATE**（Layer 属性/内容有变化）：收集本轮 Transaction 提交的 Layer 状态 → 若有新 buffer/acquire fence 已触发 → 询问 HWC 分配合成方案（每层 overlay 还是 client）→ 标记需要 REFRESH；
2. **REFRESH**（真正合成送显）：执行 Client 合成（若需要）→ 调 HWC present → 送显 → 回收旧 buffer（releaseBufferCallback）。

时间锚点：两个消息都挂在 SF_VSYNC 相位上（app 相位的 VSYNC 驱动的是 App 的 Choreographer）——一次内容上屏通常"渲染挂 VSYNC(app)、合成挂 SF_VSYNC"两个节拍（→ Q27）。

### Q23. HWC overlay 与 Client GPU 合成，SF 怎么选？ ★★★

（→《显示链路文档》3.2）

- SF 把每个 Layer 的属性（format/transform/alpha/crop/层数）交给 HWC 询问（`validateDisplay`）：HWC 对每层回复 `HWC_OVERLAY`（硬件能直通）或 `CLIENT`（走 GPU）；
- SF 以"**client 合成次数最少**"为目标接受方案：HWC 全包最好（零 GPU）；有 HWC 吃不下的层才由 GPU 合成一张 framebuffer，其余层仍 overlay；
- 直通收益：overlay 不占 GPU 带宽不耗电，且预览/视频这类高帧率层直通才能保帧率。

面试加分：合成类型可在 trace SF track 与 dumpsys（`Composition type: Device/Client`）直接观察——这是预览性能排查的第一检查点（→ Q48）。

### Q24. 什么情况下本来能直通的预览层会退回 GPU 合成？（性能坑） ★★★

典型回退诱因（→《显示链路文档》3.2 判定因素表）：

1. **层叠太多**：overlay 平面数有限（常见 4~8 层），超出数量必有一层走 client；
2. **异形修饰**：圆角遮罩、逐像素 alpha、特殊 blend 模式（硬件不支持）；
3. **任意角度变换**：透视/3D 变换硬件做不了（90° 倍数旋转可以）；
4. **不常见格式**：分配时的 usage/format 组合 HWC 不认；
5. **被遮挡但未裁剪**：上层覆盖大面积却没做透明（仍参与合成）；
6. **截图/录屏等系统场景**临时强制 GPU 合成。

相机视角：预览页上方压一层带圆角的半透明 UI、或给预览层加任意角度动画，都可能把"零开销直通"打成"每帧 GPU 重采样"——表现为预览费电发热掉帧，trace 上 SF GPU 合成时间变长。修复：让 UI 层挖洞让位（SurfaceView 结构）、圆角改到 UI 侧、避免对预览层做非 90° 变换。

### Q25. pre-rotation 是什么？解决什么问题？ ★★★

问题：sensor 的原生方向与屏幕方向不同（如 sensor 横放、用户竖屏拿），若把"竖向内容"渲染成"横向 buffer"再靠显示时旋转，会产生一次大尺寸 GPU 重采样，费带宽。

pre-rotation：**把 90° 旋转作为 transform 属性挂在 Layer/缓冲上**，内容仍按 sensor 原生方向写入 buffer，由 HWC 在扫描输出时硬件旋转——**省掉内容级的旋转重采样**，且 buffer 尺寸更贴合 sensor 输出（带宽更小）。

配套要求：生产者、消费者、HWC 三方对 transform 的理解一致（buffer 维度 vs 显示维度的宽高互换）；这是预览直通路径"方向正确性"的核心机制（→《显示链路文档》5.4、《源码链路文档》5.2.3）。

### Q26. eTransform 有哪些值？前摄镜像在哪一层做？ ★★

（→《显示链路文档》3.2）

- 常用值：`ROTATE_0/90/180/270` + `FLIP_H/FLIP_V`（可组合成任意 90° 系变换）；
- **前摄镜像**：预览时用户期望"照镜子"，实拍（JPEG）期望与镜中相反——框架侧约定预览层加 `FLIP_H`（SurfaceView 直通靠 layer transform；TextureView 路径靠纹理变换）；JPEG 由 `JPEG_ORIENTATION` 与 sensor 方向共同决定（→ Camera2Demo 的双公式经验）；
- 考点：镜像与旋转都是 transform，不改变缓冲内容——"改显示不改数据"，与后处理（真改像素）区分开。

### Q27. "一次上屏挂在两个 vsync 上"是什么意思？三相位怎么理解？ ★★★

（→《源码链路文档》5.4.3，本题答出框架即可）

- 硬件 vsync 唯一，由 DispSync 软件锁相环拆出两个相位信号：**VSYNC（app 相位）**驱动 Choreographer（App 渲染节拍），**SF_VSYNC（合成相位）**驱动 SF 合成；
- 一帧内容的时间线：VSYNC(app) 启动渲染 → 渲染耗时接近一个周期 → buffer 提交 → 等下一个 **SF_VSYNC** 才被合成 → 再等显示送出。**渲染用第 N 个节拍、上屏在第 N+1~N+2 个节拍**——这就是"渲染 N/合成 N+1/显示 N+1~2"的流水线并行；
- 相机帧的特殊性：它不跟任何相位（跟 sensor），只能"到了就插队"——直通预览的上屏时刻因此有 ±1 vsync 的抖动，这是预览时延无法精确恒定的根源。

### Q28. 相机帧与 vsync 相位不对齐会怎样？ ★★

三个后果：

1. **上屏等待抖动**：HAL queue 完到下一个 SF_VSYNC 有 0~1 个周期的随机等待 → 预览时延在 ±16.7ms（60Hz）间抖动；
2. **重复显示**：sensor 30fps vs 屏幕 90Hz，同一 buffer 会被连续显示 3 个 vsync——**这是正常现象不是掉帧**（buffer 没更新，SF 自然重复合成，→《显示链路文档》5.8）；
3. **帧率匹配压力**：想高帧率预览必须让 sensor/AE 出帧率与屏幕刷新率有公倍节奏（FPS range + setFrameRate，→ Q45）。

加分：说清"掉帧"判定看的是**新 buffer 是否按流节拍到达**（trace 相机 track），而不是"每帧显示时长是否恒等于 16.7ms"。

---

## 五、SurfaceView / TextureView / 消费端选型

### Q29. SurfaceView 为什么"不占 View 绘制管线"？（挖洞机制） ★★

（→《显示链路文档》4.2）

- 结构：View 本体只是**透明洞**（hole punching）——ViewRootImpl 绘制宿主窗口时该区域留空；内容在**独立的 SurfaceControl/Layer** 上，由 WMS 挂载后单独创建（→《显示链路文档》1.4）；
- 数据通路：HAL/解码器直接写这个 Layer 的 BufferQueue → SF 直通合成，**App 主线程/RenderThread 零参与**；
- 推论：低时延、省电；但内容不在 View 树里 → 不能当普通 View 动画/裁剪，且洞的位置与 Layer 位置必须对齐（对不齐就露黑）。

### Q30. SurfaceView 的黑块有哪些来源？怎么防？ ★★★

三类来源与对策（→《显示链路文档》4.2）：

| 来源 | 机制 | 对策 |
|---|---|---|
| Surface 未就绪 | 洞已挖、第一帧 buffer 未到 | `surfaceCreated` 后才开流；首帧前显示占位背景 |
| z 序切换瞬间 | `setZOrderedOnTop` 切换/动画中层序变化 | 避免运行期切 z 序；确需覆盖改用 TextureView |
| 动画不同步 | 位置/尺寸动画的 transaction 与 buffer 提交错拍 | Android 7+ transaction 同步动画；仍不稳则换 TextureView |

加分：黑块本质是"**View 层的洞**与**独立层的内容**在时间/空间上不同步"——一切对策都是让两者对齐或干脆不分层。

### Q31. SurfaceView 位置动画为什么受限？Android 7+ 有什么改善？ ★★★

- 受限根源：SurfaceView 内容是独立 Layer，View 系的属性动画改的是 View（洞）位置——**洞和内容两个东西要一起动**，旧机制下两路提交不同步就会"画面错位/拖影/黑边"；
- Android 7（N）+：框架把 SurfaceView 的位置/尺寸动画改为经 **SurfaceControl.Transaction 与 SF 同步**（同一原子事务生效），基本可用；
- 仍不如 TextureView 的场景：需要内容参与 View 层级变换（缩放裁剪圆角、被其他 View 遮罩）、或要做逐帧复杂特效——这些本质要"内容在窗口 buffer 里"（→ Q34 决策表）。

### Q32. TextureView 的工作原理（两跳）和代价？ ★★★

（→《显示链路文档》4.3/5.2）

两跳链路：HAL → SurfaceTexture（相机帧进第一个 BQ）→ `updateTexImage()` 绑成 OES 外部纹理 → App GL 绘制进**窗口 buffer**（第二个 BQ）→ BLAST → SF。

代价（相对 SurfaceView）：

1. 多一次 GPU 纹理采样绘制（费带宽/功耗）；
2. 时延 **+约 1 帧**（多一次完整 queue→acquire + 等 App 渲染节拍）；
3. 参与 App 渲染管线：主线程/RenderThread 繁忙会拖预览（背压反传导）。

收益：普通 View 全部能力（动画/圆角/遮挡/多视图混合）+ GL 阶段可插特效。

### Q33. TextureView 为什么必须硬件加速窗口？ ★

TextureView 的内容是**靠 App 的 GL 渲染**画进窗口 buffer 的；软件渲染窗口（`View.isHardwareAccelerated()==false`，如关闭加速的 Activity/特定窗口类型）没有 RenderThread/EGL 环境，updateTexImage 的纹理无处可画——官方文档明确"can only be used in a hardware accelerated window"，直接不显示（A 层：[TextureView](https://developer.android.com/reference/android/view/TextureView)）。SurfaceView 无此要求（它根本不走 App 渲染）。

### Q34. SurfaceView vs TextureView 怎么选？给决策依据。 ★★★

决策链（→《显示链路文档》5.3）：

| 问题 | 是 → |
|---|---|
| 要 View 级动画/圆角/遮罩/混合？ | TextureView |
| 要在预览上做 GL 特效？ | SurfaceTexture 自管管线（TextureView 或独立 EGL 面） |
| 只要低时延省电预览？ | **SurfaceView**（默认答案） |
| 系统兼容（低端机/特殊窗口）？ | SurfaceView 兼容面更广 |

加一句工程结论：**默认选 SurfaceView，出现需求反证再换 TextureView**——换的时候时延/功耗预算要重估（+1 帧与 GPU 开销）。CameraX 的 PreviewView 默认 PERFORMANCE（SurfaceView 优先）正是这个结论（→ Q37）。

### Q35. surfaceDestroyed 里必须做什么？异步关会话会发生什么？（高频实战） ★★★

（→《显示链路文档》4.2，Camera2Demo 实战模式，C 层）

- 必须做的：**同步**完成相机侧收尾——`session.close()`（停流向 HAL 归还全部缓冲），确保回调返回时 HAL 不再持有该 Surface 的缓冲；ImageReader/其他消费端一并释放；
- 异步关的后果：回调返回后 Surface/Layer 即将销毁，HAL 的下一次 `queueBuffer` 写向失效缓冲 → `onError`/native 崩溃/卡死；且 SurfaceView 可能立刻复用重建，出现新会话写旧队列的诡异竞态；
- 正确姿势：`surfaceDestroyed` 里同步关 + 页面重启时在 `surfaceCreated` 重新完整建会话（Camera2Demo 的"切后台回来黑屏/卡死"坑即此修复）。

加分：说明 `surfaceChanged`（尺寸/旋转变化）要按新尺寸重选流并**重建会话**——配流尺寸取决于 Surface 尺寸。

### Q36. ImageReader 的 maxImages 语义是什么？典型泄漏模式？ ★★★

（接口语义→《接口文档》1.8；背压链→《Trace分析文档》4.6）

- `newInstance(w, h, format, maxImages)`：**App 可同时持有的 Image 数上限**——acquire 超过上限直接失败（不是阻塞）；
- 关键纪律：`image.close()` 才归还缓冲；不还 → 该流缓冲被 App 占死 → HAL dequeue 阻塞 → 相机流水线 stall（"越拍越慢"）；
- 典型泄漏模式：① `acquireLatestImage()` 拿了旧帧不 close 就取下一张；② 异常路径漏 close（无 try/finally）；③ 把 Image 引用存进队列延迟处理但忘了关；④ 处理线程退出时未清理；
- 修复模板：**copy bytes → finally close → 异步处理副本**（Camera2Demo 拍照保存逻辑即此结构）。

### Q37. CameraX PreviewView 的 PERFORMANCE/COMPATIBLE 两模式怎么工作？ ★★

（A 层：[CameraX Preview](https://developer.android.com/media/camera/camerax/preview)，→《显示链路文档》5.5）

- **PERFORMANCE**（默认）：内部优先 SurfaceView + 硬件叠层（低时延省电直通）；
- **COMPATIBLE**：TextureView（预览可参与 View 动画/兼容特殊遮挡场景）；
- 显式切换：`previewView.implementationMode = PERFORMANCE/COMPATIBLE`；切换瞬间重新建流有闪烁（C 层）；
- 面试价值：说出"CameraX 的默认选择就是 Q34 决策表的落地"——官方把性能路径做成默认，兼容做成显式 opt-in。

---
## 六、相机预览显示实战

### Q38. 画出相机直通预览的全链路时序（HAL 出帧到屏幕亮起）。 ★★★

（→《显示链路文档》5.1，含完整时序图；源码级→《源码链路文档》5.2.4）

口头时序（App 已配流，SurfaceView 的 Surface 已交给框架）：

1. HAL `dequeueBuffer`（等 release fence，槽位来自预览流的 3~4 缓冲）；
2. Sensor 出帧 → ISP 处理 → HAL 写入缓冲（fence 保护读写）；
3. HAL `queueBuffer`（附 acquire fence = 已写完）；
4. buffer 经 Transaction 提交为 SF 的 Layer 内容；
5. SF 收集 Layer → HWC 判定 overlay → vsync 到点直通送显（含 pre-rotation）；
6. 显示完成 release fence 回流 → 缓冲回 FREE → 循环。

答题要点：**强调 App 主线程在步骤 1~6 中零参与**；fence 在两处交接出现；时延下限 = 流水线深度 + 1~2 vsync。

### Q39. 画出 GL 中转预览（SurfaceTexture 路径）的全链路时序。 ★★★

（→《显示链路文档》5.2 时序图）

1. HAL → SurfaceTexture 的 BQ `queueBuffer`；
2. `onFrameAvailable` 回调（ST 线程）；
3. App（RenderThread 或自建 EGL 线程）`updateTexImage()` → 新帧绑成 `GL_TEXTURE_EXTERNAL_OES`；
4. 用 `getTransformMatrix()` 采样（方向/缩放补偿，可叠特效 pass）；
5. 渲染进窗口 buffer → BLAST Transaction 提交 SF；
6. SF 合成送显 → 窗口缓冲 release 回流 → 画下一帧。

对比 Q38 的答题要点：**两跳**（相机 BQ + 窗口 BQ）、节拍挂到 App 渲染、特效与动画的代价入口在第 4~5 步。

### Q40. 两条预览路径时延差多少？差在哪一段？ ★★★

（→《显示链路文档》5.3）

- 差值：GL 中转**慢约 1 帧**（60Hz ≈ 16.7ms）+ 抖动（受 App 渲染负载影响）；
- 差的构成：①多一次完整 queue→acquire 往返；②多一次 GPU 纹理绘制；③排队等 Choreographer/渲染节拍（负载重时还不止 1 帧）；
- 定位方法：trace 上对比两条路径"相机 queueBuffer → SF present"的距离；GL 路径中段会多出 App 侧 `updateTexImage`/onFrameAvailable 到提交的切片；
- 结论句：**直通是"相机帧直接上屏"，中转是"相机帧排队进 App 渲染流水线再上屏"**。

### Q41. 预览方向的正确性有哪两套解法？"预览转了 90°"的经典根因是什么？ ★★★

（→《显示链路文档》5.4，含 Camera2Demo 实测经验 C 层）

| 路径 | 方向由谁处理 | App 责任 |
|---|---|---|
| 直通（SurfaceView） | HAL/HWC：缓冲带 transform（pre-rotation） | 基本为零 |
| GL 中转（TextureView） | App/GL：`getTransformMatrix()` + 视图变换补偿 | 必须乘对矩阵 |

经典坑（Camera2Demo 实测）：TextureView 已自动纠正 sensor 方向，预览只需补偿**显示旋转**（`(360 - displayRotation) % 360`）；若把 `SENSOR_ORIENTATION` 也叠加进来（与 JPEG 公式混用），画面就转 90°。**JPEG 才用 sensorOrientation 公式**——预览与拍照是两套方向体系，这是面试最爱问的混淆点。

### Q42. 显示旋转（竖→横）瞬间，两条路径各发生什么？ ★★

（→《显示链路文档》5.4）

- 直通：框架/HWC 更新 layer 的 bufferTransform（设备支持时不需重配流）；若 transform 与 Surface 尺寸变化不同步，可能出现一帧拉伸；
- TextureView：`surfaceChanged`/布局变化 → App 重新计算纹理/视图补偿；补偿晚于布局变化同样有一帧空窗；
- 工程做法：旋转时接受一帧过渡或主动隐藏预览层；高要求场景监听配置变化先锁预览帧再切换（C 层）。

### Q43. 从 openCamera 到首帧上屏，显示链路要过哪几道栅栏？显示侧能优化什么？ ★★★

（→《显示链路文档》5.7，TTFF t0~t6→《性能分析文档》第 3 章）

五道栅栏：①配流（HAL 分配缓冲，gralloc alloc）→ ②填管道（按 pipeline depth 连续产帧填满流水线）→ ③首帧 queue → ④SF 首次合成该层 → ⑤vsync 上屏。

- ①② 是大头且机型差异大（显示侧管不了）；
- 显示侧能做的：**避免 overlay 回退**——预览层压带圆角/任意角度变换的 UI、层叠太多，都会让直通层退回 Client 合成，多一个合成周期（→ Q24）；以及 Surface 尺寸贴近流尺寸避免缩放；
- 一句话：首帧优化主战场在相机侧（建流/预热），显示侧守好"别添乱"。

### Q44. 预览"越拍越慢"的机制链是什么？怎么定位？ ★★★

（→《显示链路文档》5.6；背压传导链图→《Trace分析文档》4.6）

机制链：**消费端慢（GL pass 重/主线程忙/SF 合成重/ImageReader 拿满不还）→ 缓冲不归还 → 队列满 → HAL dequeueBuffer 阻塞 → 流水线 stall → 预览帧率下降、出图延迟增大**。

定位步骤：

1. trace 找 HAL 的 dequeue/queue 切片：dequeue 长阻塞 = 背压确认；
2. 跳到消费端看谁忙：App GL/主线程（TextureView 路径）或 SF composite（合成回退）；
3. dumpsys SurfaceFlinger/Surface 看槽占用：长期满槽佐证；
4. 区分"等归还"（治消费端）vs"等分配"（池耗尽，控流）——修复方向不同（→ Q14）。

### Q45. 高刷屏（90/120Hz）上预览不顺畅，怎么逐段排查？ ★★★

三段节拍逐段对齐（→《显示链路文档》5.8）：

1. **流侧上限**：`StreamConfigurationMap.getOutputMinFrameDuration` 查该流配置的每帧最短时间——流本身只支持 30fps 的话，屏再高也没用；
2. **sensor 侧实际**：`CONTROL_AE_TARGET_FPS_RANGE`——AE 在暗光会收敛到下限（30），这是策略不是 bug；
3. **显示侧匹配**：屏幕刷新率与 setFrameRate 是否协调（`Surface.setFrameRate` API 30+ 告知 SF 该层期望帧率，参与刷新率决策）；
4. 最后看重复显示倍数：90Hz 屏 + 30fps 流 = 每 buffer 显示 3 个 vsync，正常；若间隔不齐（3/2/4 抖动）才是真掉帧，回 trace 查 stall。

### Q46. 30fps 相机在 120Hz 屏幕上，帧会被怎么显示？"重复显示"是掉帧吗？ ★★

SF 对每个 vsync 都要送一张图：没有新 buffer 就**重复合成上一张**——120Hz 屏上每个相机帧显示 4 个 vsync（→《显示链路文档》5.8）。

- **不是掉帧**：掉帧的定义是新 buffer 没按流节拍到达；重复显示只是显示节拍高于生产节拍的必然结果；
- 判定方法：trace 相机 track 的 queue 间隔是否稳定在 33.3ms；稳定 = 正常重复显示；间隔抖动 = 流水线问题；
- 追问：想"顺滑"提升的是**流的帧率**（FPS range/minFrameDuration），而不是显示刷新率。

### Q47. 拍照瞬间预览顿一下，是为什么？ ★★

（→《显示链路文档》4.5/5.9）

多因复合：

1. **precapture 收敛**：AE 预收敛序列占用流水线，预览帧率短暂波动（《性能分析文档》第 5 章）；
2. **池挤占**：JPEG 流瞬间拿走若干缓冲（拍照 ImageReader 持帧 + 编码），总池余量下降，预览 dequeue 等待分配；
3. **单流模式重建**：若 App 为拍照切换会话（非双流常驻），重建期预览必然中断——正确做法是预览+拍照双流常驻（Camera2Demo 模式）。

定位：trace 看 stall 点在 HAL（池/管道）还是 AE 收敛段；修复方向分别对应控池与 precapture 策略。

---

## 七、trace 与 dumpsys 定位

### Q48. dumpsys SurfaceFlinger 排预览问题，看哪些字段？ ★★

（→《显示链路文档》6.1）

```bash
adb shell dumpsys SurfaceFlinger --list   # 找预览层名
adb shell dumpsys SurfaceFlinger          # 层详情
adb shell dumpsys SurfaceFlinger --timestats -dump  # 帧统计
```

| 字段 | 判读 |
|---|---|
| 预览 Layer 是否存在 | 黑屏第一步：没有 = Surface 未建/流没建 |
| `Composition type`：Device/Client | 预览应为 Device（overlay）；Client = 合成回退（费电+时延） |
| transform / bufferTransform | pre-rotation 是否生效（方向问题的证据） |
| 槽占用（queued/acquired） | 长期满槽 = 背压佐证 |
| z 序 | 黑块/被遮挡问题 |

### Q49. trace 里四类相机消费端各出现在哪？怎么认？ ★★

（→《Trace分析文档》1.7 消费端地图，本题给速答）

| 消费端 | trace 形态 |
|---|---|
| SurfaceView（直通） | 帧切片在 **SF 进程**（合成/提交），App 进程渲染"安静" |
| SurfaceTexture/TextureView | App 进程有 `updateTexImage`/onFrameAvailable/GL 绘制切片 |
| ImageReader | App 进程 acquire/close 切片；持帧期长 = 背压风险 |
| 录制 Surface | 编码器进程（MediaCodec）切片 |

快速分诊：预览卡顿先看"卡在 SF 还是 App"——直接把问题归到直通链路或中转链路。

### Q50. trace 怎么区分"卡在 HAL、卡在消费端、卡在 SF"？ ★★★

三步归因（→《显示链路文档》6.3；手法细节→《Trace分析文档》第 5 章）：

1. **相机 track 出帧间隔**：抖动/空档 = HAL/管道问题（再看 dequeue 是否长阻塞——阻塞则是背压而非生产慢）；
2. **消费端 track**：App GL/主线程 busy → 中转路径慢；ImageReader 持帧不还 → 池枯竭；
3. **SF track**：composite 时长长 / GPU Deadline Missed → 合成回退或层太多；FrameTimeline jank 类型给最终归属（App/SF CPU/SF GPU/Display HAL，→ Q51）。

口诀：**先看谁没出帧，再看谁在忙，最后用 FrameTimeline 定责**。

### Q51. FrameTimeline 的 jank 类型怎么用于显示问题归因？ ★★★

（→《Trace面试题》Q6 交叉）

常见类型与归属：`App Deadline Missed`（应用渲染超时——中转路径/重 UI）、`SurfaceFlinger CPU/GPU Deadline Missed`（合成超时——层多/回退）、`Display HAL Deadline Missed`（送显链路）、`Buffer Stuffing`（App 提前塞帧，节拍不齐）。

相机预览场景的典型组合：预览直通 + App Deadline Missed → 问题在 UI 而非预览；预览 track 正常 + SF GPU Missed → 合成回退（回查 Q24 的回退诱因）；相机 track 空档 + 无 jank 标记 → 相机侧生产问题。**FrameTimeline 让"显示问题"有了官方责任划分**，避免把显示锅甩给相机。

### Q52. 直通路径下 App 进程的 track 应该是什么样？如果很忙说明什么？ ★★

应当**安静**：预览期 App 主线程/RenderThread 几乎没有预览相关切片（内容不经过 App）。

如果 App 很忙，两种解读：

1. 实际走的是 TextureView/GL 中转（实现与预期不符，或 PreviewView 落到了 COMPATIBLE）；
2. 与预览无关的 UI 在重绘（动画/列表），挤占了渲染资源——仍会影响中转路径的预览节拍，对直通路径几乎无影响。

这也反过来验证路径：**"App track 忙不忙"是区分两条路径最快的 trace 证据**（→《显示链路文档》6.2）。

---

## 八、综合与场景设计

### Q53. 设计"低时延预览 + AI 分析流 + 拍照"，流怎么配？ ★★★

参考答案（→《显示链路文档》4.5/5.3；CameraX 交叉→《性能分析文档》第 4 章）：

| 流 | 消费端 | 格式 | 缓冲数 | 说明 |
|---|---|---|---|---|
| 预览 | SurfaceView（直通） | PRIV，贴近屏比 | 3~4 | 低时延主线 |
| 分析 | ImageReader | YUV_420_888 低分辨率（≤640×480 级） | 2 + maxImages=2 纪律 | 用 ImageAnalysis 等价：KEEP_ONLY_LATEST |
| 拍照 | ImageReader | JPEG 最大尺寸 | 2 | 拍照瞬间才压力大，及时 close |

设计要点：分析流**独立低分辨率**（别把预览帧转给算法——省带宽省 CPU）；三流并存的池压力要按《性能分析文档》第 6 章算例预算；分析算法慢用"只保最新"策略避免背压反噬预览。

### Q54. 预览页要求圆角+入场动画，又要低时延，怎么权衡？ ★★★

候选方案与取舍：

1. **SurfaceView + UI 层挖洞/遮罩**：圆角由上层 UI 蒙版实现（内容层保持矩形直通）——时延最优，圆角处露底色（C 层常见做法）；
2. **TextureView**：圆角/动画原生支持——代价 +1 帧、GPU 开销；
3. **SF transaction 动画 + SurfaceView**：入场用整层位移动画（Android 7+ 同步动画），圆角仍靠蒙版；
4. **CameraX PreviewView PERFORMANCE + 上层装饰**：系统级封装的方案 1。

决策依据：动画只在入场瞬间 → 选 1/3（平时保持直通，动画期间接受轻微不同步）；动画是常态交互 → 选 2。回答时先问"动画是持续还是瞬时"，这个反问本身就是加分项（→ Q34）。

### Q55. 多摄接力（广角→长焦切换）时，显示层要注意什么？ ★★

- 同一会话内切流（流组合含两个 sensor 的输出）：Surface 尺寸/比例一致的 SurfaceView 可复用，切换时新 sensor 直接往同一 BQ 出帧——SF 无感知，无缝；比例不一致会有一帧缩放过渡（B 层）；
- 跨会话切换（close+reopen）：直通层内容中断 → 黑块风险；用"旧流切离线会话/后台出图 + 新流先出首帧再撤旧层"的交叉淡入缓解（离线会话机制→《OfflineSession文档》）；
- 显示侧配合：切换期间保持 Layer 存在（只换内容源），避免销毁重建 SurfaceView。

### Q56. 一句话总结：相机预览显示问题的排查总纲？ ★★★

**"先归层、再看背压、最后用证据说话"**：

1. **归层**：这是生产问题（HAL 没出帧）、提交问题（队列满）、合成问题（SF/HWC 回退）还是策略问题（WMS/动画）？——用进程归属（trace/dumpsys）切分；
2. **看背压**：任何"慢/顿/越用越差"先确认队列与池（dequeue 阻塞？槽满？ImageReader 不还？）；
3. **用证据**：dumpsys 的 composition type/transform/槽占用 + trace 的 FrameTimeline 责任划分 + 相机 track 出帧间隔——三件证据对应三类根因，不猜。

---

## 附录：与其它资料的对照

| 主题 | 本题集 | 深入资料 |
|---|---|---|
| 显示体系全景 | 板块一~四 | 《Android_Camera_显示链路文档》全文 |
| BufferQueue/BLAST/SF/vsync 源码级 | Q5/Q9/Q15/Q22/Q27 | 《Android_Camera_源码链路文档》第 5 章 |
| trace 判读手法 | 板块七 | 《Android_Camera_Trace分析文档》1.7/4.6、第 3~5 章；《Android_Camera_Trace面试题》 |
| 相机侧性能预算（TTFF/帧预算/内存） | Q43/Q44/Q53 | 《Android_Camera_性能分析文档》第 3~6 章 |
| GL 中转实现 | Q39/Q54 | 《Android_Camera_算法集成文档》第 2 章 |
| Camera2 实战纪律 | Q35/Q36/Q41 | `demo/Camera2Demo`（Java，含 README 12 阶段流程） |
| fence 语义审校 | Q18/Q21 | 《Android_Camera_系统面试题》HAL 板块 |
