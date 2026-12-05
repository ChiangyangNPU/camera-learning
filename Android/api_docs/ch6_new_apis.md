# 第 6 章 新版本能力速查（API 30 → 37）

> 本文为分章源文件，供单章阅读；若与主文档不一致，以主文档最新版为准。

> 本章把 Android 11（API 30）到 Android 17（API 37）新增的相机公开 API 按**版本**和**主题**两个维度整理成速查表，回答三个问题：某个能力从哪个版本开始有、对应哪个 Key/类、用之前要查什么。第 1、2 章讲的是核心类怎么用，本章讲的是新能力落在哪里。
>
> 延伸阅读的简称：《学习文档》= `Android_Camera_学习文档.md`，《OfflineSession 文档》= `Android_Camera_OfflineSession文档.md`，《显示链路文档》= `Android_Camera_显示链路文档.md`，《性能分析文档》= `Android_Camera_性能分析文档.md`，《多形态适配文档》= `Android_Camera_多形态与多窗口适配文档.md`，《测试认证文档》= `Android_Camera_测试与认证体系文档.md`。

## 6.1 口径与数据来源

> 来源：SDK `platforms/android-36/data/api-versions.xml`（成员的 `since` 属性，与官方 API Reference 的 "Added in API level N" 同源）；AOSP 发布分支 `android11-release` … `android16-release` 与 `main` 的 `frameworks/base` 源码；[developer.android.google.cn 版本发布说明](https://developer.android.google.cn/about/versions)。

- **最低 API 级别**以 `api-versions.xml` 的 `since` 为准，并用各发布分支源码逐项复核。两者不一致时以 SDK 为准——个别成员在源码里出现得更早，但当时被 `@hide` 或未收入 SDK。
- **收录范围**：`android.hardware.camera2` 包全部公开成员，外加与相机直接相关的 `ImageFormat`、`Image`/`ImageReader`、`SensorPrivacyManager`、`MediaStore` 拍照 Intent、相机相关权限，以及调优会用到的 `PerformanceHintManager`、`PowerManager`（thermal）、`SystemHealthManager`。`@hide` / `@SystemApi` 不收录。
- **语义**摘自源码 javadoc 与官方特性页；表格"要点"列是归纳而非逐字翻译，需要原文时循各节"来源"查证。
- **规模**（上述范围内的新增成员数）：API 30 共 28 项、31 共 72 项、32 共 3 项、33 共 89 项、34 共 48 项、35 共 31 项、36 共 40 项。Android 13 是新增最多的一版。

## 6.2 版本 × 主题总览

```
API        30        31        32       33          34          35         36        37
Android    11        12        12L      13          14          15         16        17
─────────  ────────  ────────  ───────  ──────────  ──────────  ─────────  ────────  ──────────
主线条     会话编排  厂商扩展  折叠屏    流用途       Ultra HDR   会话查询   手动控制   相机 API
           变焦比例  旋转裁剪  方向映射  10 位输出    自动取景    低光增强   混合 AE    无新增
           并发相机  超高分辨率           预览防抖     读出时间戳  闪光强度   色温色调
```

| 版本（API） | 会话与查询 | 成像与画质 | 变焦·裁剪·旋转 | 闪光灯 | 多摄与形态 | 扩展 |
|---|---|---|---|---|---|---|
| Android 11（30） | 离线会话、并发相机查询、相机音频限制 | — | 变焦比例 `CONTROL_ZOOM_RATIO` | — | 物理相机可用性回调、系统相机 | 扩展场景模式（Bokeh） |
| Android 12（31） | — | 超高分辨率传感器、10 位 YUV（`YCBCR_P010`） | 旋转并裁剪 `SCALER_ROTATE_AND_CROP` | — | — | **Camera Extensions 亮相**（5 种模式） |
| Android 12L（32） | — | — | — | — | 折叠态传感器方向映射 | — |
| Android 13（33） | 流用途（Stream Use Case）、时间戳基准、镜像模式 | **10 位输出** `DynamicRangeProfiles`、预览防抖 | — | 手电筒强度 | 车机镜头朝向/位置常量 | 人脸修饰、请求/结果 Key 查询 |
| Android 14（34） | 会话色彩空间 | **Ultra HDR**（`JPEG_R`）、`ColorSpaceProfiles`、Cropped RAW | 缩放先行、自动取景 | — | 折叠态映射 Builder | Postview、处理进度、实时延迟、效果强度 |
| Android 15（35） | **会话配置查询** `CameraDeviceSetup` | **低光增强 AE** | — | 手动闪光强度 | 帧内镜头内参采样 | 扩展特性按键查询 |
| Android 16（36） | — | **混合 AE**、色温色调（CCT）、`HEIC_ULTRAHDR`、`YCBCR_P210` | 变焦方式声明 `CONTROL_ZOOM_METHOD` | — | — | 夜景模式指示 |
| Android 17（37） | 无新增相机 API | — | — | — | 大屏适配强制化（行为变更） | — |

## 6.3 API 30（Android 11）：会话编排与变焦比例

> 来源：[CameraMetadata](https://developer.android.google.cn/reference/android/hardware/camera2/CameraMetadata)、[CameraDevice](https://developer.android.google.cn/reference/android/hardware/camera2/CameraDevice)、[params.Capability](https://developer.android.google.cn/reference/android/hardware/camera2/params/Capability)

Android 11 的主线是多摄时代的会话编排：让一个会话把部分流交给离线会话、让多个相机可保证并发打开，并用线性倍率表达变焦。

| 能力 | 关键 API / Key | 要点 | 延伸 |
|---|---|---|---|
| 变焦比例 | `CaptureRequest/Result.CONTROL_ZOOM_RATIO`、`CameraCharacteristics.CONTROL_ZOOM_RATIO_RANGE` | 用浮点倍率表达变焦（可以是光学与数字变焦的组合）。相比 `SCALER_CROP_REGION`：倍率精度更高；支持小于 1.0 的"变焦到超广角"（裁剪框方式做不到）。**注意坐标系变了**：`SCALER_CROP_REGION`、AE/AWB/AF 测光区、`STATISTICS_FACES` 都改为相对"变焦后的有效视场"（映射到 `(0, 0, activeArrayWidth, activeArrayHeight)` 矩形）；该变化不适用于 RAW 及其相关元数据（`LENS_INTRINSIC_CALIBRATION`、`LENS_SHADING_MAP`）。此时 `SCALER_CROP_REGION` 只能做 letterbox/pillarbox，不能做 FREEFORM 裁剪 | 《学习文档》2.5.4 |
| 离线会话 | `CameraCaptureSession.supportsOfflineProcessing(Surface)`、`switchToOffline(Collection, Executor, CameraOfflineSessionCallback)`、`CameraOfflineSession`（`onReady/onIdle/onClosed/onError/onSwitchFailed`） | 能力位 `REQUEST_AVAILABLE_CAPABILITIES_OFFLINE_PROCESSING`。不依赖后续请求的输出流（如连拍 JPEG）交给离线会话继续出图，原相机会话可切换模式或让出 | 《OfflineSession 文档》 |
| 并发相机 | `CameraManager.getConcurrentCameraIds()`、`isConcurrentSessionConfigurationSupported(Map)`、`SCALER_MANDATORY_CONCURRENT_STREAM_COMBINATIONS`、`params.Capability`（`getMode()`/`getMaxStreamingSize()`/`getZoomRatioRange()`） | 先查"哪些相机组合可保证并发"，再查"这组会话配置是否支持"；受限（constrained）模式下最大流尺寸与变焦范围可能被压缩，由 `Capability` 描述 | 《学习文档》5.3 |
| 扩展场景模式 | `CONTROL_EXTENDED_SCENE_MODE`（`_DISABLED`/`_BOKEH_CONTINUOUS`/`_BOKEH_STILL_CAPTURE`）、`CONTROL_MODE_USE_EXTENDED_SCENE_MODE`、`CONTROL_AVAILABLE_EXTENDED_SCENE_MODE_CAPABILITIES` | 焦外成像（Bokeh）。需把 `CONTROL_MODE` 设为 `USE_EXTENDED_SCENE_MODE` 才生效，可用模式查 characteristics | 《学习文档》5.2 |
| 相机音频限制 | `CameraDevice.setCameraAudioRestriction(int)`/`getCameraAudioRestriction()`；`AUDIO_RESTRICTION_NONE`/`_VIBRATION`/`_VIBRATION_SOUND` | 带光学防抖等对振动敏感的硬件，录像可能被铃声、闹钟的振动或声音破坏；会话期间可抑制 | — |
| 物理相机可用性 | `CameraManager.AvailabilityCallback.onPhysicalCameraAvailable/onPhysicalCameraUnavailable(String, String)` | 逻辑多摄里的物理相机被其它客户端占用/释放时回调 | 《学习文档》7.1 |
| 其它 | `REQUEST_AVAILABLE_CAPABILITIES_SYSTEM_CAMERA`、`LENS_POSE_REFERENCE_UNDEFINED` | 系统专用相机标识；镜头位姿参考系"未定义" | 《学习文档》7.2 |

## 6.4 API 31（Android 12）：厂商扩展、旋转裁剪、超高分辨率

### 6.4.1 Camera Extensions（厂商扩展）

> 来源：[CameraExtensionCharacteristics](https://developer.android.google.cn/reference/android/hardware/camera2/CameraExtensionCharacteristics)、[CameraExtensionSession](https://developer.android.google.cn/reference/android/hardware/camera2/CameraExtensionSession)

Camera2 层的扩展入口，让 App 直接使用 OEM 提供的夜景、HDR 等能力；CameraX 的 Jetpack Extensions 是它的上层封装（见 2.8）。

| 类 / 方法 | 作用 |
|---|---|
| `CameraManager.getCameraExtensionCharacteristics(String)` | 取某相机的扩展特性 |
| `CameraExtensionCharacteristics.getSupportedExtensions()` | 支持哪些扩展：`EXTENSION_NIGHT`（夜景）、`EXTENSION_HDR`、`EXTENSION_BOKEH`（焦外）、`EXTENSION_BEAUTY`（美颜）、`EXTENSION_AUTOMATIC`（由设备自动选择） |
| `getExtensionSupportedSizes(int, int)` / `(int, Class)` | 指定扩展下某格式支持的尺寸 |
| `getEstimatedCaptureLatencyRangeMillis(int, Size, int)` | 拍摄延迟估计（毫秒区间），用于决定是否显示进度或快门动画 |
| `CameraDevice.createExtensionSession(ExtensionSessionConfiguration)` | 创建扩展会话：`extension` 模式 + `OutputConfiguration` 列表 + `Executor` + `StateCallback`（`onConfigured/onConfigureFailed/onClosed`） |
| `CameraExtensionSession` | `capture()`/`setRepeatingRequest()`/`stopRepeating()`；回调 `ExtensionCaptureCallback`（`onCaptureStarted/onCaptureProcessStarted/onCaptureFailed/onCaptureSequenceAborted/onCaptureSequenceCompleted`） |

### 6.4.2 旋转并裁剪（rotate-and-crop）

> 来源：[CaptureRequest.SCALER_ROTATE_AND_CROP](https://developer.android.google.cn/reference/android/hardware/camera2/CaptureRequest#SCALER_ROTATE_AND_CROP)

| Key | 取值 | 说明 |
|---|---|---|
| `CaptureRequest/Result.SCALER_ROTATE_AND_CROP` | `_NONE`/`_90`/`_180`/`_270`/`_AUTO` | 是否对相机的处理后输出做"旋转并裁剪" |
| `CameraCharacteristics.SCALER_AVAILABLE_ROTATE_AND_CROP_MODES` | — | 设备支持的取值；不支持时 API 30+ 设备只列出 `NONE` |

要点（javadoc 归纳）：

1. **定位是给不支持多窗口/尺寸调整的旧应用兜底**：在折叠屏，或"竖屏应用被以 pillarbox 放进横屏窗口"的笔记本上，由相机 API 把输出转过来。
2. **默认值 `AUTO`**：相机 API 根据应用是否支持调整尺寸、当前是否处于多窗口模式自动选择——不支持的应用处于多窗口或非典型方向时启用兜底（选 `90` 等具体值），否则为 `NONE`。支持该能力时 `NONE` 与 `90` 一定可用。
3. **`AUTO` 激活兜底时，框架会自动换算坐标系**：`CONTROL_AE_REGIONS`、`CONTROL_AF_REGIONS`、`CONTROL_AWB_REGIONS` 与结果里的 `STATISTICS_FACES` 在 active array 与"裁剪旋转后"的坐标系之间转换，对人脸框、点击对焦等透明。
4. **结果里不会出现 `AUTO`**，只会是 API 最终选定的具体值。
5. **顺序与范围**：旋转裁剪发生在数字变焦之后、各输出流单独裁剪缩放之前；只影响 YUV/PRIVATE/JPEG 等处理后输出，不影响 RAW。
6. 应用自己处理了方向与尺寸变化（见《多形态适配文档》）时，可显式设为 `NONE` 关闭兜底，此时框架不再做坐标换算，一切按普通 active array 坐标处理。

### 6.4.3 超高分辨率传感器（ultra high resolution）

> 来源：[CaptureRequest.SENSOR_PIXEL_MODE](https://developer.android.google.cn/reference/android/hardware/camera2/CaptureRequest#SENSOR_PIXEL_MODE)、[MultiResolutionImageReader](https://developer.android.google.cn/reference/android/hardware/camera2/MultiResolutionImageReader)

| 类别 | Key / 类 | 说明 |
|---|---|---|
| 像素模式 | `CaptureRequest/Result.SENSOR_PIXEL_MODE`：`SENSOR_PIXEL_MODE_DEFAULT`（0）/ `SENSOR_PIXEL_MODE_MAXIMUM_RESOLUTION`（1） | `DEFAULT`（所有设备默认）下传感器通常做像素合并（binning），弱光与噪声表现更好；`MAXIMUM_RESOLUTION` 下通常不合并，可输出更大尺寸 |
| 流配置 | `SCALER_STREAM_CONFIGURATION_MAP_MAXIMUM_RESOLUTION`、`SCALER_MULTI_RESOLUTION_STREAM_CONFIGURATION_MAP`（`params.MultiResolutionStreamConfigurationMap`） | 最大分辨率模式的流配置要与普通模式**分开查询**；除两张表都列出的输出外，不能在同一请求里混用 |
| 传感器几何 | `SENSOR_INFO_ACTIVE_ARRAY_SIZE_MAXIMUM_RESOLUTION`、`SENSOR_INFO_PIXEL_ARRAY_SIZE_MAXIMUM_RESOLUTION`、`SENSOR_INFO_PRE_CORRECTION_ACTIVE_ARRAY_SIZE_MAXIMUM_RESOLUTION`、`SENSOR_INFO_BINNING_FACTOR` | 最大分辨率模式下的有效阵列/像素阵列尺寸；合并因子（m × n 同色滤光片像素为一组） |
| 标定 | `LENS_INTRINSIC_CALIBRATION_MAXIMUM_RESOLUTION`、`LENS_DISTORTION_MAXIMUM_RESOLUTION` | 最大分辨率模式下的镜头内参与畸变 |
| 结果 | `CaptureResult.SENSOR_RAW_BINNING_FACTOR_USED` | 本帧 RAW 实际使用的合并因子 |
| 能力位 | `REQUEST_AVAILABLE_CAPABILITIES_ULTRA_HIGH_RESOLUTION_SENSOR`、`REQUEST_AVAILABLE_CAPABILITIES_REMOSAIC_REPROCESSING` | 前者：可切换像素模式；后者（仅前者设备可能出现）：可把合并后的 Bayer 图做 remosaic 再处理成常规 Bayer。后者缺席时，超高分辨率设备的 `RAW_SENSOR` 本身就是常规 Bayer |
| 多分辨率输出 | `MultiResolutionImageReader`（`getSurface()`/`getStreamInfoForImageReader()`/`flush()`）、`params.MultiResolutionStreamInfo`（`getWidth/getHeight/getPhysicalCameraId`）、`OutputConfiguration.createInstancesForMultiResolutionOutput(MultiResolutionImageReader)`、`addSensorPixelModeUsed(int)`/`removeSensorPixelModeUsed(int)`、`InputConfiguration(Collection, int)`/`isMultiResolution()` | 同一路流在不同物理相机/像素模式下分辨率不同时的统一读取入口 |
| 保证组合 | `SCALER_MANDATORY_MAXIMUM_RESOLUTION_STREAM_COMBINATIONS`、`MandatoryStreamCombination.MandatoryStreamInformation.isMaximumSize()`/`isUltraHighResolution()` | 最大分辨率模式下保证可用的流组合 |

### 6.4.4 其它

| API / Key | 说明 |
|---|---|
| `ImageFormat.YCBCR_P010` | 10 位 YUV：4:2:0 半平面，每个样本用 16 位小端存储（低 6 位为 0） |
| `CameraCharacteristics.SCALER_DEFAULT_SECURE_IMAGE_SIZE` | 安全相机模式下建议请求的 YUV/PRIVATE 默认尺寸（仅支持 `SECURE_IMAGE_DATA` 能力的设备） |
| `TotalCaptureResult.getPhysicalCameraTotalResults()` | 逻辑多摄会话中各物理相机各自的完整结果 |
| `CaptureResult.getCameraId()` | 本帧结果来自哪个相机（物理相机 ID） |
| `SensorPrivacyManager.supportsSensorToggle(int)` | 查询是否支持传感器隐私开关（API 33 增加 `TOGGLE_TYPE_HARDWARE/SOFTWARE` 与 `supportsSensorToggle(int, int)`） |
| `PerformanceHintManager` / `Session` | ADPF 性能提示会话（`createHintSession(int[], long)`、`reportActualWorkDuration(long)`、`updateTargetWorkDuration(long)`），调优用法见《性能分析文档》 |

## 6.5 API 32（Android 12L）：折叠态传感器方向

> 来源：[params.DeviceStateSensorOrientationMap](https://developer.android.google.cn/reference/android/hardware/camera2/params/DeviceStateSensorOrientationMap)

| Key / 类 | 说明 |
|---|---|
| `CameraCharacteristics.INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP` → `params.DeviceStateSensorOrientationMap` | 折叠状态到传感器方向的映射 |
| `DeviceStateSensorOrientationMap.NORMAL` / `FOLDED` | 设备折叠状态的标识（配合 `android.hardware.devicestate.DeviceState`） |
| `getSensorOrientation(long deviceState)` | 给定折叠状态下的传感器方向角度 |

用途：折叠屏在展开/折叠之间切换时，后摄相对屏幕的角度可能改变，预览与拍摄方向不能只依赖静态的 `SENSOR_ORIENTATION`。API 34 增加了 `DeviceStateSensorOrientationMap.Builder`（`addOrientationForState(long, long)`/`build()`）。完整适配流程见《多形态适配文档》。

## 6.6 API 33（Android 13）：流用途、10 位输出、预览防抖

### 6.6.1 流用途（Stream Use Case）

> 来源：[OutputConfiguration](https://developer.android.google.cn/reference/android/hardware/camera2/params/OutputConfiguration)、[CameraDevice.createCaptureSession](https://developer.android.google.cn/reference/android/hardware/camera2/CameraDevice#createCaptureSession(android.hardware.camera2.params.SessionConfiguration))（含保证组合表）

| 常量 | 值 | 含义（javadoc 归纳） |
|---|---|---|
| `SCALER_AVAILABLE_STREAM_USE_CASES_DEFAULT` | 0x0 | 未指定。设备按输出目标的格式、dataSpace、surface 类型去推断 |
| `SCALER_AVAILABLE_STREAM_USE_CASES_PREVIEW` | 0x1 | 给用户看的实时流：为性能与可用性优化，不追求画质；`control.*` 为 FAST 时无 stall |
| `SCALER_AVAILABLE_STREAM_USE_CASES_STILL_CAPTURE` | 0x2 | 静态图拍摄：为高画质高分辨率优化，不要求预览级帧率；无论 `control.*` 档位都可能有 stall |
| `SCALER_AVAILABLE_STREAM_USE_CASES_VIDEO_RECORD` | 0x3 | 视频录制：为高质量视频优化（含设备支持且应用开启的高质量防抖），输出可能明显落后于实时 |
| `SCALER_AVAILABLE_STREAM_USE_CASES_PREVIEW_VIDEO_STILL` | 0x4 | 预览 + 录像 + 拍照三合一的单条流，在各用途间取折中 |
| `SCALER_AVAILABLE_STREAM_USE_CASES_VIDEO_CALL` | 0x5 | 长时间视频通话：兼顾功耗与画质，传感器可跑在较低分辨率以省电；暗光下通常配合可变帧率延长曝光 |
| `SCALER_AVAILABLE_STREAM_USE_CASES_CROPPED_RAW`（API 34） | 0x6 | 客户端主动裁剪视场的 RAW 流，见 6.7.3 |
| `SCALER_AVAILABLE_STREAM_USE_CASES_VENDOR_START` | 0x10000 | 厂商自定义取值起点 |

| API / Key | 作用 |
|---|---|
| `OutputConfiguration.setStreamUseCase(long)`/`getStreamUseCase()` | 逐流声明用途。**必须在 `createCaptureSession` 之前调用**；会话创建后再调用对该会话无效 |
| `CameraCharacteristics.SCALER_AVAILABLE_STREAM_USE_CASES` | 设备支持的用途 |
| `REQUEST_AVAILABLE_CAPABILITIES_STREAM_USE_CASE` | 能力位 |
| `SCALER_MANDATORY_USE_CASE_STREAM_COMBINATIONS`、`MandatoryStreamCombination.MandatoryStreamInformation.getStreamUseCase()` | 带用途的保证流组合 |

与 capture intent（`TEMPLATE_PREVIEW/RECORD/STILL_CAPTURE`）的区别（javadoc 原意）：流用途让设备**按流**选调校参数、选传感器模式、搭处理管线；capture intent 只是给整个会话 3A 策略的提示（如收敛速度），且可在会话生命周期内变化。官方强烈建议选择"所有流用途都非 DEFAULT"的保证组合；选了保证列表之外的组合，设备可能因硬件约束忽略部分用途标志。

```java
OutputConfiguration preview = new OutputConfiguration(previewSurface);   // PRIVATE 或 YUV
preview.setStreamUseCase(CameraMetadata.SCALER_AVAILABLE_STREAM_USE_CASES_PREVIEW);
OutputConfiguration video = new OutputConfiguration(encoderSurface);
video.setStreamUseCase(CameraMetadata.SCALER_AVAILABLE_STREAM_USE_CASES_VIDEO_RECORD);
// 以上必须在建会话之前设置
device.createCaptureSession(new SessionConfiguration(SessionConfiguration.SESSION_REGULAR,
        Arrays.asList(preview, video), executor, stateCallback));
```

### 6.6.2 10 位输出与动态范围档

> 来源：[params.DynamicRangeProfiles](https://developer.android.google.cn/reference/android/hardware/camera2/params/DynamicRangeProfiles)；机制与 HAL 侧见《学习文档》5.1

| API / Key | 作用 |
|---|---|
| `CameraCharacteristics.REQUEST_AVAILABLE_DYNAMIC_RANGE_PROFILES` → `params.DynamicRangeProfiles` | `getSupportedProfiles()`：`STANDARD`（8 位 SDR）、`HLG10`、`HDR10`、`HDR10_PLUS`、`DOLBY_VISION_8B_HDR_REF`/`_OEM`、`DOLBY_VISION_10B_HDR_REF`/`_OEM`（各有 `_PO` 变体） |
| `DynamicRangeProfiles.getProfileCaptureRequestConstraints(long)` | 与给定档位**可以出现在同一请求里**的档位列表；返回空表示无约束 |
| `DynamicRangeProfiles.isExtraLatencyPresent(long)` | 该档位是否带来额外延迟 |
| `OutputConfiguration.setDynamicRangeProfile(long)`/`getDynamicRangeProfile()` | 逐流声明档位；不设即 `STANDARD` |
| `CameraCharacteristics.REQUEST_RECOMMENDED_TEN_BIT_DYNAMIC_RANGE_PROFILE` | 设备推荐的 10 位档位 |
| `REQUEST_AVAILABLE_CAPABILITIES_DYNAMIC_RANGE_TEN_BIT` | 能力位 |
| `SCALER_MANDATORY_TEN_BIT_OUTPUT_STREAM_COMBINATIONS`、`RecommendedStreamConfigurationMap.USECASE_10BIT_OUTPUT`、`MandatoryStreamInformation.get10BitFormat()`/`is10BitCapable()` | 10 位输出的保证组合与推荐配置 |

约束举例（javadoc 原例）：设备支持 `{STANDARD, HLG10, HDR10}`，对 `STANDARD` 调 `getProfileCaptureRequestConstraints` 返回 `{STANDARD, HLG10}`——表示同一请求里的输出要么全是 HLG10，要么是 STANDARD/HLG10 的组合；把 HDR10 与 STANDARD/HLG10 混进同一请求会抛 `IllegalArgumentException`。

```java
DynamicRangeProfiles profiles = chars.get(CameraCharacteristics.REQUEST_AVAILABLE_DYNAMIC_RANGE_PROFILES);
long hdr = profiles.getSupportedProfiles().contains(DynamicRangeProfiles.HLG10)
        ? DynamicRangeProfiles.HLG10 : DynamicRangeProfiles.STANDARD;   // 不支持则回落 SDR
video.setDynamicRangeProfile(hdr);   // 同样必须在建会话之前
```

### 6.6.3 预览防抖

> 来源：[CameraMetadata.CONTROL_VIDEO_STABILIZATION_MODE_PREVIEW_STABILIZATION](https://developer.android.google.cn/reference/android/hardware/camera2/CameraMetadata#CONTROL_VIDEO_STABILIZATION_MODE_PREVIEW_STABILIZATION)；机制见《学习文档》5.6

| Key | 说明 |
|---|---|
| `CaptureRequest/Result.CONTROL_VIDEO_STABILIZATION_MODE_PREVIEW_STABILIZATION` | 预览连同所有非 RAW 流以**同等质量**被稳定，追求"所见即所得"（传统 `ON` 模式下预览与录制的防抖效果可能不一致） |
| `SCALER_MANDATORY_PREVIEW_STABILIZATION_OUTPUT_STREAM_COMBINATIONS` | 该模式下的保证流组合 |

代价：该模式下视场在水平、垂直方向各最多缩小 20%（上下左右各 10%）。

### 6.6.4 时间戳基准与镜像模式（`OutputConfiguration`）

> 来源：[OutputConfiguration](https://developer.android.google.cn/reference/android/hardware/camera2/params/OutputConfiguration)

`setTimestampBase(int)`/`getTimestampBase()`——决定输出 `Image.getTimestamp()` 的时间基：

| 常量 | 值 | 时间基 |
|---|---|---|
| `TIMESTAMP_BASE_DEFAULT` | 0 | 设备按输出 surface 属性决定；`SurfaceView` 目标默认为 `CHOREOGRAPHER_SYNCED` |
| `TIMESTAMP_BASE_SENSOR` | 1 | `SENSOR_INFO_TIMESTAMP_SOURCE` 指定的传感器时间基，可与 `onCaptureStarted` 的时间戳对上 |
| `TIMESTAMP_BASE_MONOTONIC` | 2 | 近似 `SystemClock.uptimeMillis()` 时基；**可直接用于音画同步** |
| `TIMESTAMP_BASE_REALTIME` | 3 | 近似 `SystemClock.elapsedRealtime()` 时基；**不能直接用于音画同步** |
| `TIMESTAMP_BASE_CHOREOGRAPHER_SYNCED` | 4 | 用显示子系统的 choreographer 脉冲覆盖时间戳，显示更顺滑；仅对固定帧率生效，不该用于音画同步 |

`setMirrorMode(int)`/`getMirrorMode()`——输出流镜像：

| 常量 | 值 | 含义 |
|---|---|---|
| `MIRROR_MODE_AUTO` | 0 | 默认：前摄水平镜像，后摄与外接相机不镜像 |
| `MIRROR_MODE_NONE` | 1 | 不镜像 |
| `MIRROR_MODE_H` | 2 | 水平镜像 |
| `MIRROR_MODE_V` | 3 | 垂直镜像 |

与显示链路的关系见《显示链路文档》5.4（旋转的两套解法）与 5.8（帧率匹配）。

### 6.6.5 手电筒强度

> 来源：[CameraManager](https://developer.android.google.cn/reference/android/hardware/camera2/CameraManager)；HAL 侧见《学习文档》7.3

| API / Key | 作用 |
|---|---|
| `CameraManager.turnOnTorchWithStrengthLevel(String cameraId, int strengthLevel)` | 以指定亮度档位打开手电筒 |
| `CameraManager.getTorchStrengthLevel(String)` | 当前档位 |
| `CameraManager.TorchCallback.onTorchStrengthLevelChanged(String, int)` | 档位变化回调 |
| `CameraCharacteristics.FLASH_INFO_STRENGTH_DEFAULT_LEVEL`/`_MAXIMUM_LEVEL` | 默认档与最大档 |

无需相机权限即可调用（与 `setTorchMode` 同类）。API 35 另增会话内的手动闪光强度（见 6.8.3）。

### 6.6.6 扩展接口增强

| API / Key | 作用 |
|---|---|
| `CameraExtensionCharacteristics.EXTENSION_FACE_RETOUCH` | 新增扩展类型：人脸修饰（skin smoothing / blemish removal 一类后处理，由 OEM 实现） |
| `getAvailableCaptureRequestKeys(int)` / `getAvailableCaptureResultKeys(int)` | 指定扩展下应用可用的请求/结果 Key |
| `ExtensionCaptureCallback.onCaptureResultAvailable(session, request, TotalCaptureResult)` | 每次捕获后回调完整结果 |

### 6.6.7 其它

| API / Key | 说明 |
|---|---|
| `Image.setFence(SyncFence)`/`getFence()`、`setDataSpace(int)`/`getDataSpace()` | `Image` 级的释放 fence 与 dataSpace |
| `ImageReader.getUsage()`/`getHardwareBufferFormat()`/`getDataSpace()` | 查询 `ImageReader` 的 gralloc usage、硬件缓冲格式与 dataSpace |
| `AUTOMOTIVE_LENS_FACING`（15 个取值）、`AUTOMOTIVE_LOCATION`（10 个取值）、`LENS_POSE_REFERENCE_AUTOMOTIVE` | 车机相机的镜头朝向、安装位置与位姿参考系 |

## 6.7 API 34（Android 14）：Ultra HDR、自动取景、扩展体验

### 6.7.1 缩放先行与自动取景

> 来源：[CameraMetadata](https://developer.android.google.cn/reference/android/hardware/camera2/CameraMetadata)

| Key / 常量 | 说明 |
|---|---|
| `CaptureRequest/Result.CONTROL_SETTINGS_OVERRIDE`：`_OFF`（0）/ `_ZOOM`（1） | `_ZOOM`：请求里与缩放相关的 Key（`CONTROL_ZOOM_RATIO`、`SCALER_CROP_REGION`、`CONTROL_AE/AWB/AF_REGIONS`）**比其余 Key 先生效**，用于多摄切换、快速变焦时减少"缩放与其它参数不同步"的跳变 |
| `CameraCharacteristics.CONTROL_AVAILABLE_SETTINGS_OVERRIDES` | 设备支持的覆盖类型 |
| `CaptureRequest/Result.CONTROL_AUTOFRAMING`：`_OFF`（0）/ `_ON`（1） | 自动取景：设备动态裁剪、平移、缩放画面，让画面中的人保持合理占比。主要为视频通话设计（用户不一定正对设备，尤其广角） |
| `CameraCharacteristics.CONTROL_AUTOFRAMING_AVAILABLE` | 是否支持自动取景 |
| `CaptureResult.CONTROL_AUTOFRAMING_STATE`：`_INACTIVE`/`_FRAMING`/`_CONVERGED` | 不可用或未开启时恒为 `INACTIVE`；`FRAMING` 表示正在调整，`CONVERGED` 表示已稳定 |

自动取景开启时的连带规则（javadoc 归纳）：**缩放与视频防抖控制失效**；结果里的 `CONTROL_ZOOM_RATIO` 表示自动取景后的区域；3A 测光/对焦区域要按结果返回的裁剪框而非整个 active array 来映射。

### 6.7.2 读出时间戳

| Key / API | 说明 |
|---|---|
| `CameraCharacteristics.SENSOR_READOUT_TIMESTAMP`：`_NOT_SUPPORTED`（0）/ `_HARDWARE`（1） | 是否支持读出时间戳 |
| `OutputConfiguration.setReadoutTimestampEnabled(boolean)`/`isReadoutTimestampEnabled()` | 让该输出流的图像时间戳表示"读出开始" |
| `CameraCaptureSession.CaptureCallback.onReadoutStarted(session, request, timestamp, frameNumber)` | 紧跟在 `onCaptureStarted`（曝光开始）之后回调，时间戳是读出开始 |

为什么需要：固定帧率下"读出开始"的时间间隔是固定的，而"曝光开始"会随 AE 改变曝光时长而前后漂移。做帧节奏分析、稳定的时间戳对齐时读出时间戳更可用。

### 6.7.3 Ultra HDR 与色彩空间

> 来源：[ImageFormat](https://developer.android.google.cn/reference/android/graphics/ImageFormat)、[params.ColorSpaceProfiles](https://developer.android.google.cn/reference/android/hardware/camera2/params/ColorSpaceProfiles)；机制见《学习文档》7.4、7.6

| API / Key | 说明 |
|---|---|
| `ImageFormat.JPEG_R` | 内嵌恢复图（recovery map，即增益图）的 JPEG，遵循 Ultra HDR 规范：SDR 基础图兼容普通解码器，支持 HDR 显示的设备按 HDR 呈现 |
| `CameraCharacteristics.REQUEST_AVAILABLE_COLOR_SPACE_PROFILES` → `params.ColorSpaceProfiles` | `getSupportedColorSpaces(int imageFormat)`、`getSupportedColorSpacesForDynamicRange(int, long)`、`getSupportedDynamicRangeProfiles(ColorSpace.Named, int)`、`getSupportedImageFormatsForColorSpace(ColorSpace.Named)`：按格式/动态范围查询支持的色彩空间（如 `DISPLAY_P3`、`BT2020_HLG`） |
| `SessionConfiguration.setColorSpace(ColorSpace.Named)`/`getColorSpace()`/`clearColorSpace()` | 会话级色彩空间（能力位 `REQUEST_AVAILABLE_CAPABILITIES_COLOR_SPACE_PROFILES`） |
| `SCALER_AVAILABLE_STREAM_USE_CASES_CROPPED_RAW` + `CaptureResult.SCALER_RAW_CROP_REGION` | RAW 流用途设为 Cropped RAW 时，结果给出本帧 RAW 实际读取的传感器区域（坐标系为 `SENSOR_INFO_PRE_CORRECTION_ACTIVE_ARRAY_SIZE`，不一定居中）；RAW 的视场角总是不小于同帧的非 RAW 流 |

### 6.7.4 扩展拍摄体验（对应 extensions-interface 1.4.0）

> 来源：[CameraExtensionCharacteristics](https://developer.android.google.cn/reference/android/hardware/camera2/CameraExtensionCharacteristics)、[CameraExtensionSession](https://developer.android.google.cn/reference/android/hardware/camera2/CameraExtensionSession)；OEM 侧见《学习文档》5.4.8

| API / Key | 作用 |
|---|---|
| `CameraExtensionCharacteristics.isPostviewAvailable(int)`、`getPostviewSupportedSizes(int, Size, int)` | 是否支持 postview（最终图出来前先给一张较粗的图）及其尺寸 |
| `ExtensionSessionConfiguration.setPostviewOutputConfiguration(OutputConfiguration)`/`getPostviewOutputConfiguration()` | 配置 postview 输出 |
| `CameraExtensionCharacteristics.isCaptureProcessProgressAvailable(int)` | 是否支持处理进度回调 |
| `ExtensionCaptureCallback.onCaptureProcessProgressed(session, request, progress)` | 处理进度 |
| `CameraExtensionSession.getRealtimeStillCaptureLatency()` → `StillCaptureLatency`（`getCaptureLatency()`/`getProcessingLatency()`） | 实时拍摄延迟（捕获延迟 + 处理延迟） |
| `CaptureRequest.EXTENSION_STRENGTH` / `CaptureResult.EXTENSION_STRENGTH` | 扩展效果强度，0–100：0 表示不做后处理、返回普通帧，100 为最强 |
| `CaptureResult.EXTENSION_CURRENT_TYPE` | 当前实际生效的扩展类型；会话用 `EXTENSION_AUTOMATIC` 时据此得知设备选了哪种 |

### 6.7.5 其它

| API / Key | 说明 |
|---|---|
| `DeviceStateSensorOrientationMap.Builder` | 为测试/模拟构造折叠态方向映射 |
| `params.Face.Builder` | `setScore/setBounds/setLeftEyePosition/setRightEyePosition/setMouthPosition/setId`，用于构造人脸结果（测试或扩展库） |
| 权限 `FOREGROUND_SERVICE_CAMERA`、`MANAGE_DEVICE_POLICY_CAMERA` | 前者：`foregroundServiceType="camera"` 的前台服务必须声明，相机应用后台录像/预览必查；后者面向设备策略管理类应用（管理相机的设备策略） |
| `PerformanceHintManager.Session.setThreads(int[])` | 把提示会话绑定到指定线程 |

## 6.8 API 35（Android 15）：会话配置查询与低光增强

### 6.8.1 会话配置查询：不打开相机先问"行不行"

> 来源：[CameraDevice.CameraDeviceSetup](https://developer.android.google.cn/reference/android/hardware/camera2/CameraDevice.CameraDeviceSetup)；应用指南见《学习文档》2.7.3

| API | 作用 |
|---|---|
| `CameraManager.isCameraDeviceSetupSupported(String)` | 该相机是否支持 `CameraDeviceSetup`；返回 `false` 时调用下面的方法会抛 `UnsupportedOperationException` |
| `CameraManager.getCameraDeviceSetup(String)` | 取 setup 对象，**无需 `openCamera`** 即可查询 |
| `CameraDevice.CameraDeviceSetup.isSessionConfigurationSupported(SessionConfiguration)` | 运行时校验会话配置能否成功建会话 |
| `getSessionCharacteristics(SessionConfiguration)` | 按"该会话配置"修正后的静态特性；可能变化的 Key 列在 `getAvailableSessionCharacteristicsKeys()` |
| `createCaptureRequest(int)`、`openCamera(Executor, StateCallback)`、`getId()` | 确认可行后再打开相机 |
| `CameraCharacteristics.INFO_SESSION_CONFIGURATION_QUERY_VERSION` | 会话配置查询的版本（对应 `Build.VERSION_CODES` 值），规定了设备必须可靠回答的功能组合范围与会话级 Key 范围 |

与既有 API 的关系：`CameraDevice.isStreamCombinationSupported`（API 28）只看流组合；`CameraDevice.isSessionConfigurationSupported`（API 28）要先打开相机；`CameraDeviceSetup` 把"会话配置校验 + 会话级特性"提前到打开相机之前。CameraX 1.5 引入的 Feature Group / `SessionConfig`（见 2.8）在新系统上就依赖这类平台查询来回答"这组功能能不能同时开"。

```java
CameraManager manager = getSystemService(CameraManager.class);
if (manager.isCameraDeviceSetupSupported(cameraId)) {
    CameraDevice.CameraDeviceSetup setup = manager.getCameraDeviceSetup(cameraId);
    SessionConfiguration cfg = new SessionConfiguration(
            SessionConfiguration.SESSION_REGULAR, outputConfigs, executor, stateCallback);
    if (setup.isSessionConfigurationSupported(cfg)) {
        // 可取按该会话配置修正后的特性，再决定后续参数
        CameraCharacteristics sessionChars = setup.getSessionCharacteristics(cfg);
    }
    CameraDevice device = setup.openCamera(executor, stateCallback);
}
```

### 6.8.2 低光增强 AE（Low Light Boost）

> 来源：[“弱光增强”自动曝光模式](https://developer.android.google.cn/media/camera/lowlight/low-light-boost-ae)、[CameraMetadata](https://developer.android.google.cn/reference/android/hardware/camera2/CameraMetadata)

| Key / 常量 | 作用 |
|---|---|
| `CameraMetadata.CONTROL_AE_MODE_ON_LOW_LIGHT_BOOST_BRIGHTNESS_PRIORITY` | 一种** AE 模式**：像 `ON` 一样自动曝光，但在弱光下额外提亮预览流；环境足够亮时自动关闭，越暗提亮越强 |
| `CaptureResult.CONTROL_LOW_LIGHT_BOOST_STATE`：`_ACTIVE`/`_INACTIVE` | 当前是否正在提亮（可据此显示"月亮"图标） |
| `CameraCharacteristics.CONTROL_LOW_LIGHT_BOOST_INFO_LUMINANCE_RANGE` | 起效的照度范围（lux）：下界以下提亮减弱、噪声增加；上界为停止提亮的阈值 |

与夜景扩展的区别（官方口径）：夜景扩展合并连拍多帧生成**一张**增强后的静态图，无法产生连续帧流；低光增强 AE 产出的是**连续帧流**，适合弱光预览、暗处扫码、录制弱光增强视频。只要拍单张照片，夜景扩展效果更好。

```java
// 1) 查可用性：低光增强是一种 AE 模式，查的是 CONTROL_AE_AVAILABLE_MODES
int[] aeModes = chars.get(CameraCharacteristics.CONTROL_AE_AVAILABLE_MODES);
boolean llbSupported = false;
for (int m : aeModes) {
    if (m == CameraMetadata.CONTROL_AE_MODE_ON_LOW_LIGHT_BOOST_BRIGHTNESS_PRIORITY) llbSupported = true;
}

// 2) 启用：设进重复请求
CaptureRequest.Builder b = device.createCaptureRequest(CameraDevice.TEMPLATE_PREVIEW);
if (llbSupported) {
    b.set(CaptureRequest.CONTROL_AE_MODE,
          CameraMetadata.CONTROL_AE_MODE_ON_LOW_LIGHT_BOOST_BRIGHTNESS_PRIORITY);
}
session.setRepeatingRequest(b.build(), new CameraCaptureSession.CaptureCallback() {
    @Override
    public void onCaptureCompleted(CameraCaptureSession s, CaptureRequest r, TotalCaptureResult result) {
        // 3) 先确认模式真的生效：并非所有会话配置都兼容（如高速录像出于帧率考虑不支持）
        Integer ae = result.get(CaptureResult.CONTROL_AE_MODE);
        // 4) 再看当前是否正在提亮
        Integer state = result.get(CaptureResult.CONTROL_LOW_LIGHT_BOOST_STATE);
        boolean active = state != null
                && state == CameraMetadata.CONTROL_LOW_LIGHT_BOOST_STATE_ACTIVE;
    }
}, handler);
```

### 6.8.3 手动闪光强度

| Key / 常量 | 说明 |
|---|---|
| `CaptureRequest/Result.FLASH_STRENGTH_LEVEL` | 手动闪光控制生效时（`FLASH_MODE` 为 `SINGLE` 或 `TORCH`）使用的强度档位 |
| `CameraCharacteristics.FLASH_SINGLE_STRENGTH_DEFAULT_LEVEL`/`_MAX_LEVEL` | 单次闪光默认档/最大档 |
| `CameraCharacteristics.FLASH_TORCH_STRENGTH_DEFAULT_LEVEL`/`_MAX_LEVEL` | 手电模式默认档/最大档 |

判断支持：最大档的值大于 1 表示支持手动强度控制，否则等于 1。档位只是"支持的级数"（控制粒度），不对应物理功率单位。

### 6.8.4 帧内镜头内参与其它

| Key / 类 | 说明 |
|---|---|
| `CaptureResult.STATISTICS_LENS_INTRINSICS_SAMPLES` → `params.LensIntrinsicsSample`（`getTimestampNanos()`/`getLensIntrinsics()`） | 一帧之内多个时间点的镜头内参更新（对焦距离、光学变焦、OIS 等都会改变内参）。OIS 样本不能再叠加到它上面；采样率 ≥ 200Hz 视为足够高质量 |
| `CaptureResult.LOGICAL_MULTI_CAMERA_ACTIVE_PHYSICAL_SENSOR_CROP_REGION` | 逻辑相机切换物理镜头时，本帧**实际工作的物理传感器**上读取的区域（`SCALER_CROP_REGION` + `CONTROL_ZOOM_RATIO` 描述的是逻辑相机的输出视场） |
| `OutputConfiguration(int, Size)`、`OutputConfiguration(int, Size, long)`、`OutputConfiguration(int, int, Size)`、`OutputConfiguration(int, int, Size, long)` | 简化构造函数（格式 + 尺寸，`long` 参数为 dynamic range profile） |
| `OutputConfiguration.createInstancesForMultiResolutionOutput(Collection, int)`、`setSurfacesForMultiResolutionOutput(Collection, MultiResolutionImageReader)` | 多分辨率输出支持 surface 共享 |
| `SessionConfiguration(int, List)` + `setStateCallback(Executor, StateCallback)` | 先建配置、后补回调 |
| `CameraExtensionCharacteristics.get(int, CameraCharacteristics.Key)`/`getKeys(int)` | 按扩展模式查询扩展后的特性 |
| `ExtensionCaptureCallback.onCaptureFailed(session, request, int reason)` | 扩展会话失败回调带原因 |
| `PowerManager.getThermalHeadroomThresholds()` | 热余量阈值；`PerformanceHintManager.Session.setPreferPowerEfficiency(boolean)`、`SystemHealthManager` 电源监视器——见《性能分析文档》7.2 |

## 6.9 API 36（Android 16）：手动控制三件套

> 来源：[Android 16 新功能](https://developer.android.google.cn/about/versions/16/features)、[CameraMetadata](https://developer.android.google.cn/reference/android/hardware/camera2/CameraMetadata)

### 6.9.1 混合自动曝光（hybrid AE）

| Key / 常量 | 说明 |
|---|---|
| `CaptureRequest/Result.CONTROL_AE_PRIORITY_MODE`：`_OFF`（0）/ `_SENSOR_SENSITIVITY_PRIORITY`（1）/ `_SENSOR_EXPOSURE_TIME_PRIORITY`（2） | AE 仍自动运转，但**优先保持应用指定的那一项**：前者保持 `SENSOR_SENSITIVITY`，后者保持 `SENSOR_EXPOSURE_TIME`；其余参数（曝光时间、感光度、帧时长）由 AE 覆盖，覆盖后的值在结果里可读 |
| `CameraCharacteristics.CONTROL_AE_AVAILABLE_PRIORITY_MODES` | 支持的优先模式；不支持时只有 `OFF` |

生效条件（javadoc 归纳）：`CONTROL_MODE` 为 `AUTO`，且 `CONTROL_AE_MODE` 为 `ON` 系列——**`ON_LOW_LIGHT_BOOST_BRIGHTNESS_PRIORITY` 除外**。

### 6.9.2 色温与色调（CCT 模式）

| Key / 常量 | 说明 |
|---|---|
| `CameraMetadata.COLOR_CORRECTION_MODE_CCT`（值 3） | 用色温 + 色调而非 AWB 增益来定白平衡 |
| `CaptureRequest/Result.COLOR_CORRECTION_COLOR_TEMPERATURE` | 色温，单位开尔文（K）；不设则设备给默认值，可从结果读回 |
| `CaptureRequest/Result.COLOR_CORRECTION_COLOR_TINT` | 色调 |
| `CameraCharacteristics.COLOR_CORRECTION_COLOR_TEMPERATURE_RANGE` | 可请求的色温范围 |

约束：`CONTROL_AWB_MODE` 不为 `OFF` 时 CCT 被忽略。

```java
// 混合 AE：AE 自动决定 ISO 与帧时长，曝光时间由应用固定
builder.set(CaptureRequest.CONTROL_AE_MODE, CaptureRequest.CONTROL_AE_MODE_ON);
builder.set(CaptureRequest.CONTROL_AE_PRIORITY_MODE,
        CaptureRequest.CONTROL_AE_PRIORITY_MODE_SENSOR_EXPOSURE_TIME_PRIORITY);
builder.set(CaptureRequest.SENSOR_EXPOSURE_TIME, 2_000_000L);   // 2 ms
// 另一档：CONTROL_AE_PRIORITY_MODE_SENSOR_SENSITIVITY_PRIORITY + SENSOR_SENSITIVITY

// 色温色调：先关 AWB
builder.set(CaptureRequest.CONTROL_AWB_MODE, CaptureRequest.CONTROL_AWB_MODE_OFF);
builder.set(CaptureRequest.COLOR_CORRECTION_MODE, CaptureRequest.COLOR_CORRECTION_MODE_CCT);
builder.set(CaptureRequest.COLOR_CORRECTION_COLOR_TEMPERATURE, 5000);  // K
builder.set(CaptureRequest.COLOR_CORRECTION_COLOR_TINT, 30);
```

### 6.9.3 变焦方式声明、夜景指示、媒体格式

| Key / 常量 | 说明 |
|---|---|
| `CaptureRequest/Result.CONTROL_ZOOM_METHOD`：`_AUTO`（0）/ `_ZOOM_RATIO`（1） | 应用用 `SCALER_CROP_REGION` 还是 `CONTROL_ZOOM_RATIO` 控制变焦。`AUTO`：设备自行检测；`ZOOM_RATIO`：声明用倍率控制，有效变焦体现在结果的 `CONTROL_ZOOM_RATIO` 上 |
| `CaptureResult.EXTENSION_NIGHT_MODE_INDICATOR`：`_UNKNOWN`（0）/ `_OFF`（1）/ `_ON`（2） | `ON` 表示设备检测到弱光，**建议改用夜景扩展**拍高质量照片；CameraX 1.6 的 `CameraInfo.getNightModeIndicator()` 是它的封装 |
| `ImageFormat.HEIC_ULTRAHDR` | 带 HDR 增益图的 HEIC（ISO/IEC 23008-12:2024，增益图遵循 ISO/CD 21496-1） |
| `ImageFormat.YCBCR_P210` | 10 位 YUV 4:2:2 半平面，每样本 16 位（低 6 位为 0） |
| `MediaStore.ACTION_MOTION_PHOTO_CAPTURE` / `_SECURE` | 请求系统相机拍**动态照片**（Motion Photo）：需传 `EXTRA_OUTPUT` 或 `ClipData`；`_SECURE` 对应锁屏安全场景（同 `ACTION_IMAGE_CAPTURE_SECURE` 的约束） |
| `MultiResolutionImageReader(Collection, int, int, long)` | 构造函数增加 `usage` 参数 |
| `OutputConfiguration.setMirrorMode(Surface, int)`/`getMirrorMode(Surface)` | surface 共享时逐 surface 设镜像 |
| 权限 `MANAGE_DEVICE_POLICY_CAMERA_TOGGLE` | 设备策略管理器控制摄像头开关 |

### 6.9.4 相邻的系统性能 API（调优会用到）

| API | 说明 |
|---|---|
| `SystemHealthManager.getCpuHeadroom(CpuHeadroomParams)` / `getGpuHeadroom(GpuHeadroomParams)` | 系统 CPU/GPU 余量估计（参数含 `CPU_HEADROOM_CALCULATION_TYPE_AVERAGE`/`_MIN`、`GPU_HEADROOM_CALCULATION_TYPE_AVERAGE`/`_MIN` 与计算窗口上下限） |
| `PowerManager.addThermalHeadroomListener(...)` / `removeThermalHeadroomListener(...)` | 监听热余量变化，免于轮询 `getThermalHeadroom(int)` |

用法见《性能分析文档》7.2。

## 6.10 API 37（Android 17）：相机 API 无新增

> 来源：[以 Android 17 为目标平台的行为变更](https://developer.android.google.cn/about/versions/17/behavior-changes-17)、[以 Android 16 为目标平台的行为变更](https://developer.android.google.cn/about/versions/16/behavior-changes-16)；AOSP `main` 分支源码比对（2026-12-05）

- **公开 API**：比对 AOSP `main` 分支，`android.hardware.camera2` 包及相关类没有新增公开常量或方法（唯一相关的源码变更是系统 API `android.hardware.devicestate.DeviceState` 新增 `PROPERTY_FEATURE_REAR_DISPLAY_OUTER_DEFAULT`，不面向普通应用）。
- **大屏适配强制化**（影响相机 App 的行为变更）：Android 16 起，targetSdk ≥ 36 的应用在最小宽度 ≥ 600dp 的显示屏上，屏幕方向、尺寸调整、宽高比限制被忽略，可用 `android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY` 暂时停用；**targetSdk 37 起停用选项不再可用**。相机应用需要自己处理任意窗口尺寸与方向（含 `SCALER_ROTATE_AND_CROP` 兜底之外的情况），见《多形态适配文档》。
- **后台音频强化**（targetSdk 37）：应用在后台与音频交互（播放、请求音频焦点、音量 API）时必须有前台服务在运行。录像前请求音频焦点是相机应用的常见动作，后台触发时要核对前台服务声明。

## 6.11 能力速查总表

| 能力 | 最低 API | 关键 API / Key |
|---|---|---|
| 变焦比例 | 30 | `CONTROL_ZOOM_RATIO`、`CONTROL_ZOOM_RATIO_RANGE` |
| 离线会话 | 30 | `CameraCaptureSession.switchToOffline()`、`CameraOfflineSession` |
| 并发相机 | 30 | `CameraManager.getConcurrentCameraIds()`、`SCALER_MANDATORY_CONCURRENT_STREAM_COMBINATIONS` |
| 扩展场景模式（Bokeh） | 30 | `CONTROL_EXTENDED_SCENE_MODE` |
| 相机音频限制 | 30 | `CameraDevice.setCameraAudioRestriction()` |
| Camera Extensions | 31 | `CameraDevice.createExtensionSession()`、`CameraExtensionCharacteristics` |
| 旋转并裁剪 | 31 | `SCALER_ROTATE_AND_CROP` |
| 超高分辨率传感器 | 31 | `SENSOR_PIXEL_MODE`、`MultiResolutionImageReader` |
| 10 位 YUV | 31 | `ImageFormat.YCBCR_P010` |
| 折叠态传感器方向 | 32 | `INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP` |
| 流用途 | 33 | `OutputConfiguration.setStreamUseCase()`、`SCALER_AVAILABLE_STREAM_USE_CASES` |
| 10 位输出 | 33 | `OutputConfiguration.setDynamicRangeProfile()`、`DynamicRangeProfiles` |
| 预览防抖 | 33 | `CONTROL_VIDEO_STABILIZATION_MODE_PREVIEW_STABILIZATION` |
| 时间戳基准 / 镜像模式 | 33 | `OutputConfiguration.setTimestampBase()` / `setMirrorMode()` |
| 手电筒强度 | 33 | `CameraManager.turnOnTorchWithStrengthLevel()` |
| Cropped RAW | 34 | `SCALER_AVAILABLE_STREAM_USE_CASES_CROPPED_RAW`、`Result.SCALER_RAW_CROP_REGION` |
| 缩放先行 | 34 | `CONTROL_SETTINGS_OVERRIDE_ZOOM` |
| 自动取景 | 34 | `CONTROL_AUTOFRAMING`、`CONTROL_AUTOFRAMING_STATE` |
| 读出时间戳 | 34 | `SENSOR_READOUT_TIMESTAMP`、`CaptureCallback.onReadoutStarted()` |
| Ultra HDR 输出 | 34 | `ImageFormat.JPEG_R` |
| 色彩空间 | 34 | `ColorSpaceProfiles`、`SessionConfiguration.setColorSpace()` |
| 扩展 Postview / 进度 / 强度 | 34 | `isPostviewAvailable()`、`onCaptureProcessProgressed()`、`EXTENSION_STRENGTH` |
| 会话配置查询 | 35 | `CameraManager.getCameraDeviceSetup()`、`CameraDevice.CameraDeviceSetup` |
| 低光增强 AE | 35 | `CONTROL_AE_MODE_ON_LOW_LIGHT_BOOST_BRIGHTNESS_PRIORITY`、`CONTROL_LOW_LIGHT_BOOST_STATE` |
| 手动闪光强度 | 35 | `FLASH_STRENGTH_LEVEL`、`FLASH_*_STRENGTH_MAX_LEVEL` |
| 帧内镜头内参 | 35 | `STATISTICS_LENS_INTRINSICS_SAMPLES`、`LensIntrinsicsSample` |
| 混合 AE | 36 | `CONTROL_AE_PRIORITY_MODE` |
| 色温色调 | 36 | `COLOR_CORRECTION_MODE_CCT`、`COLOR_CORRECTION_COLOR_TEMPERATURE`/`_TINT` |
| 变焦方式声明 | 36 | `CONTROL_ZOOM_METHOD` |
| 夜景模式指示 | 36 | `EXTENSION_NIGHT_MODE_INDICATOR` |
| HEIC Ultra HDR / 10 位 4:2:2 | 36 | `ImageFormat.HEIC_ULTRAHDR`、`YCBCR_P210` |
| 动态照片 Intent | 36 | `MediaStore.ACTION_MOTION_PHOTO_CAPTURE(_SECURE)` |

## 6.12 适配清单与易错点

**三步判断法**（B 层实践）：

1. **版本门控**：常量/类是否存在由 API level 决定——`Build.VERSION.SDK_INT >= 30` 或 `@RequiresApi(30)`；直接在新类上写无门控代码会在低版本上抛 `NoClassDefFoundError`。
2. **能力查询**：API level 达标不代表设备支持——先查 characteristics 里的能力位/可用列表（`CONTROL_AVAILABLE_*`、`SCALER_AVAILABLE_*`、`REQUEST_AVAILABLE_CAPABILITIES_*`）。
3. **结果校验 + 降级**：请求下发后在 `CaptureResult` 里确认真的生效（如 `CONTROL_AE_MODE`、`SCALER_ROTATE_AND_CROP`、`CONTROL_LOW_LIGHT_BOOST_STATE`），没生效就降级（低光增强 → 夜景扩展 → 普通预览）。

| 常见误记 | 事实 |
|---|---|
| 变焦比例 `CONTROL_ZOOM_RATIO` 是 Android 13 的 | API 30（Android 11） |
| Camera Extensions（Camera2 接口）是 Android 14 的 | API 31（Android 12）；Android 14 增加的是 postview/进度/强度 |
| 闪光强度 `FLASH_STRENGTH_LEVEL` 与手电筒强度是同一批 | 手电筒强度 API 33；会话内手动闪光强度 API 35 |
| Ultra HDR 输出 `JPEG_R` 是 Android 15 的 | 格式本身是 API 34（Android 14）；媒体性能等级 35 才把它列为对设备的要求 |
| 会话配置查询是 Android 14 的 | `CameraDeviceSetup` 是 API 35；API 28 的 `CameraDevice.isSessionConfigurationSupported()` 需先打开相机 |
| 存在 `REQUEST_AVAILABLE_CAPABILITIES_HEAD_TRACKING`、`SessionConfiguration.getSessionConfigurationId()`、`CameraManager.registerCameraDeviceStateCallback()` 之类的公开 API | 均不存在于公开 SDK（`api-versions.xml` 与 AOSP 发布分支中查无此名，或仅为 `@hide`） |
| `TIMESTAMP_BASE_READOUT_SENSOR` 可用 | `@hide`（javadoc 注明 "do not use"），公开做法是 API 34 的 `setReadoutTimestampEnabled(true)` |

学习建议：先用 6.2 的总览表建立"哪一版主攻什么"的时间感，做适配时直接查 6.11 的总表定位 Key，再回到对应小节看"用之前要查什么"。面试高频集中在变焦比例、流用途、10 位输出、低光增强、会话配置查询这五处，配套练习见《Android_Camera_新特性面试题》。

<!-- ch6 done -->
