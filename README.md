# camera-learning 📷

[<img src="assets/license-mit.svg" alt="License: MIT" width="90">](LICENSE)

个人相机开发学习仓库，覆盖 **Android 与 iOS 两大平台的相机框架**：Android 部分以 AOSP 官方文档与源码为基（可逐行溯源），iOS 部分以 Apple 官方文档/WWDC 为基（全栈闭源，采用可信度分层标注）。

## 文档关系图谱

```mermaid
flowchart TB
    subgraph AND["Android 学习闭环"]
        A1["学习文档<br/>框架机制（7 章）"] --> A2["接口文档<br/>API 速查（6 章）"]
        A2 --> A3["源码链路文档<br/>CameraService + 显示链路（5 章）"]
        A3 --> A4["ISP/3A 文档<br/>成像与平台（5 章）"]
        A4 --> A5["算法集成文档<br/>预览/拍照链路（5 章）"]
        A3 --> A5
        A5 --> A6["Trace 分析文档<br/>性能定位（6 章）"]
        A4 --> A6
        A6 --> A7["性能分析文档<br/>指标/体系总纲（8 章）"]
        A5 --> A7
        A3 --> A8["OfflineSession 文档<br/>离线会话专题（官方源码级）"]
        A5 --> A8
        A1 --> A9["开发知识文档<br/>通用开发体系（14 章）"]
        A3 --> A10["显示链路文档<br/>图形栈与预览显示"]
        A6 --> A10
        A2 --> A11["测试与认证体系文档<br/>CDD/CTS/ITS/VTS/MPC"]
        A4 --> A11
        A2 --> A12["多形态与多窗口适配文档<br/>大屏/折叠/平板/多窗口"]
        A4 --> A12
        A2 --> A13["录像链路文档<br/>编码/封装/推流"]
        A7 --> A13
    end
    subgraph IV["面试题集（按考点反查主文档）"]
        Q1["APP 面试题（65）"]
        Q2["系统面试题（45）"]
        Q3["追问链（16 链）"]
        Q4["Trace 面试题（26）"]
        Q6["性能分析面试题（46）"]
        Q5["通用面试题（69）"]
        Q7["显示链路面试题（56）"]
        Q8["CameraX 面试题（50）"]
        Q9["新特性面试题（50）"]
    end
    subgraph IOS["iOS 学习闭环"]
        B1["iOS 学习文档（9 章）"] --> B2["iOS 接口文档（6 章）"]
        B2 --> B3["iOS ISP/图像管线（4 章）"]
    end
    A1 -.->|"APP 考点"| Q1
    A2 -.->|"接口/追问"| Q3
    A3 -.->|"系统考点"| Q2
    A4 -.->|"ISP/平台考点"| Q2
    A8 -.->|"离线会话考点（Q12/Q46）"| Q2
    A10 -.->|"显示/预览合成考点"| Q2
    A10 -.->|"显示链路考点"| Q7
    A6 -.->|"性能考点"| Q4
    A7 -.->|"性能体系考点"| Q6
    A9 -.->|"通用考点（题/解对照）"| Q5
    A1 -.->|"通用底座"| Q5
    A2 -.->|"CameraX 考点"| Q8
    A2 -.->|"新版本 API 考点"| Q9
    A11 -.->|"认证/ITS 考点"| Q9
    A1 <-->|"跨平台对照"| B1
    A2 <-->|"API 对照"| B2
    A4 <-->|"3A/管线映射"| B3
```

读图方式：

- **Android 主线**（实线）：框架机制 → API 速查 → 源码链路 → ISP/3A → 算法集成 → Trace 性能分析，前一份是后一份的基础；OfflineSession 文档是从源码链路与算法集成延伸出的**专题深潜**，开发知识文档是从学习文档延伸出的**通用底座**；测试与认证、大屏适配、录像链路三份专题从接口文档（及 ISP/性能文档）向外延伸；
- **面试题集**（虚线）：按考点反查对应主文档，答案可逐层溯源；
- **iOS 三份**（双向箭头）：与 Android 体系平行，章节按"架构/接口/ISP"一一对照阅读。

## 目录结构

```
camera-learning/
├── Android/                          # Android 相机学习资料
│   ├── Android_Camera_学习文档.md     # ★ 主文档：AOSP Camera 框架与机制（7 章）
│   ├── Android_Camera_接口文档.md     # ★ 主文档：应用层 + HAL 层接口速查（6 章，含 API 30→37 新版本能力速查）
│   ├── Android_Camera_源码链路文档.md # ★ 主文档：framework/CameraService 源码实现（5 章）
│   ├── Android_Camera_ISP_3A文档.md  # ★ 主文档：sensor/ISP 管线 + 3A 算法 + 高通/MTK 平台 HAL + 画质评测（5 章）
│   ├── Android_Camera_Trace分析文档.md # ★ 性能分析：Perfetto trace 基础 + 相机启动/拍照实战（6 章）
│   ├── Android_Camera_性能分析文档.md # ★ 性能总纲：指标/度量/分域优化/线上体系，含官方与业界实践（8 章）
│   ├── Android_Camera_算法集成文档.md # ★ 算法工程：预览/拍照两条链路的算法集成与选型（5 章）
│   ├── Android_Camera_OfflineSession文档.md # ★ 专题：离线会话三层官方语义（App/Service/HAL，API 30+，全链路时序与约束清单）
│   ├── Android_Camera_显示链路文档.md # ★ 专题：图形栈全景（Surface/BufferQueue/SF/HWC）与相机预览显示两路径
│   ├── Android_Camera_测试与认证体系文档.md # ★ 专题：CDD/CTS/CTS Verifier/ITS/VTS/MPC 与保证的流组合（8 章）
│   ├── Android_Camera_多形态与多窗口适配文档.md # ★ 专题：Android 16/17 自适应、折叠态方向映射、小折叠外屏/平板、多窗口相机资源竞争
│   ├── Android_Camera_录像链路文档.md # ★ 专题：Camera → 编码（MediaCodec）→ 封装（Muxer）/推流全链路
│   ├── Android_开发知识文档.md        # ★ 通用底座：组件/IPC/Handler/View/Jetpack/协程/Compose/网络/存储/性能/稳定性/构建/安全/版本演进（14 章）
│   ├── interview/                    # 面试题集（9 份）
│   │   ├── Android_Camera_APP_面试题.md  # APP 层综合（65 题，★~★★★ 分级）
│   │   ├── Android_Camera_系统面试题.md  # framework/HAL/ISP 系统向进阶（45 题）
│   │   ├── Android_Camera_追问链面试题.md # 面试官追问链模拟（16 条链，逐层下潜）
│   │   ├── Android_Camera_Trace面试题.md # Camera 性能分析 trace 专项（26 题）
│   │   ├── Android_Camera_性能分析面试题.md # Camera 性能工程专项（46 题：指标/启动/预览/拍照/内存/功耗热/监控体系/案例 + 公开资料扩展专题）
│   │   ├── Android_Camera_显示链路面试题.md # 图形栈与预览显示专项（56 题）
│   │   ├── Android_Camera_CameraX面试题.md # CameraX 专项：UseCase/SessionConfig/拍摄预览分析录像/扩展与互操作（50 题）
│   │   ├── Android_Camera_新特性面试题.md # Android 11→17 新 API 专项（50 题，按版本 × 主题）
│   │   └── Android_通用面试题.md         # Android 通用八股（69 题，12 大板块）
│   ├── aosp_camera_docs/             # 学习文档的分章源文件（chapter01~07）
│   ├── api_docs/                     # 接口文档的分章源文件（ch1~ch6）
│   ├── src_docs/                     # 源码链路文档的分章源文件（ch1~ch5）
│   ├── isp_docs/                     # ISP/3A 文档的分章源文件（ch1~ch5）
│   ├── trace_docs/                   # Trace 分析文档的分章源文件（ch1~ch6）
│   ├── perf_docs/                    # 性能分析文档的分章源文件（ch1~ch8）
│   ├── algo_docs/                    # 算法集成文档的分章源文件（ch1~ch5）
│   ├── dev_docs/                     # 开发知识文档的分章源文件（ch1~ch14 + 附录）
│   └── images/                       # 文档配图（44 张，已本地化，可离线阅读）
└── IOS/                              # iOS 相机学习资料
    ├── iOS_Camera_学习文档.md         # ★ 主文档：AVFoundation 架构与机制（9 章）
    ├── iOS_Camera_接口文档.md         # ★ 主文档：AVFoundation 接口速查 + PhotoKit/导出 + 两平台对照（6 章）
    ├── iOS_Camera_ISP_图像管线文档.md # ★ 主文档：Apple 计算摄影 + 应用侧处理栈 + 3A 映射（4 章）
    ├── ios_camera_docs/              # 学习文档的分章源文件（chapter01~09）
    ├── api_docs/                     # 接口文档的分章源文件（ch1~ch6）
    └── pipeline_docs/                # 图像管线文档的分章源文件（ch1~ch4）
```

## Android 四份主文档

| 文档                                                                  | 内容                                                                                                               | 适用场景                            |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [Android\_Camera\_学习文档.md](Android/Android_Camera_学习文档.md)          | 依据 AOSP 官方文档"摄像头"板块全部 31 个页面整理：概览与架构、核心概念（3A/元数据/流配置）、性能优化、版本控制、18 个相机功能专题                                       | 系统学习 Camera 框架机制                |
| [Android\_Camera\_接口文档.md](Android/Android_Camera_接口文档.md)          | Camera2 / CameraX / Camera1 / NDK 应用层接口速查 + HAL 层（camera3.h、AIDL HAL、camera\_metadata）接口与元数据体系；第 2 章含 CameraX 1.4→1.7 版本演进（SessionConfig/Feature Group、低光增强、高速录制、Jetpack Extensions、Camera2Interop V2 与 Kotlin DSL），第 6 章为 API 30→37 新版本能力速查                   | 写代码时查方法、查接口、做版本适配                     |
| [Android\_Camera\_源码链路文档.md](Android/Android_Camera_源码链路文档.md)      | framework/CameraService 源码实现：三进程模型、openCamera 全链、会话与请求下发、结果回程与错误恢复、缓冲区到屏幕的显示链路（BufferQueue/BLAST/SF/HWC，AOSP main 分支源码与官方图形文档逐段核对，Mermaid 流程图/时序图）           | 框架开发、面试准备、问题排查                  |
| [Android\_Camera\_ISP\_3A文档.md](Android/Android_Camera_ISP_3A文档.md) | Sensor 成像原理、ISP 处理管线与统计模块、3A 算法（含 libcamera 开源实现逐函数分析）、高通 CAMX/Chi-CDK 与 MTK mtkcam 平台 HAL 架构，第 5 章为画质评测（OECF/DR/SNR/MTF/ΔE/shading/畸变/杂光/伪影/视频/3A 行为，ISO 标准与 ITS 场景对应；材料按 A/B/C 可信度分层标注） | ISP/3A 入门、平台 HAL 调研、画质评测、tuning 团队衔接 |

建议阅读顺序：先读学习文档第 1 章建立整体图景 → 第 2 章核心机制 → 接口文档第 1/4 章对照应用层与 HAL 层的方法表 → 源码链路文档打通三层调用链 → ISP/3A 文档下沉到硬件与算法 → 其余章节按需查阅。

三份机制/源码文档共同特性：

* 每节附**官方来源链接**，可溯源到 AOSP 文档 / API 参考 / AOSP 源码（源码链路文档精确到文件与行号）；
* 配图已下载到本地（`images/`），**整仓克隆后可完全离线阅读**；源码链路文档与 ISP/3A 文档的图全部为 Mermaid 语法，可在 GitHub/Gitee/Typora 直接渲染；
* 关键表格（3A 状态机、版本对照、HAL ops、元数据统计、AIDL 接口方法表）以 Markdown 表格保留。

ISP/3A 文档额外特性：厂商闭源内容（CAMX/mtkcam 内部）按 **A（可验证官方资料）/ B（公开通行知识）/ C（社区多源印证）** 三级可信度逐条标注，不可印证的细节一律不写；开源参考实现（libcamera 的 AE/AWB/AF、内核 rkisp1/CAMSS 驱动）均给出可复查的源码来源。

## Camera 性能分析文档（总纲）

| 文档 | 内容 | 适用场景 |
|---|---|---|
| [Android_Camera_性能分析文档.md](Android/Android_Camera_性能分析文档.md) | 指标体系与性能预算（含行业 KPI 术语）、度量方法学（实验室/线上/FrameMetrics/JankStats）、启动/预览/拍照录像/内存带宽/功耗热五大分域优化、稳定性与线上体系（Vitals 红线、CI 门禁、事故复盘、成熟度自检）；**不限于本仓库**，融合 Android 官方文档（Vitals/Thermal/Baseline Profiles/Macrobenchmark/CameraX/前台服务）、androidx 库与公开工程实践 | 建立相机性能体系、指标对齐、优化立项与验收 |

与《Trace分析文档》（工具与判读）、《性能分析面试题》（速查）配套：总纲定口径与体系，Trace 文档给数据采集方法，题集供自测。

## Camera 性能分析文档（Trace）

| 文档                                                                   | 内容                                                                                                   | 适用场景                           |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------ |
| [Android\_Camera\_Trace分析文档.md](Android/Android_Camera_Trace分析文档.md) | Perfetto/Systrace 基础（数据模型、线程状态、渲染与 FrameTimeline）、抓取配置与自定义打点、Camera 启动与拍照延迟的逐段 trace 分析、归因方法论、常用 SQL | 性能优化、实验室/线上问题定位、面试 Q65/Q40 的深化 |

建议配合《Android\_Camera\_APP\_面试题》Q65（首帧启动优化）与《Android\_Camera\_系统面试题》Q40（perfetto 拆拍照出图慢）使用：面试题给结论清单，本篇给数据采集与证据链。

## Camera 算法集成文档

| 文档                                                             | 内容                                                                                                                                                | 适用场景                          |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| [Android\_Camera\_算法集成文档.md](Android/Android_Camera_算法集成文档.md) | 算法集成的分层地图（ISP 固件/HAL Node/Framework/App）、预览实时链路（HAL 内嵌 vs App GL vs 双流）、拍照高质量链路（HAL 多帧/ZSL reprocess/App 后处理/离线会话）、工程细节（数据/同步/线程/内存/热）、选型决策树与五个案例 | 相机算法方案设计、HAL/App 集成选型、性能与画质权衡 |

建议与《Android\_Camera\_ISP\_3A文档》第 2~~4 章（ISP stage/3A/平台 HAL）、《Android\_Camera\_Trace分析文档》第 3~~5 章（定位算法导致的掉帧/延迟）配合阅读。

## Camera OfflineSession 专题文档

| 文档 | 内容 | 适用场景 |
|---|---|---|
| [Android_Camera_OfflineSession文档.md](Android/Android_Camera_OfflineSession文档.md) | 离线会话（Offline Session）官方源码级专题：问题定义与核心思想、版本与能力地图（App API 30 / HIDL 3.6 / AIDL HAL）、App 层 API 语义（switchToOffline、supportsOfflineProcessing、回调与状态机）、完整 App 使用流程图/时序图与 Java 示例（连拍中途切模式全链路）、系统内部全链路切换时序图、Framework 原生层（CameraDeviceClient/Camera3OfflineSession/CameraOfflineSessionClient）、HAL AIDL 协议逐条解析（含 HalStream.supportOffline 规则与离线期间保证流组合）、17 条约束速查表、与 abortCaptures/ZSL/CameraX/iOS 机制对比、面试速记 10 条；全部关键语义附 AOSP/官方出处链接 | 离线会话机制深潜、App 集成参考、系统向面试、HAL 协议核对 |

## Camera 显示链路文档（图形栈 × 预览显示）

| 文档 | 内容 | 适用场景 |
|---|---|---|
| [Android_Camera_显示链路文档.md](Android/Android_Camera_显示链路文档.md) | 图形显示体系与相机预览的专题整合（7 章）：图形栈全景（App/SurfaceFlinger/HWC 三方、UI 帧与相机帧两条生命线）、核心对象（Surface/SurfaceControl/BufferQueue 状态机/BLASTBufferQueue/fence 双视角辨析）、SurfaceFlinger 合成（HWC overlay vs GPU Client、pre-rotation、相机层两种形态）、消费端家族八维对比（SurfaceView/TextureView/SurfaceTexture/ImageReader/录制 Surface/PreviewView）、**相机预览两条路径**（直通与 GL 中转的完整时序图、时延帧数账、旋转两套解法含 Camera2Demo 实测经验、背压机制链）、7 条坑位清单、dumpsys/trace 定位与优化清单、面试速记 10 条；源码级细节指路《源码链路文档》第 5 章，不重复 | 预览显示选型与时延优化、预览旋转/黑块/背压排障、系统向面试（SF/HWC/fence） |

## Camera 测试与认证体系文档

| 文档 | 内容 | 适用场景 |
|---|---|---|
| [Android_Camera_测试与认证体系文档.md](Android/Android_Camera_测试与认证体系文档.md) | "一台设备的相机怎么证明合格"（8 章）：六套测试的角色分工与认证顺序（CDD → VTS → CTS → CTS Verifier/ITS → GTS/MPC）、MPC 31/33/34/35 的相机要求与 CDD 16 的 MPC 35 逐条条款、CTS 相机用例位置与延迟门槛、CTS Verifier 与 Camera ITS（环境/配置/场景总表/结果语义 PASS·FAIL·FAIL\*·SKIP·PASS\*/16-17 变更/DNG 噪声模型/失败定位）、VTS 的 AIDL 相机 HAL 测试、**保证的流组合**（LEGACY/LIMITED/FULL/LEVEL_3、RAW/BURST、并发 s1440p、多分辨率、超高分辨率、HEIC 替换规则）与上机检查清单 | 相机认证/测试、HAL bring-up 验收、系统向面试、流组合选型 |

## Camera 大屏 / 折叠屏适配文档

| 文档 | 内容 | 适用场景 |
|---|---|---|
| [Android_Camera_多形态与多窗口适配文档.md](Android/Android_Camera_多形态与多窗口适配文档.md) | 相机 App 的自适应改造（7 章）：Android 16/17 强制变更（sw ≥ 600dp 忽略方向/尺寸调整/宽高比，17 起不能 opt-out）、折叠屏方向（`INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP` 的 NORMAL/FOLDED、Jetpack WindowManager `FoldingFeature` 状态/铰链/遮挡、半折叠桌面模式、方向计算）、**小折叠（翻盖）与外屏**（`DeviceState` 的 OUTER/INNER_PRIMARY、rear display mode、FOLDED 方向、半折叠握持、第三方边界）、多窗口与相机资源竞争（多 resume、`onCameraAccessPrioritiesChanged`、`ERROR_CAMERA_IN_USE`、PiP、前台服务）、**平板适配**（窗口尺寸类别断点、平板不参与 MPC、两栏/横竖屏/键鼠、外接 USB 相机 EXTERNAL）、取景器自适应（ViewPort/ScaleType/ImplementationMode、Compose `CameraXViewfinder` EXTERNAL/EMBEDDED、坐标映射）、拍照/录像/分析方向与窗口尺寸、检查清单与常见坑 | 大屏/折叠/平板/多窗口适配、相机多窗口排障、targetSdk 36/37 升级 |

## Camera 录像链路文档

| 文档 | 内容 | 适用场景 |
|---|---|---|
| [Android_Camera_录像链路文档.md](Android/Android_Camera_录像链路文档.md) | Camera → 编码 → 封装/推流全链路（9 章）：端到端数据流与三条实现路线（MediaRecorder / MediaCodec+MediaMuxer / CameraX Recorder）、Camera2 录像会话与流组合、MediaCodec 参数（码控/Profile/低延迟）与 10 位 HDR（HEVC Main10/HLG）、MediaMuxer 与 CameraX 的 Media3 Muxer、暂停恢复与 PTS/音画同步、音频采集与漂移、CameraX 实践（Quality/Finalize 错误码/HFR/编码格式）、直播推流（CBR/协议/延迟预算/弱网）、起录延迟与丢帧定位、故障速查 | 录像/直播开发、音画同步与文件损坏排查、性能优化 |

## Android 开发知识文档（通用底座）

| 文档 | 内容 | 适用场景 |
|---|---|---|
| [Android_开发知识文档.md](Android/Android_开发知识文档.md) | 通用开发知识体系（14 章，2026-10 版本事实经联网校准）：组件与生命周期（四大组件/launchMode/前台服务/进程优先级）、进程与 IPC（Zygote/Binder 一次拷贝/AIDL 三件套）、Handler 消息机制（源码级/同步屏障与 VSync/ANR）、View 体系（三大流程/事件分发/滑动冲突/RecyclerView 缓存/Surface 家族）、Jetpack 与官方架构指南（三层 UDF/ViewModel/Room/DataStore/WorkManager/Navigation/Hilt）、Kotlin 协程与 Flow（挂起原理/结构化并发/StateFlow vs SharedFlow）、Compose（重组与稳定性/副作用 API/渲染性能）、网络（OkHttp 拦截器链/Retrofit 动态代理/序列化选型/证书固定）、存储（SP 缺陷/DataStore/Scoped Storage/FileProvider）、性能索引章、稳定性与测试（ANR 定位/LeakCanary/测试金字塔）、构建与发布（AGP 9.0/R8/签名/AAB/KMP）、安全与权限（三态/演进 10→17/Keystore）、版本演进（API 30→37 速查）；与《Android\_通用面试题》69 题构成题/解对照 | Android 通用知识系统学习、通用面试准备、非相机领域的工程查阅 |

## iOS 三份主文档

| 文档                                                          | 内容                                                                                                                                                        | 适用场景                        |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| [iOS\_Camera\_学习文档.md](IOS/iOS_Camera_学习文档.md)              | iOS 相机软件栈分层（与 Android 三进程模型对照）、AVFoundation 会话—输入—输出模型、3A 接口面、拍照/录像管线、多摄与深度、版本演进（iOS 8→26），照片库与 HDR 交付（PhotoKit/Adaptive HDR）、音频会话、性能与导出，全程与 Android 系列对照 | 有 Android 背景系统学习 iOS 相机     |
| [iOS\_Camera\_接口文档.md](IOS/iOS_Camera_接口文档.md)              | Session/Device/Photo/Video/高级能力接口字段与方法速查，PhotoKit/音频会话/导出编辑接口，第 5 章为两平台 3A 元数据与流语义总对照表 + 迁移检查清单                                                           | 写代码时查方法、跨平台迁移               |
| [iOS\_Camera\_ISP\_图像管线文档.md](IOS/iOS_Camera_ISP_图像管线文档.md) | Apple 传感器/ISP 公开口径与可观测边界、计算摄影体系（Smart HDR/Photonic Engine/ProRAW/Log）、应用侧处理栈（Core Image/Metal/VideoToolbox）、3A 控制面两平台完整映射                                 | 理解 Apple 成像行为、跨平台图像架构、3A 对齐 |

建议阅读顺序：学习文档第 1 章（三个结构差异：没有 HAL、没有逐帧元数据、计算摄影默认在场）→ 第 2 章会话模型 → 第 3 章 3A 对照 → 第 4 章拍照/录像管线 → 第 7/8 章照片库与音频闭环 → 接口文档第 5 章总对照表 → 图像管线文档按需深入。

iOS 系列文档特性：

* iOS 全栈闭源，**不设源码链路文档**；以 Apple 官方文档 / WWDC / AVCam 官方示例为 A 层来源，逐节附链接，延续 A/B/C 可信度分层；
* 章节组织与 Android 系列同位对照（学习/接口/ISP 三份 ↔ Android 四份），每个 3A 与能力主题均给出 Android 元数据/接口的映射表；
* 全部流程图/时序图为 Mermaid 语法；iOS 26（2025）与 WWDC26 的新 API（Cinematic 捕获、Capture Controls、ProRes RAW/Genlock、高分辨率拍照）已纳入版本演进与能力章节。

## 面试题集（9 份）

| 文档                                                                           | 定位                                                                                     | 题量          |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ----------- |
| [Android\_Camera\_APP\_面试题.md](Android/interview/Android_Camera_APP_面试题.md)  | APP 层综合：架构/API/3A/数据流/性能 + 进阶三板块与实战题，★\~★★★ 分级                                         | 65 题        |
| [Android\_Camera\_系统面试题.md](Android/interview/Android_Camera_系统面试题.md)       | 系统向进阶：CameraService 深挖、HAL3 协议工程、ISP/3A 算法工程、平台架构与调试实战（CAMX/mtkcam/perfetto/tuning）    | 45 题        |
| [Android\_Camera\_追问链面试题.md](Android/interview/Android_Camera_追问链面试题.md)     | 模拟真实面试节奏：16 条追问链逐层下潜（APP → 框架 → HAL/驱动），标注答断点与链底 ⏹                                     | 16 链 \~80 问 |
| [Android\_Camera\_Trace面试题.md](Android/interview/Android_Camera_Trace面试题.md) | Camera 性能分析 trace 专项：trace 基础/抓取、启动与拍照延迟分析、方法论与实战案例，答案可回溯到《Android\_Camera\_Trace分析文档》 | 26 题        |
| [Android\_Camera\_性能分析面试题.md](Android/interview/Android_Camera_性能分析面试题.md) | Camera 性能工程专项：指标体系与度量、启动/预览/拍照优化、内存与多路流带宽、功耗热与降级矩阵、线上监控与 CI 回归、实战案例；板块九为公开资料扩展（JankStats/Thermal API/功耗工具链/CameraX 性能/Vitals/Macrobenchmark/行业 KPI） | 46 题        |
| [Android\_Camera\_显示链路面试题.md](Android/interview/Android_Camera_显示链路面试题.md) | 图形栈与预览显示专项：图形栈全景、BufferQueue 与缓冲管理、Fence 双视角、SF 合成与 VSync、SurfaceView/TextureView 选型、相机预览实战（旋转/首帧/背压/高刷）、trace 与 dumpsys 定位、场景设计；答案可回溯《Android\_Camera\_显示链路文档》 | 56 题        |
| [Android\_Camera\_CameraX面试题.md](Android/interview/Android_Camera_CameraX面试题.md) | CameraX 专项：Use Case 架构、`SessionConfig`/Feature Group 与能力查询、ImageCapture（RAW/postview/屏幕闪光）、预览与 CameraController/Compose 取景器、ImageAnalysis 背压与 GPU 分析、VideoCapture/Recorder/HFR、Jetpack Extensions 与 Camera2Interop V2、1.4→1.7 版本演进；答案可回溯《Android\_Camera\_接口文档》第 2 章 | 50 题        |
| [Android\_Camera\_新特性面试题.md](Android/interview/Android_Camera_新特性面试题.md) | Android 11→17 相机新 API 专项：版本总览与适配策略、变焦/裁剪/旋转、超高分辨率与 10 位输出、会话与流组合查询、低光增强/混合 AE/CCT/闪光强度、读出时间戳与时间戳基准、折叠态方向、扩展与 Intent；答案可回溯《Android\_Camera\_接口文档》第 6 章 | 50 题        |
| [Android\_通用面试题.md](Android/interview/Android_通用面试题.md)                      | 通用八股：组件/Handler/View（含自定义 View 专题）/IPC/协程/性能/Jetpack/Kotlin/Compose/网络/ART，含相机场景交叉引用   | 69 题        |

建议用法：按目标岗位选题集（APP 岗 → APP 综合 + 通用 + 追问链；系统/framework 岗 → 系统 + APP 综合；CameraX/应用框架岗 → CameraX 专项 + 新特性 + APP 综合；性能优化岗 → 性能分析 + Trace 专项 + 系统题 Q40/Q41；显示/多媒体岗 → 显示链路专项）；九份题集互为索引，答案可回溯到对应主文档章节。

## 资料来源与致谢

* [AOSP 官方文档 - 摄像头](https://source.android.google.cn/docs/core/camera?hl=zh-cn)（CC BY 4.0）
* [Android API 参考](https://developer.android.google.cn/reference)（Camera2 / CameraX / Camera1 / NDK）
* [Apple 开发者文档](https://developer.apple.com/documentation/avfoundation)（AVFoundation / CoreImage / VideoToolbox / DriverKit）、[WWDC 视频](https://developer.apple.com/videos/)、[AVCam 官方示例](https://developer.apple.com/documentation/avfoundation/capture_setup/avcam_building_a_camera_app)
* AOSP 源码（main 分支）：[frameworks/av/services/camera/libcameraservice](https://android.googlesource.com/platform/frameworks/av/+/refs/heads/main/services/camera/libcameraservice/)、[hardware/interfaces/camera](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/camera/)、[camera3.h](https://android.googlesource.com/platform/hardware/libhardware/+/refs/heads/main/include_all/hardware/camera3.h)、[system/media/camera](https://android.googlesource.com/platform/system/media/+/refs/heads/main/camera/docs/)

本文档为个人学习笔记，内容为对官方资料与开源代码的整理与转述，如有侵权或谬误请联系更正。

## 许可证

本仓库原创整理内容以 [MIT](LICENSE) 许可发布（Copyright © 2026 chiangyang）。

其中衍生自 AOSP 官方文档的部分，依据上游许可 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 保留署名再分发（来源见上文"资料来源与致谢"）；Apple 官方文档/WWDC 材料的引用为学习性整理，版权归 Apple 所有。

## 更新日志

* 2026-09-05：首次整理，完成 Android 相机学习文档与接口文档，配图本地化。
* 2026-09-06：新增《Android\_Camera\_源码链路文档》（framework/CameraService 源码链路 4 章，21 张 Mermaid 图，全部结论出自 AOSP main 分支源码并附行号）。
* 2026-09-06：新增《Android\_Camera\_ISP\_3A文档》（sensor/ISP 管线、3A 算法与平台 HAL 4 章，24 张 Mermaid 图；含 libcamera 开源算法分析、Qualcomm 官方文档引用，内容按 A/B/C 可信度分层标注）。
* 2026-09-19：ISP/3A 文档第 3 章扩充：新增闪光灯 3A 与 precapture 时序（3.2.7）、AWB Bayes 色温估计算法逐函数分析（3.3.5）、多摄 3A 同步元数据与变焦切换（3.5.5）；全部分章源文件加入与主文档的同步声明。
* 2026-09-19：新增 iOS 系列三份主文档（《iOS\_Camera\_学习文档》6 章、《iOS\_Camera\_接口文档》5 章、《iOS\_Camera\_ISP\_图像管线文档》4 章）及对应分章源文件：以 Apple 官方文档/WWDC 为 A 层来源，延续 A/B/C 可信度分层，全程与 Android 系列对照（3A/元数据/能力映射表），不设源码链路文档（iOS 闭源）。
* 2026-09-19：iOS 系列补全闭环：学习文档扩至 9 章（新增第 7 章照片库与 HDR 交付/PhotoKit/Adaptive HDR Gain Map、第 8 章音频会话 AVAudioSession、第 9 章性能/导出/空间视频；第 1 章增补"无 CameraX 等价物"定位、第 5 章扩充 Continuity Camera）；接口文档扩至 6 章（新增第 6 章 PhotoKit/音频/导出接口速查）。
* 2026-10-18：新增面试题集 3 份：《Android\_Camera\_系统面试题》（framework/HAL/ISP 系统向进阶 45 题）、《Android\_Camera\_追问链面试题》（16 条追问链模拟面试节奏）、《Android\_通用面试题》（12 板块 69 题）；与既有《Android\_Camera\_APP\_面试题》构成 4 份题集；同日补充自定义 View 专题、Q16 Handler 泄漏 Java demo、Q30 AIDL 详解与 demo、Q41 Baseline Profile 实操流程、Q65 首帧启动扩写。
* 2026-10-18：新增《Android\_Camera\_Trace分析文档》（6 章：trace 基础、抓取与工具链、Camera 启动/拍照延迟分析、归因方法论、Perfetto SQL）+ trace\_docs/ 分章源文件；与首帧优化（Q65）、perfetto 排查（系统题 Q40）交叉引用。
* 2026-10-18：新增面试题集《Android\_Camera\_Trace面试题》（26 题：trace 基础/抓取/启动/拍照/方法论实战），面试题集增至 5 份；修正 Trace 文档 ch3/ch4 时序图与 ch1 数据来源图。
* 2026-10-18：新增《Android\_Camera\_算法集成文档》（5 章：分层地图、预览算法集成、拍照算法集成、工程细节、选型与案例）+ algo\_docs/ 分章源文件；涵盖 HAL/ISP 内嵌、App GL、ZSL reprocess、多帧融合、离线会话与相机算法选型决策树。
* 2026-10-18：README 新增“文档关系图谱”（Mermaid）：Android 主线（学习→接口→源码→ISP/3A→算法→Trace）、5 份面试题集反查关系、iOS 三份对照关系；徽章改为本地 SVG（解决 shields.io 外链加载失败）。
* 2026-10-25：新增面试题集《Android\_Camera\_性能分析面试题》（46 题：指标体系与度量/启动/预览流畅性/拍照延迟/内存与带宽/功耗热与稳定性/线上监控与 CI 回归/实战案例 + 板块九公开资料扩展——JankStats/FrameMetrics、Thermal API、功耗测量工具链、CameraX 性能配置、Android Vitals、Macrobenchmark、行业 KPI 术语），面试题集增至 6 份；同日完成 interview 目录 5 份题集的事实审校（Camera Extensions API 31、Binder 线程池 15、fence 语义、SENSOR_TIMESTAMP 定义等 12 处修正）。
* 2026-10-25：新增《Android\_Camera\_性能分析文档》（8 章 + perf\_docs/ 分章源文件）：指标体系与预算、度量方法学（FrameMetrics/JankStats/三环境分工）、启动/预览/拍照录像/内存带宽/功耗热分域优化、稳定性与线上体系（Vitals/CI 门禁/复盘模板/成熟度）；内容融合仓库文档与官方公开资料（Vitals、Thermal API、Baseline Profiles、Macrobenchmark、CameraX、Battery Historian）与业界实践，README 关系图谱同步更新。
* 2026-10-25：《Android\_Camera\_性能分析文档》全 8 章扩写为详解版（593 → 1207 行）：各章补充机制推导、代码骨架（FrameMetrics/JankStats/Thermal 监听/两段式会话/栅栏模式/消费纪律/退避重试/Macrobenchmark）、算例（帧预算分账、曝光-帧率数学、内存峰值、带宽、高速摄像延迟换算）与实践纪律（滞回设计、基线管理、复盘模板、成熟度自检）。
* 2026-10-25：新增《Android\_Camera\_OfflineSession文档》（离线会话官方源码级专题，单文件 9 章）：App API（API 30：switchToOffline/supportsOfflineProcessing/回调状态机/Java 示例）、Framework 原生层（CameraDeviceClient/Camera3OfflineSession/CameraOfflineSessionClient）、HAL AIDL 协议逐条解析（三个 parcelable、HalStream.supportOffline、离线期间保证流组合）、全链路时序图与 17 条约束速查表，关键语义全部附 AOSP/官方链接；修正《算法集成文档》3.5 节"App 侧无直接 API"的错误表述（聚合文档与 algo\_docs/ch3 同步），系统题 Q12、APP 题 Q46 补充交叉引用，README 关系图谱新增 A8 节点。
* 2026-10-25：《Android\_Camera\_OfflineSession文档》第 3 章扩充完整 App 使用示例：新增 3.6 App 视角流程图（能力检查→配流→流级查询→连拍→切换决策→离线收尾/降级路径）、3.7 App 级时序图、3.8 两种连拍形态与离线会话兼容性说明（非重复 `capture()` 可迁移 / `setRepeatingRequest` 会被 abort）与完整 Java 示例（OfflineBurstCamera：打开相机→配流→预览→连拍→switchToOffline→离线回调→ImageReader 持续消费→资源收尾，minSdk 30）。
* 2026-10-26：《Android\_Camera\_Trace分析文档》补充消费端地图：ch1 新增 1.7"相机帧在 trace 上流向哪里"（SurfaceView 直通/SurfaceTexture GL 中转/ImageReader/录制 Surface 四类消费端的帧流向、观察 track、卡顿特征与背压传导对照表 + GL 中转背压时序图，原小结顺延为 1.8）；ch4 的 4.6 扩写为 ImageReader 背压传导链（`maxImages` 语义、忘 close/同步重活的传导链图、trace 判读三要点）并新增速查表条目"越拍越慢"；00\_intro 结构表与文档关系补充对性能分析文档 4.4/接口文档 1.8/算法集成文档第 2 章的交叉引用。
* 2026-10-26：《Android\_Camera\_源码链路文档》新增第 5 章"从 queueBuffer 到屏幕：BufferQueue 与显示链路"（967 → 1129 行，4 章 → 5 章）：BufferQueue 官方模型与生命周期/gralloc 分配跨进程共享、BLASTBufferQueue 逐成员源码分析（one-way 事务/mMaxAcquiredBuffers=1/releaseBufferCallback 闭环/transactionCommittedCallback 与 FrameTimeline 衔接/Android Studio profiler 计数器）、SurfaceFlinger vsync 工作循环与 HWC/客户端合成分工及预旋转、SurfaceTexture 双队列与 TextureView、VSync 相位差端到端时序；A 层 = AOSP 图形官方文档三页 + frameworks/native BLASTBufferQueue.h（main 分支核对）；README 关系与 Trace 文档交叉引用同步更新。
* 2026-10-26：《Android\_Camera\_源码链路文档》第 5 章补充 5.4.3"三相位：一次上屏挂在两个 vsync 上"（A 层，引 AOSP VSYNC 官方专页）：硬件 vsync 唯一（HWC 产生）经 DispSync 软件锁相环拆为 VSYNC（app 相位）与 SF\_VSYNC（合成相位）两路信号、相位偏移配置项与"显示 N/合成 N+1/渲染 N+2"流水线并行原理及代价（deadline 由此推导）、相机作为唯一不对齐任何相位的生产者的位置与三相位时间轴图；《Trace 分析文档》1.5.1 补"Choreographer 收 VSYNC app 相位"交叉引用（1129 → 1153 行）。
* 2026-10-30：新增《Android\_开发知识文档》（通用开发体系，14 章 + dev\_docs/ 分章源文件）：组件与生命周期、进程与 IPC（Binder/AIDL）、Handler 消息机制与同步屏障、View 体系与事件分发、Jetpack 与官方架构指南、Kotlin 协程与 Flow、Compose（重组/副作用/渲染性能）、网络与序列化、存储（SP 缺陷/DataStore/Scoped Storage）、性能索引章、稳定性与测试、构建与发布、安全与权限、版本演进（API 30→37 速查）；版本事实经联网校准（Android 17 = API 37、AGP 9.0、Kotlin 2.x/K2）；与《Android\_通用面试题》69 题构成题/解对照，README 关系图谱新增 A9 节点。
* 2026-11-29：新增《Android\_Camera\_显示链路文档》（图形栈与相机预览显示专题，7 章）：图形栈全景（三方角色/UI 帧与相机帧两条生命线）、核心对象（Surface/SurfaceControl/BufferQueue 状态机/BLASTBufferQueue/fence 图形与相机双视角辨析）、SurfaceFlinger 合成（HWC overlay vs GPU Client/pre-rotation/相机层两种形态）、消费端家族八维对比（SurfaceView/TextureView/SurfaceTexture/ImageReader/录制 Surface/PreviewView）、相机预览两条路径（直通与 GL 中转时序图、时延帧数账、旋转两套解法含 Camera2Demo 实测经验、背压机制链）、7 条坑位清单、dumpsys/trace 定位与优化清单、面试速记 10 条；源码级细节指路《源码链路文档》第 5 章并与其 1.7/4.6、《接口文档》1.8、《性能分析文档》第 4/6 章、《算法集成文档》第 2 章交叉引用；README 关系图谱新增 A10 节点。
* 2026-11-29：新增面试题集《Android\_Camera\_显示链路面试题》（56 题，8 板块：图形栈全景/BufferQueue 与缓冲管理/Fence 与同步/SurfaceFlinger 合成与 VSync/SurfaceView·TextureView 消费端选型/相机预览显示实战/trace 与 dumpsys 定位/综合场景设计，★~★★★ 分级，答案含机制/表格/坑位与逐题文档回溯），面试题集增至 7 份；README 关系图谱新增 Q7 节点并与显示链路文档 A10 互连；《Android\_Camera\_显示链路文档》补配套题集交叉引用与阅读路径。
* 2026-12-05：全仓库事实审校，修正审校发现的错误与笔误（主文档与分章源文件同步，涉及 21 个文档文件）：①《接口文档》1.2/1.4/1.5——Camera Extensions 三个 API（`getCameraExtensionCharacteristics`/`createExtensionSession`/`CameraExtensionSession`）版本 API 33 → API 31（Android 12 引入，官方参考页核对），`CameraOfflineSession`"API 33+" → API 30 并补 `switchToOffline()` 来源与《OfflineSession 文档》交叉引用；②《性能分析文档》7.2.2——`getThermalHeadroom` 返回值语义改正：是对严重节流的接近程度，越接近 1.0 越热、1.0 = SEVERE 阈值（原文"越小越热"方向写反），降级/恢复滞回阈值随之修正（降级 > 0.85、恢复 < 0.75 且持续 60s），性能题 Q40 同步；③题集 5 处与源码对齐（系统题 Q3/Q6、APP 题 Q42/Q45、追问链链 1）——client 优先级 score 即 oom\_adj、数值越小优先级越高（原文"前台分数高"写反），不存在"录制中 ACTIVE 更不易被踢"的规则；CameraServiceWatchdog 仅包裹 flush/close、约 65s 后 abort 整个 cameraserver（原文"只杀 provider"）；④《开发知识文档》1.3/4.3/4.4——`FragmentStateAdapter` 默认即只 RESUME 当前页（`BEHAVIOR_RESUME_ONLY_CURRENT_FRAGMENT` 属于旧的 `FragmentPagerAdapter`），invalidate/requestLayout 须主线程、`postInvalidate` 为线程安全版，滑动冲突交叉引用 Q23 → Q18；通用题 Q19（postInvalidate）、Q28（cached apps freezer 自 Android 11 默认启用、后台 uid 的相机准入）同步；⑤《学习文档》页面数 32 → 31（与 README 一致）；《算法集成文档》4.2 iOS 对照行的 `AVCameraCalibrationData` 改为 Android 标定元数据键（`LENS_INTRINSIC_CALIBRATION`/`LENS_DISTORTION`/`LENS_POSE_TRANSLATION`）；⑥《显示链路文档》5.1 直通时序图补 BLASTBufferQueue 消费者代理环节（onFrameAvailable → setBuffer → transactionCommittedCallback → releaseBufferCallback）；⑦笔误——性能文档 3 处"第《"、交叉引用题号 Q62 → Q66、通用题 Q18 多余空格、接口文档 `_bokeh` 多余下划线；另同步 isp\_docs/00\_intro 的"第 3 章"结构表行（主文档 9-19 扩写后分章副本未更新）。
* 2026-12-05：按“版本能力补齐”清单新增/扩写 6 块内容（主文档与分章源文件同步）：①《接口文档》新增第 6 章“新版本能力速查（API 30→37）”（依据 SDK `api-versions.xml` 的 since 与 AOSP 发布分支逐项核对：变焦比例/离线会话/并发相机、Camera Extensions/旋转裁剪/超高分辨率、折叠态方向、流用途/10 位输出/预览防抖/时间戳基准/手电筒强度、Ultra HDR/自动取景/读出时间戳、会话配置查询/低光增强/闪光强度、混合 AE/CCT/变焦方式/夜景指示等，附能力总表与“不存在的 API”纠错）；②《接口文档》第 2 章扩写 CameraX 1.4→1.7（`SessionConfig`/Feature Group、低光增强、postview/屏幕闪光/RAW、高速录制、Jetpack Extensions、CameraController/Compose 取景器、Camera2Interop V2 与 Kotlin DSL、版本时间线），并修正旧版约 11 处 API 名与用法错误（`OUTPUT_FORMAT_JPEG_R`/`RAW_SENSOR` → `OUTPUT_FORMAT_JPEG_ULTRA_HDR`/`RAW`/`RAW_JPEG`、`PreviewCapabilities.isPreviewStabilizationSupported()` → `isStabilizationSupported()`、`SurfaceRequest` 的 `willProvideSurface`/`isAborted`/`close` → `willNotProvideSurface`、`ImageCaptureException.getCode()` → `getImageCaptureError()`、`ImageInfo.getTag()`、`OutputFileOptions.Builder(MediaStoreOutputOptions)`、`HDR_HLG_10_BIT` → `HLG_10_BIT` 等）；③新增《Android\_Camera\_测试与认证体系文档》（CDD/CTS/CTS Verifier/ITS/VTS/MPC 与保证流组合）；④《ISP/3A 文档》新增第 5 章“画质评测”；⑤新增《Android\_Camera\_多形态与多窗口适配文档》（Android 16/17 强制自适应、折叠态方向映射、多窗口相机资源竞争）；⑥新增《Android\_Camera\_录像链路文档》（Camera→编码→封装/推流）。配套新增两份题集《Android\_Camera\_CameraX面试题》（50 题）与《Android\_Camera\_新特性面试题》（50 题），题集增至 9 份；README 关系图谱/目录/文档表/更新日志同步。
* 2026-12-05：补充《Android\_Camera\_多形态与多窗口适配文档》：新增 2.6 小折叠（翻盖式）与外屏（`DeviceState` 的 `PROPERTY_FOLDABLE_DISPLAY_CONFIGURATION_OUTER_PRIMARY`/`INNER_PRIMARY` 与 `PROPERTY_FEATURE_REAR_DISPLAY` rear display mode、FOLDED 方向、半折叠握持、外屏策略与适配清单）与 3.5 平板适配（Material 3 窗口尺寸类别断点、平板不参与 MPC、两栏/横竖屏/键鼠、外接 USB 相机 `INFO_SUPPORTED_HARDWARE_LEVEL_EXTERNAL`），并同步检查清单、测试矩阵、速记与术语表。
