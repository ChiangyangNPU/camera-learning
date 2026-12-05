# Android Camera 测试与认证体系文档（CDD / CTS / CTS Verifier / ITS / VTS / 媒体性能等级）

> 本文回答"一台 Android 设备的相机要怎么证明自己合格"：从 CDD（兼容性定义）到 CTS（API 自动化）、CTS Verifier（需人工定位的项目）、Camera ITS（图像正确性）、VTS（HAL 接口契约），以及媒体性能等级（MPC）对相机的额外要求；最后把"保证的流组合"这套设备与应用的契约讲清楚。
>
> 整理日期：2026-12-05。事实来源：`source.android.google.cn` 的兼容性/测试页（相机 ITS、ITS 测试、ITS 16/17 版本说明、相机 HAL 测试核对清单、CTS 验证程序、VTS、相机 HAL）、Android 16 CDD（2026-12 抓取）、[性能等级](https://developer.android.google.cn/topic/performance/performance-class) 页、AOSP `CameraDevice.createCaptureSession` javadoc（保证流组合表）。A 层为官方原文可以逐条对应的内容，B 层为工程经验归纳，文中分别标注。

## 文档结构

| 章节 | 内容 |
|---|---|
| 第 1 章 全景 | 六套测试的角色分工、认证链条与执行顺序、失败成本 |
| 第 2 章 CDD 与媒体性能等级 | CDD 的结构与相机条款位置、MPC 31/33/34/35 的相机要求、MPC 35 逐条落地、App 侧如何读取 MPC |
| 第 3 章 CTS | 相机 CTS 的代码位置、覆盖范围、性能测试、外部相机要求、运行与判读 |
| 第 4 章 CTS Verifier 与 Camera ITS | Verifier 的定位与设置、ITS 的环境/配置/运行、场景与测试总表、结果语义、16/17 变更、DNG 噪声模型、失败定位 |
| 第 5 章 VTS | HAL 接口级测试、AIDL 相机 HAL 的 VTS、与 CTS/ITS 的分工、常见失败 |
| 第 6 章 保证的流组合 | 硬件级别与能力位、LEGACY/LIMITED/FULL/LEVEL_3 各级保证、并发/多分辨率/超高分辨率、代码里的查询方式 |
| 第 7 章 上机检查清单 | 从 bring-up 到量产的阶段化清单（目标/判据/常见坑） |
| 第 8 章 速记 | 面试与评审时的高频结论 |
| 附录 | 官方源索引、术语对照、修改记录 |

## 与其它文档的关系

- 机制与术语（HAL3、请求模型、3A、流组合概念）→《Android_Camera_学习文档》第 1~4 章；
- 接口与 Key（`CameraCharacteristics` 能力位、`MandatoryStreamCombination`、`SessionConfiguration`）→《Android_Camera_接口文档》第 1、5、6 章；
- 性能与热（MPC 之下的功耗/帧率预算、ADPF、thermal）→《Android_Camera_性能分析文档》第 7 章；
- OfflineSession 的"离线期间保证流组合"→《Android_Camera_OfflineSession文档》6.5。

## 建议阅读路径

- **应用/框架开发**：1 → 2.3（MPC 分级）→ 6（保证流组合）→ 8；
- **HAL / 驱动 / OEM 测试**：1 → 3 → 4 → 5 → 7；
- **相机质量/认证工程师**：2 → 4 → 6 → 7。

---

# 第 1 章 全景：一套相机要过哪些门

## 1.1 六套测试的角色分工

| 名称 | 全称 | 测什么 | 谁来跑 | 判据形态 |
|---|---|---|---|---|
| **CDD** | Compatibility Definition Document | 定义"什么算兼容"（含相机与性能等级要求） | 不执行，是标准 | 条款（如 `[7.5/H-1-*]`） |
| **CTS** | Compatibility Test Suite | 自动化验证 Android API 行为与权限 | 主机 + 设备（Tradefed） | 测试用例 PASS/FAIL |
| **CTS Verifier** | CTS Verifier | 需要**人工操作或特定摆放**才能测的项目（相机、音频、触摸、传感器等） | 人工 | 测试项交互式通过 |
| **ITS** | Camera Image Test Suite | 相机**图像正确性**（画质、3A、几何、元数据） | 主机 Python + 固定装置 | PASS/FAIL/FAIL*/SKIP（见 4.5） |
| **VTS** | Vendor Test Suite | **HAL 接口契约**（含相机 AIDL/HIDL HAL） | 主机 + 设备 | GTest 用例 PASS/FAIL |
| **MPC** | Media Performance Class | 超出基线的一组媒体/相机**性能门槛** | 由 CTS/专项测试验证 | 设备上报的整数值 |

官方对相机测试的定位（A 层，相机 HAL 测试核对清单页）：

- **VTS**：直接测试相机 HAL 接口；
- **CTS**：一套自动运行的标准 Android 测试，验证设备兼容性；
- **ITS**：一套手动运行的测试，验证图像正确性；
- 另有**手动 TestingCam / TestingCam2** 检查（PDK 的 `pdk/apps/TestingCamera/`、`pdk/apps/TestingCamera2/`）。

## 1.2 认证链条与执行顺序

```mermaid
flowchart LR
    A[bring-up<br/>HAL 静态元数据/请求流] --> B[VTS<br/>HAL 接口契约]
    B --> C[CTS<br/>API 行为/权限/性能]
    C --> D[CTS Verifier<br/>人工项]
    D --> E[Camera ITS<br/>图像正确性]
    E --> F[GTS / MPC 申报<br/>Google 服务与性能等级]
```

官方建议的**先后顺序与止损逻辑**（A 层，相机 HAL 测试核对清单页）：按"VTS → CTS → ITS"的顺序执行；如果设备连原生测试都过不了，肯定过不了 CTS；CTS 不过就没必要继续 ITS。**先解决前一组测试发现的问题，再进行下一组**。

## 1.3 为什么顺序不能反

- VTS 失败通常是 HAL 接口契约问题（方法没实现、元数据缺失/越界）——这类问题会让 CTS 大面积失败，先跑 ITS 只会把接口 bug 误判成"画质问题"；
- CTS 失败是框架/API 行为问题（权限、回调、状态机）——ITS 依赖相机正常出图，框架问题会让 ITS 的失败原因失真；
- ITS 失败才是"图像本身"的问题（曝光、白平衡、几何、噪声、方向）——到这一步再调 3A/ISP 才有意义。

B 层经验：把每类测试的失败样本都留档（日志 + 图片 + 元数据 dump），很多"ITS 失败"最后能回溯到 VTS/CTS 阶段就存在的元数据错误。

---

# 第 2 章 CDD 与媒体性能等级

## 2.1 CDD 的结构与相机条款位置

> 来源：[Android 16 CDD](https://source.android.google.cn/docs/compatibility/16/android-16-cdd)（2026-12 抓取）

相机相关要求分散在 CDD 的几处（A 层）：

| 位置 | 内容 |
|---|---|
| **2.2.7 手持设备媒体性能等级** | 按设备声明的 `MEDIA_PERFORMANCE_CLASS` 分层引用要求：2.2.7.1 媒体、**2.2.7.2 相机**、2.2.7.3 硬件、2.2.7.4 性能、2.2.7.5 图形 |
| **7.5 相机** | 通用相机条款（分辨率、能力位、延迟等） |
| **7.11 媒体性能等级** | MPC 的语义（见 2.2） |

## 2.2 MPC 的语义（A 层）

> 来源：CDD 16 第 7.11 节、[性能等级](https://developer.android.google.cn/topic/performance/performance-class)

- MPC 从 **Android 11（API 30，R）** 开始按版本定义；值可通过 `Build.VERSION_CODES.MEDIA_PERFORMANCE_CLASS`（即 `Build.MEDIA_PERFORMANCE_CLASS`）读取；
- **特殊值 0 表示未定义**（设备不必遵循任何 MPC 要求）；
- 非零值必须满足：至少是 R 的一个值；必须是手持设备；必须满足 2.2.7 的所有相关要求；
- **向前兼容**：设备升级 Android 版本后可以继续上报原来的等级（例如原本 MPC 33 的设备升到 Android 14 后仍可报 33）；
- 没有 **MPC 32** 的定义（官方页明确注明）。

## 2.3 各代 MPC 的相机要求（A 层，性能等级页）

| 等级 | 引入版本 | 相机相关要求（官方页列举） |
|---|---|---|
| MPC 31 | Android 12 | 分辨率与帧速率、启动和拍摄延迟、FULL 或更高级别的硬件、实时时间戳来源、RAW 功能 |
| MPC 33 | Android 13 | 预览防抖、慢镜头录制、超广角摄像头的最小缩放比率、并发摄像头、逻辑多摄像头、数据流用例（Stream Use Case） |
| MPC 34 | Android 14 | 夜间模式扩展、支持 HDR 的主摄像头、人脸检测取景模式（官方页译名） |
| MPC 35 | Android 15 | 在 MPC 34 基础上提高要求，并新增：JPEG_R、预览防抖（与视频组合的要求）、HDR 编辑/解码/动态配色等媒体项 |

## 2.4 MPC 35 的相机条款逐条看（A 层，CDD 16 §2.2.7.2）

设备若让 `MEDIA_PERFORMANCE_CLASS` 返回 `V`（VANILLA_ICE_CREAM，即 35），必须满足（条款号照抄 CDD 16）：

| 条款 | 要求 |
|---|---|
| `[7.5/H-1-1]` | 主后摄 ≥ **1200 万像素**，支持 **4K@30、1080p@60、720p@60** 录像（主后摄 = ID 最小的后置相机） |
| `[7.5/H-1-2]` | 主前摄 ≥ **600 万像素**，支持 1080p@30 录像（主前摄 = ID 最小的前置相机） |
| `[7.5/H-1-3]` | 硬件级别：主后摄 **FULL 或更优**，主前摄 **LIMITED 或更优** |
| `[7.5/H-1-4]` | 两颗主摄都提供 `SENSOR_INFO_TIMESTAMP_SOURCE_REALTIME` |
| `[7.5/H-1-5]` | 1080p 的 **JPEG 拍摄延迟 < 1000ms**（测量条件：ITS 照明 3000K 下的 CTS 相机性能测试） |
| `[7.5/H-1-6]` | **启动延迟（打开相机 → 首帧预览）< 500ms**（同上测量条件） |
| `[7.5/H-1-8]` | 主后摄支持 `REQUEST_AVAILABLE_CAPABILITIES_RAW` 与 `RAW_SENSOR` |
| `[7.5/H-1-9]` | 主后摄支持 **720p/1080p@240fps** |
| `[7.5/H-1-10]` | 若有同向超广角 RGB 相机，主摄的最小 `ZOOM_RATIO` 必须 **< 1.0** |
| `[7.5/H-1-11]` | 主摄支持**前后并发流式传输** |
| `[7.5/H-1-12]` | 主后摄支持 `CONTROL_VIDEO_STABILIZATION_MODE_PREVIEW_STABILIZATION` |
| `[7.5/H-1-13]` | 若有多颗后置 RGB 相机，主后摄支持 `LOGICAL_MULTI_CAMERA` |
| `[7.5/H-1-14]` | 主前/主后摄都支持 `STREAM_USE_CASE` |
| `[7.5/H-1-15]` | 主摄通过 CameraX 与 Camera2 扩展支持**夜间模式** |
| `[7.5/H-1-16]` | 主摄支持 `DYNAMIC_RANGE_TEN_BIT`（10 位输出） |
| `[7.5/H-1-17]` | 主摄支持人脸检测（`STATISTICS_FACE_DETECT_MODE_SIMPLE` 或 `FULL`）与 `SCENE_MODE_FACE_PRIORITY` |
| `[7.5/H-1-18]` | 主前/主后摄支持 **`JPEG_R`**（Ultra HDR） |
| `[7.5/H-1-19]` | 在"最大尺寸 16:9 JPEG 预览 + 1080p HLG10 录像"组合下支持预览防抖；主后摄在"最大尺寸 16:9 JPEG + 预览 + 720p HLG10 录像"组合下支持预览防抖 |
| `[7.5/H-1-20]` | 原生相机应用默认对主前/主后摄输出 **JPEG_R** |

这组条款和本仓库其它文档的对应关系：预览防抖 → 接口文档 6.6.3、学习文档 5.6；10 位输出 → 6.6.2、5.1；JPEG_R → 6.7.3；流用途 → 6.6.1；夜间扩展 → 5.4；并发 → 5.3。

## 2.5 App 侧如何读取 MPC（A 层）

> 来源：[性能等级](https://developer.android.google.cn/topic/performance/performance-class)

- 依赖：`androidx.core:core-performance`（设备自报）与 `androidx.core:core-performance-play-services`（经 Google Play 服务）；
- 一次性创建 `PlayServicesDevicePerformance`（`Application.onCreate`），读取 `mediaPerformanceClass`；
- 典型分档：`>= V`（35）、`== U`（34）、否则（33/31/30/未定义）；
- 用途：按等级开关 4K60、10-bit、Ultra HDR、扩展等特性——但**仍要用 characteristics 做最终判断**，MPC 只是"整机门槛"的声明。

B 层提醒：MPC 是"设备级上限声明"，不是"每个相机都满足"。例如主后摄满足 4K60 不代表前摄可以；CameraX 的 `CameraInfo` 查询仍不可省。

---

# 第 3 章 CTS：自动化的 API 兼容性测试

> 来源：[相机 HAL 测试核对清单](https://source.android.google.cn/docs/compatibility/cts/camera-hal)（含 CTS 与 ITS 的定位）

## 3.1 相机 CTS 在哪里

A 层（相机 HAL 测试核对清单页）：

| 测试 | 代码位置 |
|---|---|
| Camera1 API | `cts/tests/tests/hardware/src/android/hardware/cts/CameraTest.java`、`CameraGLTest.java`、`Camera_SizeTest.java`、`cts/tests/tests/permission/src/android/permission/cts/CameraPermissionTest.java` |
| Camera2 API | `cts/tests/tests/hardware/src/android/hardware/camera2/cts/*`、`cts/tests/tests/permission/src/android/permission/cts/Camera2PermissionTest.java` |
| CTS Verifier 相机项 | `cts/apps/CtsVerifier/src/com/android/cts/verifier/camera/*` |
| ITS | `cts/apps/CameraITS`（每个测试在 `tests/scene#` 子目录） |

## 3.2 CTS 覆盖什么、不覆盖什么

- **覆盖**：API 行为与状态机（打开/配置/请求/结果）、权限、回调顺序、能力位与静态元数据的一致性、部分延迟指标；外部相机设备**必须插入**（如 Logitech C920、Microsoft LifeCam HD-3000），否则相关测试自动失败（A 层）。
- **不覆盖**：图像"好不好"（曝光准不准、白平衡偏不偏、锐度够不够）→ 交给 ITS；HAL 接口契约 → 交给 VTS。

## 3.3 CTS 相机性能测试

CDD 的延迟条款（2.4 的 `[7.5/H-1-5]`、`[7.5/H-1-6]`）指明"根据 **CTS 摄像头性能测试**在 ITS 照明条件（3000K）下测量"：
- **启动延迟**：从打开相机到第一帧预览 < 500ms；
- **JPEG 拍摄延迟**（1080p）< 1000ms。

这类指标既受 HAL 出图速度影响，也受框架/应用侧配置影响；排查时先看 `dumpsys media.camera` 的静态能力与 `adb shell dumpsys media.camera` 的会话状态，再对照 trace（→《性能分析文档》第 3~6 章）。

## 3.4 运行与判读

- CTS 由 Tradefed 驱动，主机侧执行、设备侧跑用例；外部相机要插好；结果以测试用例为粒度（PASS/FAIL）；
- 相机 CTS 用例名通常带 `android.hardware.camera2.cts.*`，可按模块单跑（如 `run cts -m CtsCameraTestCases`）；
- 失败分三类（B 层）：HAL 元数据错误（能力声明与实际不符）、框架行为错误（回调/状态机）、设备资源/时序问题（超时、相机被占用）。前两类会连带拖垮 ITS，必须先修。

---

# 第 4 章 CTS Verifier 与 Camera ITS

## 4.1 CTS Verifier 的定位与相机设置

> 来源：[使用 CTS 验证程序](https://source.android.google.cn/docs/compatibility/cts/verifier)

CTS Verifier 是 CTS 的补充：CTS 测可自动化的 API 与功能，Verifier 测**需要手动输入或特定摆放**才能测的项目（音频质量、触摸屏、加速度计、相机等）（A 层）。

相机相关要点：
- 运行前：DUT 已通过 CTS；Linux 主机 + USB 2.0 端口；
- 安装与 DUT 版本匹配的 `CtsVerifier.apk`，安装前执行 `adb shell settings put global hidden_api_policy 1`（允许访问非 SDK 接口）；
- **相机视野范围校准**（Verifier 的 Camera FOV 项）：打印 `calibration-pattern.pdf`（11×17 英寸或 A3），测量两条实线间距（约 38cm）并输入到目标距离（约 100cm），用叠加竖线对齐判断报告值是否准确，误差应在 **±2 度**以内；对每个支持的分辨率都做一遍（A 层）。

## 4.2 Camera ITS 是什么

> 来源：[相机 ITS](https://source.android.google.cn/docs/compatibility/cts/camera-its)

A 层定义：**相机图像测试套件（ITS）是一个框架，用于对 Android 相机生成的图像运行测试**。每项测试的目标是：以特定方式配置相机、拍一张或多张照片、检查照片中是否包含预期的图像数据。很多测试要求相机对准特定图表或以特定强度照明。

- 位置：CTS 验证程序自动化测试框架中的 `cts/apps/CameraITS`；
- **设备必须通过 ITS 测试，这些测试与相机框架（作为 CTS 的一部分）为第三方应用通告的受支持功能相对应**——即"声明了什么能力，就要过对应的 ITS 项"；
- ITS 是 CTS Verifier 的子测试：**要先启动 CTS Verifier 与 ITS 子测试，再运行 Python 脚本**（两者需要通信）（A 层）。

## 4.3 环境、配置与运行

### 4.3.1 三件套与软件（A 层）

| 项 | 要求 |
|---|---|
| DUT | USB 连接主机；adb 授权；安装 `CtsVerifier.apk`（`adb install -r -g`） |
| 主机 | Linux 台式机/笔记本；Android SDK platform-tools（adb 在 PATH）；Python（建议用与版本匹配的发行版）；Android 12+ 需 Mobly（`pip install mobly`） |
| 场景 | 推荐**相机盒装 ITS**（Camera ITS-in-a-box）：自动完成照明、居中与换图；**相机扩展测试必须用盒装 ITS** |

环境初始化：`cd CameraITS && source build/envsetup.sh`（检查 Python、设置 `PYTHONPATH`、跑 `utils/*.py` 单测）；无报错即可运行。

Python 与包版本按 Android 版本固定（A 层，ITS 版本说明）：

| 版本 | Python | 关键包 |
|---|---|---|
| Android 16 | 3.10.13 | OpenCV 4.10.0、NumPy 2.2.5、Matplotlib 3.8.4、SciPy 1.13.1、PySerial 3.5、Pillow 10.3.0、PyYAML 6.0.1、Mobly 1.12.2、FFmpeg 7.0.2；新增 Protobuf 5.28.0、pyudev 0.24.3 |
| Android 17 | 3.14（venv） | opencv-python 5.0.0.*、NumPy 2.5.3、Mobly 1.13.1、scikit-image 0.26.0、SciPy 1.18.1、Pillow 12.3、FFmpeg 7.0.2 等（完整清单见官方版本说明） |

### 4.3.2 场景的物理要求（A 层）

- DUT 固定在三脚架上，测试期间不移动；每次对准正确场景（脚本会提示换场景）；
- 光源稳定无闪烁——**不要用荧光灯**；
- 屏幕方向要保证"拍出来的图不旋转"（官方建议用 scene2 的人脸场景检查：多数手机横屏放置，后摄逆时针、前摄顺时针旋转）。

### 4.3.3 `config.yml` 与运行命令（A 层）

测试床名称决定用途：含 **`TABLET`**（平板场景）、**`SENSOR_FUSION`**（传感器融合盒）、**`MANUAL`**（手动，Android 14 起除 `scene_extensions` 外都支持）。

```yaml
TestBeds:
  - Name: TEST_BED_TABLET_SCENES
    Controllers:
      AndroidDevice:
        - serial: 8A9X0NS5Z
          label: dut
        - serial: 5B16001229
          label: tablet
    TestParams:
      brightness: 192
      chart_distance: 22.0
      debug_mode: "False"
      lighting_cntl: arduino      # 或 None
      lighting_ch: 1
      camera: 0
      foldable_device: "False"
      scene: ""                   # 留空 = 跑所有场景
```

```bash
python tools/run_all_tests.py                 # 按 config.yml 跑
python tools/run_all_tests.py camera=1        # 覆盖相机
python tools/run_all_tests.py scenes=2,1,0    # 覆盖场景
python tools/run_all_tests.py scenes=sensor_fusion
```

- **并行测试**（Android 14+）：多个装置同时跑（不同 `testbed_index`），结果汇总到参考 DUT 的 Verifier 会话；**必须用 Arduino 照明**（非手动）——命令：
  ```bash
  for i in 0 1 2; do python3 tools/run_all_tests.py testbed_index=$i num_testbeds=3 & done; wait
  ```
- 传感器融合：Android 13+ 只支持 Arduino 控制器（Android 12 支持 Arduino/Canakit），参数 `fps: 30`、`img_size: 640,480`、`test_length: 7`、`chart_distance: 25`。

## 4.4 场景与测试总表

> 来源：[相机 ITS 测试](https://source.android.google.cn/docs/compatibility/cts/camera-its-tests)（场景描述与测试名摘自该页）

| 场景 | 布置 | 主要验证 |
|---|---|---|
| scene0 | 无需特定场景（陀螺仪/振动测试需静止） | 抖动、测试图案、Tonemap 曲线（RAW/YUV） |
| scene1（1_1/1_2/1_3） | 灰卡覆盖视场中心 30% | 3A 收敛、自动 vs 手动、LSC、曝光/增益、色调等（测试最多的一组，50+ 项） |
| scene2_a~g | 人脸场景（不同肤色/背景/服装；a 为三张人脸，f 为白背景三人脸等） | 人脸检测（`test_num_faces`、`test_preview_num_faces`）、重处理、连续拍照 |
| scene3 | ISO12233 图卡（17 起用 ArUco 标记做检测） | 边缘增强、翻转镜像、IMU 漂移、横竖屏切换、镜头移动报告 |
| scene4 | 黑圆点网格（方形背景） | 几何/对齐类测试（可用 `check_alignment.py` 检查对齐） |
| scene5 | 镜头前加漫射器，对约 2000 lux 均匀光源 | 镜头阴影（LSC）等 |
| scene6 | 小圆点网格（17 起换 ArUco 网格） | 变焦（`test_zoom`、`test_preview_zoom`） |
| scene7 | 四象限彩块 + 斜边锐度图 + ArUco | 多摄切换（`test_multi_camera_switch`） |
| scene8 | 四区域人像（不同曝光/蓝黄叠加）+ ArUco | AE/AWB 区域（`test_ae_awb_regions`） |
| scene9 | 数千随机圆点 | JPEG 高熵压缩（`test_jpeg_high_entropy`） |
| scene_video | 四色圆点按不同帧率来回移动 | 视频录制相关 |
| scene_extensions | 相机扩展（HDR/夜景/美颜等）；**必须盒装 ITS**，且防漏光（可用防水布遮盖） | 扩展模式图像正确性 |
| scene_flash | 传感器融合盒内的黑暗场景 | 闪光灯（`test_auto_flash` 等；17 起在 Gen2 装置也可跑） |
| sensor_fusion | 棋盘格 + ArUco（17"×17" / 43×43cm 打印），手机按指定方向移动 | 陀螺仪/旋转矢量、镜头内参、预览/视频防抖 |
| feature_combination | 同传感器融合的棋盘格 | 多项相机功能同时开启时的正确性 |
| scene_ip（16+） | 默认相机应用 vs Jetpack 相机应用（JCA） | 两应用图像一致性 |
| scene_tele（16+） | 复用 scene6/7，针对长焦优化距离 | 广角→长焦切换（变焦/预览/多摄） |
| wide_gamut（17+） | 广色域平板场景 | P3 输出（`test_display_p3`：ICC 配置与 sRGB 外颜色占比） |
| gen2_chart（17+） | 纸质 Gen2 图表（替代平板） | Tonemap 序列等（`test_tonemap_sequence`） |

## 4.5 结果语义与判读（A 层）

运行时日志会给出每项的 **PASS / FAIL / FAIL\* / SKIP**：

| 状态 | 含义 |
|---|---|
| PASS | 通过 |
| FAIL | 失败（强制项，必须修） |
| FAIL\* | 失败，但该测试**尚未强制执行**，上报 CtsVerifier 时按 PASS 计 |
| SKIP | 通过——因为设备**没有声明**被测试的底层能力（例：不支持 DNG 就跳过 DNG 捕获测试并按 PASS 计） |

- 设备必须通过每个场景文件夹中的**所有强制性测试**（A 层）；
- 跑完在 Verifier 里点绿色对勾确认，Verifier 菜单中的"相机 ITS 测试"条目变绿才算通过；
- **Android 17 新增 `PASS*`**：用于标记"勉强通过"的测试（检测擦边值），便于提前发现回归（A 层）；
- **Android 17 新增汇总提交流程**：用新版 Verifier APK 把多台设备/多次运行的报告汇总成一个提交，用于 build 审批；同一 build 指纹的设备可并行测多个场景、无需重复跑已通过项（A 层）。

## 4.6 Android 16 / 17 的 ITS 变化（A 层）

| 版本 | 新增场景 | 新测试（节选） | 其它 |
|---|---|---|---|
| Android 16 | scene1_3、scene6（ArUco 网格）、scene_ip、scene_tele | `test_exposure_time_priority`、`test_sensitivity_priority`（对应 16 的混合 AE）、`test_exposure_keys_consistent`、`test_preview_num_faces`（scene2_b/d/f/g）、`test_night_mode_indicator`（scene_flash）、`test_default_jca_ip`、`test_zoom_tele`/`test_preview_zoom_tele`/`test_multi_camera_switch_tele`、`test_video_stabilization_jca` | 重构：`test_ev_compensation` 合并 basic+advanced；`test_imu_drift` 延长以覆盖高温；`test_zoom` 在转到长焦时停止；`test_preview_stabilization` 覆盖 0.9x/1.1x。废弃：scene2_b/f 的 `test_num_faces` |
| Android 17 | gen2_chart、wide_gamut；scene3 改用 ArUco；scene_flash 可在 Gen2 装置跑 | `test_tonemap_sequence`（gen2_chart）、`test_jca_jpegr_ip`（JPEG_R JCA 预览 vs 拍摄的白平衡差）、`test_display_p3` | **测试拆成两个 Verifier activity**：Camera ITS Test（gen2_chart、scene0~9、scene_flash、scene_hdr、scene_ip、scene_low_light、scene_video、wide_gamut）与 Camera ITS Sensor Fusion Rig Test（feature_combination、sensor_fusion）；新增 PASS*；Gen2 装置迁移（scene7 多摄切换、scene_flash 全部、sensor_fusion 全部）；`chart_scaling` 参数；平板白名单新增 Samsung Galaxy Tab S10 FE；废弃 `test_video_stabilization`（改用 `_jca`） |

## 4.7 DNG 噪声模型（A 层）

- 若设备声明支持 RAW 或 DNG，**必须在每张照片的结果元数据中提供噪声模型**，并嵌入到每个摄像头（前/后）的 HAL 中；
- 生成：在 `tools/` 目录跑 `dng_noise_model.py`，输出 C 代码段，粘进相机 HAL（每个摄像头单独生成）；
- 验证：`tests/scene1_1/test_dng_noise_model.py` 通过校验镜头曝光与增益对应的噪声值是否正确来验证。

## 4.8 ITS 失败定位方法（B 层）

1. **先排除装置问题**：光照是否稳定（无荧光灯闪烁）、图表是否平整/对齐（`check_alignment.py`）、DUT 是否移动、场景是否按提示更换、屏幕方向是否使图像不旋转；
2. **再看是否"能力声明与实现不一致"**：SKIP 说明没声明能力；声明了却 FAIL，多半是 HAL 实现与元数据不符（这往往在 VTS/CTS 阶段就该发现）；
3. **分类看指标**：曝光/增益类失败 → 3A/传感器；颜色类失败 → AWB/LSC/色彩空间；几何类失败 → 镜头/标定/方向；噪声类失败 → 噪声模型/去噪参数；
4. **留档**：每项失败保留原图 + 对应 `TotalCaptureResult`（`dumpsys media.camera` 或测试输出的 metadata），便于与 HAL 团队对齐。

---

# 第 5 章 VTS：HAL 接口级测试

> 来源：[供应商测试套件 (VTS) 和基础架构](https://source.android.google.cn/docs/core/tests/vts)、[相机 HAL](https://source.android.google.cn/docs/core/camera/camera3)

## 5.1 VTS 的定位

A 层：VTS 针对 **Kernel 与 HAL** 提供全面测试，在桌面设备上运行、直接在连接的设备或模拟器上执行测试用例；使用 Tradefed 管理执行（支持分片与失败重试）。测试类型：

- **GTest 式**（大多数）：C++ 写在设备上跑，检查 HAL 实现；典型 VTS GTest 会遍历给定接口的每个实例并跑所有用例；
- **Linux 内核测试**：Kselftest（23 项纳入 VTS，ARM 可跑）、LTP；
- **JUnit 式**：少量主机驱动测试；
- **Python3 独立测试**：如 `vts_treble_sys_prop_test`（官方不推荐新写 Python 测试）。

## 5.2 相机 VTS 测什么

A 层（相机 HAL 页）：

- 从 **Android 13** 起相机 HAL 使用 **AIDL**（HIDL 仍支持，但 13+ 新增的相机特性只能通过 AIDL 接口使用）；
- AIDL 规范位置：`hardware/interfaces/camera/provider/aidl/`、`device/aidl/`、`metadata/aidl/`、`common/aidl/`；参考实现：`hardware/google/camera/common/hal/aidl_service/`；
- 验证：**确保设备通过所有 CTS 与 VTS 测试**；Android 13 引入 AIDL VTS 测试 **`VtsAidlHalCameraProvider_TargetTest.cpp`**。

相机 VTS 主要验证的契约（B 层归纳，对应 AIDL 定义）：

| 契约 | 典型失败表现 |
|---|---|
| provider/device/session 生命周期方法齐全且按序回调 | 打开失败、close 后仍回调、session 泄漏 |
| 静态元数据完整性与取值合法（枚举越界、必填缺失） | CTS 能力位测试连带失败、ITS SKIP/FAIL 混乱 |
| `configureStreams` 对声明组合的支持（含 mandatory 组合） | 建会话失败、`UnsupportedOperationException` |
| 请求/结果节奏、错误码、flush | 超时、`ERROR_CAMERA_DEVICE`、断流 |
| AIDL 版本化接口（`configureStreamsV2`、`getSessionCharacteristics` 等） | 新特性不可用 |

## 5.3 与 CTS/ITS 的分工

| 层次 | 测试 | 失败意味着 |
|---|---|---|
| HAL 接口契约 | VTS | HAL 实现不符合 AIDL 定义 |
| 框架/API 行为 | CTS | 设备对应用暴露的 Camera2 语义不对 |
| 图像正确性 | ITS | 出图质量/几何/元数据不符合预期 |

---

# 第 6 章 保证的流组合（guaranteed stream combinations）

> 来源：AOSP `CameraDevice.createCaptureSession` javadoc（`frameworks/base/core/java/android/hardware/camera2/CameraDevice.java`）

## 6.1 为什么需要"保证组合"

应用建会话时提出的流组合千差万别，HAL 不可能全都支持。Camera2 的做法是：按**硬件级别**（`INFO_SUPPORTED_HARDWARE_LEVEL`）与**能力位**（`REQUEST_AVAILABLE_CAPABILITIES`）定义一组**最低保证**——只要设备声明了该级别/能力，就必须支持表里的组合；应用只要选用表内组合，就能保证建会话成功。

## 6.2 硬件级别与相关能力位

| 硬件级别 | 含义（A 层语义） |
|---|---|
| `LEGACY` | 仅保证最基础的组合（≤3 个输出） |
| `LIMITED` | 在 LEGACY 之上增加录像/视频快照等组合 |
| `FULL` | 在 LIMITED 之上增加"最大尺寸"类组合（硬件 FULL 还包含 BURST 能力） |
| `LEVEL_3` | 在 FULL + RAW 之上增加 4 输出组合（如 PRIV+PRIV+YUV MAX+RAW MAX） |
| `EXTERNAL` | 外接相机（USB）单独一类，能力通常较弱 |

相关能力位：`RAW`、`BURST_CAPTURE`、`ULTRA_HIGH_RESOLUTION_SENSOR`、`MONOCHROME`、`LOGICAL_MULTI_CAMERA`、`CONSTRAINED_HIGH_SPEED_VIDEO`、`OFFLINE_PROCESSING`、`STREAM_USE_CASE`、`DYNAMIC_RANGE_TEN_BIT` 等（各自还有专门的保证组合 Key，如 `SCALER_MANDATORY_CONCURRENT_STREAM_COMBINATIONS`、`SCALER_MANDATORY_TEN_BIT_OUTPUT_STREAM_COMBINATIONS`）。

## 6.3 各级保证组合摘要

下表把 javadoc 的表压缩成"代表组合"（`PREVIEW`/`RECORD`/`MAXIMUM` 为尺寸档；`PRIV`/`YUV`/`JPEG`/`RAW` 为格式）：

| 级别 | 保证的组合（摘要） |
|---|---|
| **LEGACY** | PRIV MAX；JPEG MAX；YUV MAX；PRIV PREVIEW+JPEG MAX；YUV PREVIEW+JPEG MAX；PRIV PREVIEW+PRIV PREVIEW（标准录像）；PRIV PREVIEW+YUV PREVIEW；PRIV PREVIEW+YUV PREVIEW+JPEG MAX |
| **LIMITED** 追加 | PRIV PREVIEW+PRIV RECORD（高分辨率录像）；PRIV PREVIEW+YUV RECORD；YUV PREVIEW+YUV RECORD；PRIV PREVIEW+PRIV RECORD+JPEG RECORD（录像+视频快照）；PRIV PREVIEW+YUV RECORD+JPEG RECORD；YUV PREVIEW+YUV PREVIEW+JPEG MAX |
| **FULL** 追加 | PRIV PREVIEW+PRIV MAX（最大分辨率 GPU 处理）；PRIV PREVIEW+YUV MAX；YUV PREVIEW+YUV MAX；PRIV PREVIEW+PRIV PREVIEW+JPEG MAX（录像+最大尺寸快照）；YUV 640x480+PRIV PREVIEW+YUV MAX；YUV 640x480+YUV PREVIEW+YUV MAX |
| **RAW 能力** 追加 | RAW MAX（无预览 DNG）；PRIV PREVIEW+RAW MAX；YUV PREVIEW+RAW MAX；PRIV PREVIEW+PRIV PREVIEW+RAW MAX；PRIV PREVIEW+YUV PREVIEW+RAW MAX；YUV PREVIEW+YUV PREVIEW+RAW MAX；PRIV PREVIEW+JPEG MAX+RAW MAX；YUV PREVIEW+JPEG MAX+RAW MAX（FULL 与 LIMITED 都适用） |
| **BURST 能力**（LIMITED 才有意义） | PRIV PREVIEW+PRIV MAX；PRIV PREVIEW+YUV MAX；YUV PREVIEW+YUV MAX |
| **LEVEL_3** 追加 | PRIV PREVIEW+PRIV 640x480+YUV MAX+RAW MAX；PRIV PREVIEW+PRIV 640x480+JPEG MAX+RAW MAX |

## 6.4 特殊能力与替换规则（A 层）

- **并发流**（`getConcurrentCameraIds()` 的 BACKWARD_COMPATIBLE 设备）：单流 YUV/PRIV/JPEG `s1440p`；`s720p` + JPEG `s1440p`；`s720p` + `s1440p`。非向后兼容设备在并发时只保证单条 `DEPTH16` `sVGA` 流。其中 `sVGA/s720p/s1440p` 取"该格式最大分辨率与 640×480/720p/1440p 的较小者"；
- **多分辨率**：支持多分辨率输出的格式，可在上述所有保证组合中用 `MultiResolutionImageReader` 替换对应 `MAXIMUM` 流（`MULTI_RES`）；
- **超高分辨率传感器**：额外保证 `MAX_RES` 流的组合（如 `YUV/JPEG/RAW MAX_RES MAX` + `PRIV/YUV DEFAULT PREVIEW`），但同一请求不能混用两张流配置表都未列出的输出；
- **HEIC**：支持 HEIC 的设备可在所有保证组合中用 HEIC 替换 JPEG；**不能同时输出 JPEG 与 HEIC**；
- **单色（MONOCHROME）**：可用 `Y8` 替换 YUV 流。

## 6.5 在代码里查询

| 方式 | 说明 |
|---|---|
| `CameraCharacteristics.SCALER_MANDATORY_STREAM_COMBINATIONS`（API 29） | 返回 `MandatoryStreamCombination[]`：设备按硬件级别/能力位**保证**的组合列表。逐项看 `MandatoryStreamInformation`（格式、尺寸、`isMaximumSize()`、`isUltraHighResolution()`） |
| 各专项保证组合 Key | `SCALER_MANDATORY_CONCURRENT_STREAM_COMBINATIONS`（并发）、`SCALER_MANDATORY_MAXIMUM_RESOLUTION_STREAM_COMBINATIONS`（最大分辨率）、`SCALER_MANDATORY_TEN_BIT_OUTPUT_STREAM_COMBINATIONS`（10 位）、`SCALER_MANDATORY_PREVIEW_STABILIZATION_OUTPUT_STREAM_COMBINATIONS`（预览防抖）、`SCALER_MANDATORY_USE_CASE_STREAM_COMBINATIONS`（流用途） |
| `CameraDevice.isSessionConfigurationSupported(SessionConfiguration)` | 运行时校验一份具体会话配置（需已打开相机） |
| `CameraManager.getCameraDeviceSetup(id).isSessionConfigurationSupported(...)`（API 35+） | **不打开相机**就能校验（见接口文档 6.8.1） |
| `CameraX` | `CameraInfo.isSessionConfigSupported()` / `SessionConfig` 功能组（见接口文档 2.8.2） |

## 6.6 设计启示（B 层）

1. **优先选保证组合**：应用/算法选流时，先用 `MandatoryStreamCombination` 对照；超出保证范围要准备降级路径；
2. **别把"能配出来"当"保证支持"**：`StreamConfigurationMap.getOutputSizes()` 给出的尺寸不等于任意组合都成立，组合维度要看保证表；
3. **能力位与组合表配套**：10-bit、流用途、预览防抖、离线会话都有各自的 mandatory 组合 Key，逐项查询；
4. **多摄/折叠屏**：跨物理相机的输出用 `MultiResolutionImageReader`，不要假设尺寸一致。

---

# 第 7 章 上机检查清单（B 层）

| 阶段 | 目标 | 判据 / 命令 | 常见坑 |
|---|---|---|---|
| 1. bring-up | HAL 能出图、静态元数据完整 | `adb shell dumpsys media.camera` 看能力与 Key；抓一张 JPEG/YUV | 元数据缺 Key → 后续 CTS/ITS 连锁失败 |
| 2. VTS | HAL 接口契约 | `vts-tradefed run commandAndExit vts -m VtsAidlHalCameraProvider_TargetTest`（AIDL，13+） | 生命周期回调顺序、flush、版本化接口 |
| 3. CTS | API 行为/权限/延迟 | `run cts -m CtsCameraTestCases`（含 Camera1/Camera2 用例）；外部相机插好 | 能力声明与实际不符；外部相机缺失导致自动失败 |
| 4. CTS Verifier | 人工项（含相机 FOV 校准） | 安装 `CtsVerifier.apk`；`hidden_api_policy=1`；逐项操作 | FOV 校准误差 > ±2°；屏幕方向/导航模式不对 |
| 5. Camera ITS | 图像正确性 | 盒装 ITS + `config.yml` + `python tools/run_all_tests.py`；先启动 Verifier 的 ITS 子测试 | 光照闪烁、图表不平/不对齐、场景未换、DNG 噪声模型缺失 |
| 6. MPC 申报 | 性能等级 | 对照 CDD 2.2.7 条款自测（延迟、4K60、JPEG_R 默认输出等） | 只测主后摄、漏掉主前摄条款；HDR 组合下的预览防抖没测 |
| 7. 回归 | 版本升级不倒退 | 保留 ITS 历史报告与失败样本；17 起用 PASS* 观察擦边值 | 新版 ITS 场景/阈值变化（16/17 都改过多项） |

---

# 第 8 章 速记

- **CDD 定标准、CTS 测 API、Verifier 测人工项、ITS 测图像、VTS 测 HAL**；顺序 VTS → CTS → ITS，前一组不过不往后走（A 层）；
- **MPC**：API 30 起定义，0 = 未定义，无 32；MPC 35 的相机条款集中在 CDD 16 §2.2.7.2（12MP/4K30/1080p60/720p60、RAW、240fps、并发、预览防抖、流用途、夜景扩展、10-bit、JPEG_R 默认输出、延迟门槛）；
- **ITS**：设备声明了什么能力就要过对应测试；结果 PASS/FAIL/FAIL\*/SKIP，FAIL\* 与非强制项失败按 PASS 计；扩展测试必须盒装 ITS；DNG 必须带噪声模型；Android 17 分两个 Verifier activity 并引入 PASS*；
- **保证流组合**：按硬件级别 + 能力位给出最低保证；LEGACY 8 组、LIMITED/FULL 逐级追加、RAW 能力 8 组、LEVEL_3 两组 4 输出；并发另有 s1440p/s720p 规则；HEIC 可替换 JPEG 但不能并存；
- **查询入口**：`MandatoryStreamCombination`、`isSessionConfigurationSupported`（API 28 / 35）、CameraX `isSessionConfigSupported`。

---

## 附录 A：官方源索引

| 主题 | 链接 |
|---|---|
| 相机 ITS | https://source.android.google.cn/docs/compatibility/cts/camera-its |
| 相机 ITS 测试（场景说明） | https://source.android.google.cn/docs/compatibility/cts/camera-its-tests |
| ITS 版本说明 16 / 17 | https://source.android.google.cn/docs/compatibility/cts/its-release-notes-16 、…-17 |
| 相机 HAL 测试核对清单 | https://source.android.google.cn/docs/compatibility/cts/camera-hal |
| CTS 验证程序 | https://source.android.google.cn/docs/compatibility/cts/verifier |
| VTS | https://source.android.google.cn/docs/core/tests/vts |
| 相机 HAL（AIDL/验证） | https://source.android.google.cn/docs/core/camera/camera3 |
| Android 16 CDD | https://source.android.google.cn/docs/compatibility/16/android-16-cdd |
| 性能等级（MPC） | https://developer.android.google.cn/topic/performance/performance-class |
| 保证流组合 | AOSP `frameworks/base/core/java/android/hardware/camera2/CameraDevice.java`（`createCaptureSession` javadoc） |

## 附录 B：术语对照

| 术语 | 含义 |
|---|---|
| CDD | Compatibility Definition Document，兼容性定义文档 |
| CTS / CTS Verifier | 兼容性测试套件 / 其人工补充测试程序 |
| ITS | Camera Image Test Suite，相机图像测试套件 |
| VTS | Vendor Test Suite，供应商测试套件（HAL/内核） |
| MPC | Media Performance Class，媒体性能等级（`Build.MEDIA_PERFORMANCE_CLASS`） |
| 盒装 ITS | Camera ITS-in-a-box，集照明/图表/居中的自动化测试装置 |
| Gen2 装置 | Android 17 引入的第二代测试装备（纸质图表替代平板） |
| PASS* | Android 17 新增的"勉强通过"状态 |
| 保证流组合 | 设备按硬件级别/能力位承诺支持的最小流组合集合 |

## 修改记录

| 日期 | 说明 |
|---|---|
| 2026-12-05 | 首版：基于 source.android.google.cn 兼容性/测试页（2026-12 抓取）、CDD 16、ITS 16/17 版本说明与 AOSP `CameraDevice` javadoc 整理 |
