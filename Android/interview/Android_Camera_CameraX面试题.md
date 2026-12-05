# Android CameraX 面试题（Use Case / SessionConfig / 拍摄·预览·分析·录像 / 扩展与互操作）

> 依据《Android_Camera_接口文档》第 2 章整理：基础与架构、会话配置与能力查询、拍摄、预览与显示、分析、录像、扩展与 Camera2Interop，以及 1.4→1.7 的版本演进。API 签名以 AndroidX 仓库 `camera/<artifact>/api/` 的发布基线（1.4.0-beta03 … 1.7.0-rc01）为准；版本状态以 Google Maven 为准（`1.7.0` 已发布）。Camera2 侧的新 API 见《Android_Camera_新特性面试题》。
> 难度标注：★ 基础 / ★★ 中级 / ★★★ 高级（应用框架方向加分项）。

## 目录

- [一、基础与架构](#一基础与架构)
- [二、绑定、会话与能力查询](#二绑定会话与能力查询)
- [三、拍摄（ImageCapture）](#三拍摄imagecapture)
- [四、预览与显示](#四预览与显示)
- [五、分析（ImageAnalysis）](#五分析imageanalysis)
- [六、录像（VideoCapture / Recorder）](#六录像videocapture--recorder)
- [七、扩展、互操作与版本](#七扩展互操作与版本)
- [附录：与其它资料的对照](#附录与其它资料的对照)

---

## 一、基础与架构

### Q1. CameraX 与 Camera2 的关系？为什么说它不是新框架？ ★

CameraX 是 Camera2 的**封装库**，不是新的底层相机框架（→《接口文档》2.1）：默认实现由 `camera-camera2` 提供（入口 `Camera2Config`），最终仍走 `android.hardware.camera2` → HAL。它带来的是生命周期感知、Use Case 抽象、设备兼容性修复与跨版本一致性，而不是新的能力来源。

### Q2. Use Case 模型解决什么问题？四个 Use Case 各自职责？ ★

应用不再手工"配流、建会话、管请求"，而是声明"要预览 / 要拍照 / 要分析 / 要录像"，由 CameraX 协商分辨率、组合流、建会话。四个 Use Case：`Preview`（送显）、`ImageCapture`（拍照落盘或内存回调）、`ImageAnalysis`（帧交给应用分析）、`VideoCapture<T extends VideoOutput>`（录像，标准输出实现是 `Recorder`）。

### Q3. 同一相机的 Use Case 数量上限？分辨率协商优先级如何？ ★★

传统上限是 **3 个**；要同时绑更多（如预览 + 拍照 + 分析 + 录像 4 个），CameraX 会用 **StreamSharing** 把一条流共享给多个用例，代价是分辨率/性能下降（发布说明里的"4 个 UseCase（StreamSharing）"即指此）。分辨率协商优先级：**ImageCapture > Preview > ImageAnalysis**，VideoCapture 参与各自的组合协商（→《接口文档》2.1）。

### Q4. ProcessCameraProvider 的初始化为什么是异步的？如何优化？ ★★

初始化要枚举相机、探测能力（可能还要跑兼容性检查），所以 `ProcessCameraProvider.getInstance()` 返回 `ListenableFuture`（Kotlin 可用 1.4 起的 `awaitInstance()` 挂起函数）。优化手段：`CameraXConfig.Builder.setAvailableCamerasLimiter(selector)` 只保留需要的相机（省去前置枚举）、尽早发起初始化、复用一个 provider 实例。

### Q5. `bindToLifecycle` 的幂等性指什么？配置变化时该怎么做？ ★★

同一个 `LifecycleOwner` + 同一个 Use Case 再次绑定，等于**更新该 Use Case 的配置**（重新协商与建会话），不需要先 unbind；典型用法是屏幕旋转后更新 `setTargetRotation` 再重新 bind，或直接调用 Use Case 上的 setter。绑定本身必须在主线程调用。

### Q6. 重新 bind 与 unbind/unbindAll 的区别？ ★★

重新 bind 是"更新配置、保持使用"；`unbind(useCases...)` 只解绑指定用例（未绑定的忽略），`unbindAll()` 解绑全部并关闭相机。切换相机、离开页面但组件还需存活时才需要主动 unbind；生命周期结束由 CameraX 自动处理（`DESTROYED` 自动关闭）。

### Q7. CameraX 的 minSdk 是多少？1.5 之后有什么变化？ ★

1.4.x 及以前是 API 21；**1.5.0 起默认 minSdk 提高到 API 23**（1.5.0-rc01 的变更），并且 1.5.0-alpha05 起要求应用的 **compileSdk 35**。升级到 1.5+ 时这两项都要检查。

### Q8. `CameraXConfig` 能配置什么？初始化重试策略怎么用？ ★★

通过 `CameraXConfig.Provider`（Application 实现）或 `ProcessCameraProvider.configureInstance(...)` 一次性配置：`setAvailableCamerasLimiter`、`setCameraExecutor`、`setMinimumLoggingLevel`、`setCameraOpenRetryMaxTimeoutInMillisWhileResuming` 等。1.4 起还有实验性的 `setCameraProviderInitRetryPolicy(RetryPolicy)`：`RetryPolicy.onRetryDecisionRequested(ExecutionState)` 根据 `STATUS_CONFIGURATION_FAIL` / `STATUS_CAMERA_UNAVAILABLE` 等状态返回 `RetryConfig`（是否重试、间隔多久），预设 `DEFAULT` / `NEVER` / `RETRY_UNAVAILABLE_CAMERA`。

### Q9. CameraX 的兼容性修复来自哪里？为什么同一 API 在不同机型行为一致？ ★

`camera-camera2` 内部维护了大量 OEM 机型 workaround（发布说明里常见"排除了某机型有问题的 YUV 输出尺寸""修复某机型手电筒拍照失败"之类条目），并在设备实验室做兼容性测试。应用看到的是统一行为；代价是出问题时需要看 CameraX 的 release notes 与已知问题列表。

## 二、绑定、会话与能力查询

### Q10. `SessionConfig` 解决什么问题？与 `bindToLifecycle(owner, selector, useCases)` 的关系？ ★★

`SessionConfig` 把"用例 + ViewPort + CameraEffect + 帧率区间 + 必需/首选功能组"聚合为一份会话配置（1.5 引入，1.6 稳定），弥补了旧绑定方式只能表达"绑哪些用例"的不足；内核仍是同一个 bindToLifecycle，只是多了 `bindToLifecycle(owner, selector, sessionConfig)` 这个重载，并支持 `isBound(sessionConfig)` / `unbind(sessionConfig)`。

### Q11. 必需功能组与首选功能组的差别？不支持时分别怎样？ ★★★

- **必需**（`setRequiredFeatureGroup`）：任一功能不支持、或不能同时支持，**绑定时会抛 `IllegalArgumentException`**；顺序无关。
- **首选**（`setPreferredFeatureGroup`）：按列表顺序（越靠前优先级越高）**尽力满足**——不支持的跳过、继续看下一个，最终选出的集合通过 `setFeatureSelectionListener` 回调。

所以"不确定设备支不支持"的功能应放首选而不是必需。

### Q12. `isFeatureGroupSupported` 与 `isSessionConfigSupported` 是什么关系？为什么要先查询？ ★★

1.5 的 `CameraInfo.isFeatureGroupSupported(SessionConfig)` 在 1.6 改名为 `isSessionConfigSupported(SessionConfig)` 并支持任意 `SessionConfig`（发布说明明确写了这次重命名）。先查询的原因：避免必需功能不支持时在绑定时抛异常，也方便在 UI 上提前降级。

### Q13. 帧率区间怎么设置？为什么 `setTargetFrameRate` 不够？ ★★

`CameraInfo.getSupportedFrameRateRanges(sessionConfig)` 先查询"在这组会话配置下**保证支持**的区间"，再用 `SessionConfig.Builder.setFrameRateRange(Range)` 设置（1.5 的"确定性帧率"）。旧的 `setTargetFrameRate` 是尽力而为的协商参考值，不保证生效；新机制则是要么保证、要么在绑定时报错。

### Q14. 设置了 `SessionConfig.frameRateRange` 后，各 UseCase 还能设 `setTargetFrameRate` 吗？ ★★

不能。源码注释明确：设置了会话帧率后，任何 UseCase 再设 `setTargetFrameRate`（如 `Preview.Builder.setTargetFrameRate`、`VideoCapture.Builder.setTargetFrameRate`）都会导致绑定抛 `IllegalArgumentException`——两种方式二选一。

### Q15. 功能组里同一 `featureType` 设多个会怎样？ ★★★

功能有类型（`FEATURE_TYPE_DYNAMIC_RANGE` / `_FPS_RANGE` / `_VIDEO_STABILIZATION` / `_IMAGE_FORMAT` / `_RECORDING_QUALITY`）。同一类型设多个为**必需**会互相冲突（抛异常）；设为**首选**时只会按优先级选中一个。另外，可分组的功能不要再走旧的单独 API（例如又 `setDynamicRange` 又设 `HDR_HLG10`），否则配置可能冲突。

### Q16. `CameraProvider.getCameraInfo(selector, sessionConfig)` 什么时候必须用？ ★★

当会话配置会影响相机选择或能力时（最典型是 `ExtensionSessionConfig`：扩展会话可能对应不同的相机/流能力），单参数的 `getCameraInfo(selector)` 可能拿到不准确的 `CameraInfo`；此时要用带 `SessionConfig` 的版本（1.6）。

### Q17. 动态相机（USB）热插拔如何感知？ ★★

1.6 的 `CameraProvider.addCameraPresenceListener(executor, listener)`：`onCamerasAdded(Set<CameraIdentifier>)` / `onCamerasRemoved(Set<CameraIdentifier>)`；被移除相机上已绑定的 `Camera` 会进入 `CameraState.ERROR_CAMERA_REMOVED` 错误状态，需要解绑/重建。配合 `CameraSelector.of(CameraIdentifier...)` 直接按 ID 选相机。

### Q18. `CameraSelector.of(CameraIdentifier...)` 的用途？ ★

用 `CameraIdentifier`（可从 `CameraInfo.getCameraIdentifier()` 取）构造选择器，适合"记住上次使用的具体相机/外接相机"的场景，比按 lensFacing 过滤更精确（1.6）。

## 三、拍摄（ImageCapture）

### Q19. ImageCapture 有哪些输出格式？各自版本与限制？ ★★

`OUTPUT_FORMAT_JPEG`（默认）、`OUTPUT_FORMAT_JPEG_ULTRA_HDR`（1.4 实验 → 1.5 稳定）、`OUTPUT_FORMAT_RAW`（DNG，1.5）、`OUTPUT_FORMAT_RAW_JPEG`（JPEG + DNG 双输出，1.5）。是否支持要查 `ImageCapture.getImageCaptureCapabilities(cameraInfo).supportedOutputFormats`（有些设备标称支持 RAW，实际不可用，1.5 的修复就与此有关）。

### Q20. RAW+JPEG 双输出怎么拍？结果怎么区分？ ★★

用双输出的 `takePicture(jpegOptions, rawOptions, executor, callback)`；回调里用 `OutputFileResults.getImageFormat()` 判断本次回调对应哪种格式（两次 `onImageSaved`）。

### Q21. postview 是什么？解决什么体验问题？ ★★

长处理（夜景扩展）时，最终图要等几百毫秒到几秒；postview 让 CameraX 先回调一张低分辨率的 `Bitmap`（`onPostviewBitmapAvailable`）用于"先看到图"的占位/预览，最终图出来后再覆盖。支持与否查 `ImageCaptureCapabilities.isPostviewSupported()`，开启用 `setPostviewEnabled(true)` / `setPostviewResolutionSelector(...)`（1.4）。

### Q22. 屏幕闪光（FLASH_MODE_SCREEN）的工作原理？与 FLASH_MODE_AUTO 区别？ ★★★

前摄没有物理闪光灯时，用屏幕提亮补光（1.4）：`setFlashMode(FLASH_MODE_SCREEN)` + `setScreenFlash(ScreenFlash)`；每次拍摄 CameraX 调 `apply(expirationTimeMillis, listener)`（主线程），应用把界面变白/拉高亮度，完成后调 `listener.onCompleted()`，拍摄结束 CameraX 调 `clear()` 让应用复位。**语义类似 `FLASH_MODE_ON`（每次必触发），不是 AUTO**；`expirationTimeMillis` 是基于 `System.currentTimeMillis()` 的过期时刻（至少开始后 3 秒），防止界面一直卡在白屏。View 侧可用 `PreviewView.setScreenFlashWindow(Window)` 或 `ScreenFlashView`。

### Q23. 如何估计"按下快门到出图"的延迟？ ★★

`ImageCapture.getRealtimeCaptureLatencyEstimate()` → `ImageCaptureLatencyEstimate`（1.4）：`captureLatencyMillis`（捕获）+ `processingLatencyMillis`（处理，如夜景），未知时为 `UNDEFINED_*`（-1）。可用于决定快门动画时长或是否显示进度。

### Q24. `ImageInfo.getFlashState()` 有什么用？ ★

1.5 新增：从结果得知这张照片闪光灯是否真的亮了（`FlashState.FIRED` / `NOT_FIRED` / `UNAVAILABLE` / `UNKNOWN`）。用于 UI 提示或统计，避免"设了 AUTO 但实际没闪"的误判。

### Q25. `ImageCaptureException` 怎么拿错误码？常见错误码？ ★

`getImageCaptureError()`（不是 `getCode()`）。常量在 `ImageCapture` 上：`ERROR_UNKNOWN`（0）、`ERROR_FILE_IO`（1）、`ERROR_CAPTURE_FAILED`（2）、`ERROR_CAMERA_CLOSED`（3）、`ERROR_INVALID_CAMERA`（4）。

### Q26. Ultra HDR 图片怎么拍？与 10 位流的关系？ ★★★

`setOutputFormat(OUTPUT_FORMAT_JPEG_ULTRA_HDR)`，输出是内嵌增益图的 JPEG（`JPEG_R`）：8 位基础图兼容普通解码器，支持的设备按 HDR 显示。与 10 位"流"（`DynamicRange.HLG_10_BIT` 的预览/录像）不同：Ultra HDR 是**单文件静态图**；功能组里对应 `GroupableFeature.IMAGE_ULTRA_HDR`（1.5），扩展模式下 1.5 起也支持该格式。

## 四、预览与显示

### Q27. PreviewView 的两种实现模式与选择？ ★★

`PERFORMANCE`（底层 SurfaceView，直通、省电、低时延，不支持 View 级变换/圆角动画）与 `COMPATIBLE`（TextureView，可参与 View 变换但多一跳、开销大）。默认自动选择；需要动画/圆角/截图时选 COMPATIBLE（细节见《显示链路文档》4.2/4.3、5.5）。

### Q28. `SurfaceRequest` 的 provideSurface 回调何时触发？不提供 Surface 时怎么办？ ★★★

`request.provideSurface(surface, executor, consumer)` 的 consumer 在**相机不再使用该 Surface 之后**回调（`SurfaceRequest.Result.resultCode` 说明结果：`RESULT_SURFACE_USED_SUCCESSFULLY` / `RESULT_REQUEST_CANCELLED` / `RESULT_INVALID_SURFACE` 等），此时应用才能释放 Surface。无法提供 Surface 时调用 `request.willNotProvideSurface()`，否则相机会一直等；已提供的 Surface 失效时可用 `invalidate()` 通知；`addRequestCancellationListener` 用于清理资源。

### Q29. 预览镜像默认规则？`MIRROR_MODE_ON_FRONT_ONLY` 为什么推荐？ ★★

`MirrorMode`：`MIRROR_MODE_OFF` / `MIRROR_MODE_ON` / `MIRROR_MODE_ON_FRONT_ONLY`。推荐 `ON_FRONT_ONLY` 是因为它**与 PreviewView 的默认前置镜像行为一致**（自拍预览镜像、后摄不镜像），避免"预览是镜像的、录出来不是"的不一致。底层走 API 33 的 `OutputConfiguration.setMirrorMode`，低版本不生效（1.4 实验 → 1.7 稳定）。

### Q30. 预览防抖 CameraX 怎么开？与 Camera2 的对应关系？ ★★

先查 `Preview.getPreviewCapabilities(cameraInfo).isStabilizationSupported()`，再 `Preview.Builder.setPreviewStabilizationEnabled(true)`（1.4）；功能组形式是 `GroupableFeature.PREVIEW_STABILIZATION`（1.5，可与其他功能一起查询/启用）。底层对应 Camera2 的 `CONTROL_VIDEO_STABILIZATION_MODE_PREVIEW_STABILIZATION`。

### Q31. 10 位 HDR 预览怎么开？ ★★

`Preview.Builder.setDynamicRange(DynamicRange.HLG_10_BIT)`（1.3+），设备支持档位用 `CameraInfo.querySupportedDynamicRanges(setOf(...))`（1.4+）查询；录像侧同理由 `VideoCapture.Builder.setDynamicRange` 设置。

### Q32. `CameraController` / `LifecycleCameraController` 与手动组合 Use Case 的取舍？ ★★

`CameraController` 是"开箱即用"的封装：内部固定组合 Preview + ImageCapture + ImageAnalysis（可按需禁用），提供缩放/点按对焦/ pinch/拍照/录像等便捷方法；`LifecycleCameraController` 再包一层生命周期绑定（`bindToLifecycle(owner)`）。手动组合 Use Case 更灵活（自定义流组合、SessionConfig、效果、多摄并发）。1.7 起 `CameraController` 也支持 `setSessionConfig(...)` 与 `setAutoRotationEnabled(...)`，缩小了两者的能力差距。

### Q33. Compose 里怎么显示预览？`CameraXViewfinder` 的输入是什么？ ★★

`CameraXViewfinder(surfaceRequest, …)`（`camera-compose`，1.5；1.7 增手势参数）。输入是 `Preview.SurfaceProvider` 里拿到的 `SurfaceRequest`：`preview.setSurfaceProvider { request -> state.request = request }`，Compose 侧把 request 交给 `CameraXViewfinder`；`MutableCoordinateTransformer` 负责坐标变换（点按对焦），1.7 内置点按对焦/捏合缩放（`onTapToFocus`、`isPinchToZoomEnabled`、`onZoomRatioChanged`）与 `onStreamStateChanged`。

### Q34. 方向问题：`setTargetRotation`、`RotationProvider`、`setAutoRotationEnabled` 怎么配合？ ★★★

- `setTargetRotation`：告诉各 Use Case 目标旋转（照片写 Exif、视频写元数据、分析给 `rotationDegrees`）；
- `RotationProvider`（camera-view）：监听设备旋转并**考虑 rotate-and-crop**，把"显示方向"算对；
- 1.7 起可直接 `setAutoRotationEnabled(true)`（SessionConfig / HighSpeedVideoSessionConfig / ExtensionSessionConfig 的 Builder、`CameraController`），由 CameraX 监听设备旋转自动设置旋转角度，免去手写 `OrientationEventListener`。

### Q35. 传感器坐标→视图坐标怎么换算？ ★★★

三条路：`ImageInfo.getSensorToBufferTransformMatrix()`（结果 → 图像缓冲坐标）、`TransformationInfo.getSensorToBufferTransform()` / `hasCameraTransform()` / `isMirroring()`（预览的裁剪/旋转/镜像，配合 `setTransformationInfoListener`）、`PreviewView.getSensorToViewTransform()`（直接到 View 坐标）。做"人脸框叠加"时选与绘制层匹配的那一个，别自己拼旋转+镜像（1.4）。

### Q36. 屏幕闪光在 View 层怎么接？ ★

`PreviewView.setScreenFlashWindow(window)`（1.4，用窗口做白色遮罩）或使用 `ScreenFlashView`（`setController(cameraController)`）；`setScreenFlashOverlayColor(int)` 可调遮罩颜色。与 `ImageCapture.FLASH_MODE_SCREEN` 配套使用。

## 五、分析（ImageAnalysis）

### Q37. 背压策略怎么选？KEEP_ONLY_LATEST 与 BLOCK_PRODUCER 的行为差异？ ★★

`STRATEGY_KEEP_ONLY_LATEST`（默认）：消费慢时丢弃旧帧、只留最新，实时性最好（扫码/检测首选）；`STRATEGY_BLOCK_PRODUCER`：消费慢时阻塞上游，不丢帧但延迟累积（必须逐帧处理时用）。两者都要求及时 `close()`。

### Q38. 为什么必须 close ImageProxy？不 close 会怎样？ ★

`ImageProxy` 持有图像缓冲；不 close 会耗尽 ImageReader 的 buffer（`maxImages`），分析流"卡死"——表现为不再收到新帧。KEEP_ONLY_LATEST 下 `acquireLatestImage` 会关闭被跳过的帧，但取到的每一帧仍要自己 close。

### Q39. 输出格式 YUV/RGBA/NV21/PRIVATE 怎么选？ ★★

`OUTPUT_IMAGE_FORMAT_YUV_420_888`（默认，CPU 处理通用）、`RGBA_8888`（可直接转 Bitmap，部分推理引擎友好）、`NV21`（1.5，部分算法/编码器原生格式）、`PRIVATE`（1.7，GPU 侧分析，见 Q40）。CPU 侧处理优先 YUV 或 NV21；要交给 GPU 用 PRIVATE。

### Q40. GPU 分析怎么做？ ★★★

`ImageAnalysis.Builder.setOutputImageFormat(OUTPUT_IMAGE_FORMAT_PRIVATE)`（1.7），在 `Analyzer` 里用 `imageProxy.unwrapAs(HardwareBuffer::class.java)`（或等价的底层对象）拿到 `HardwareBuffer`，直接作为 OpenGL/Vulkan 纹理来源，避免 CPU 拷贝与格式转换。注意：`HardwareBuffer` 的格式/用法随设备而异，需按 `ImageReader.getUsage()/getHardwareBufferFormat()` 判断可用性。

### Q41. 如何保证分析帧与绘制帧对应？ ★★★

用时间戳对齐：`ImageProxy.getTimestamp()`（1.7 起也可 `imageProxy.getTimestamp()`）与 `OverlayEffect` 的 `Frame.getTimestampNanos()` 是同一时间基；`OverlayEffect.drawFrameAsync(timestampNanos)` 可显式请求"在指定时间戳的帧上执行绘制"。典型链路：ImageAnalysis 出结果 → 记下 timestamp → `drawFrameAsync(timestamp)` 把结果画到对应的预览帧上。

## 六、录像（VideoCapture / Recorder）

### Q42. VideoCapture 与 Recorder 的分工？QualitySelector 怎么用？ ★

`VideoCapture<T extends VideoOutput>` 只负责"相机流"；录制/编码/封装由 `VideoOutput` 实现完成，标准实现是 `Recorder`（`VideoCapture.withOutput(Recorder.Builder()...build())`）。画质用 `Recorder.Builder().setQualitySelector(QualitySelector.from(Quality.UHD, FallbackStrategy.higherQualityOrLowerThan(...)))` 声明，实际选中的用 `VideoCapture.getSelectedQuality()`（1.5）查询。

### Q43. 高速/慢动作怎么开？`HighSpeedVideoSessionConfig` 的约束？ ★★★

先用 `Recorder.getHighSpeedVideoCapabilities(cameraInfo)` 查高速能力，再构造 `HighSpeedVideoSessionConfig(videoCapture[, preview][, frameRateRange][, slowMotionEnabled])`（1.5 实验 → 1.6 稳定）作为 `SessionConfig` 绑定；帧率区间必须是 `CameraInfo.getSupportedFrameRateRanges(sessionConfig)` 的结果之一。慢动作通过 `setSlowMotionEnabled(true)` 让输出按慢速播放封装（120/240fps 拍摄）。

### Q44. 录像暂停/恢复、音画同步的注意点？ ★★

`Recording.pause()/resume()` 触发 `VideoRecordEvent.Pause/Resume`，暂停期间不计入 `RecordingStats.getRecordedDurationNanos()`；UI 用 `Status` 事件的 `RecordingStats`（时长、字节数）与 `AudioStats.getAudioAmplitude()`（1.4，音量条）。音画同步由 CameraX 内部基于时间戳处理，应用不要自己拼音频与视频。

### Q45. 1.6 迁移到 Media3 Muxer 带来什么？ ★★

`VideoCapture` 默认改用 Media3 Muxer（1.6）：视频处理/多路复用效率更高，且**录制中应用崩溃时文件不易损坏**（增强崩溃恢复）。对应用是透明的，但涉及自定义封装/特殊输出时要知道底层换了。

## 七、扩展、互操作与版本

### Q46. Jetpack Extensions 的两种用法？ ★★

- **旧法**：`ExtensionsManager.getInstanceAsync(context, cameraProvider)` → `isExtensionAvailable(selector, mode)` → `getExtensionEnabledCameraSelector(selector, mode)` 得到带扩展的 `CameraSelector` 再 bind（`getExtensionEnabledCameraSelector` 在 1.7 废弃）；
- **新法（1.6+，推荐）**：`ExtensionSessionConfig(mode, extensionsManager)` 作为 `SessionConfig` 绑定，可用 `isSessionConfigSupported()` 先查询；扩展模式取 `ExtensionMode.NIGHT/HDR/BOKEH/BEAUTY/FACE_RETOUCH/AUTO`。

### Q47. 扩展强度与 `ExtensionMode.AUTO` 的配合？ ★★

`ExtensionsManager.getCameraExtensionsInfo(cameraInfo)`（1.4）提供 `isExtensionStrengthAvailable()`、`getExtensionStrength()`、`isCurrentExtensionModeAvailable()`、`getCurrentExtensionMode()`（都是 `LiveData`）；`getCameraExtensionsControl(cameraControl).setExtensionStrength(0..100)` 调强度。`AUTO` 模式下设备自行选扩展，`getCurrentExtensionMode()` 告诉你实际生效的是哪种，UI 可据此显示"夜景/人像"等标识。

### Q48. Camera2Interop V1 有哪些入口？1.7 为什么废弃？V2 怎么分阶段？ ★★★

V1：`Camera2Interop.Extender`（挂在各 Builder 上塞请求参数）、`Camera2CameraControl.from(...)`（运行时改 CaptureRequestOptions）、`Camera2CameraInfo.from(...)`（读 characteristics）、`CaptureRequestOptions`。1.7 废弃它们，改为**按配置阶段**的四类配置器：`forUseCase`（UseCase 构建期，输出配置：流用途/动态范围/镜像/时间戳基准/物理相机）、`forSessionConfig`（会话期：session 参数、状态回调、色彩空间）、`forImageCapture`（拍照模板与回调）、`forCameraControl`（运行时 repeating 请求）——避免"一个 Extender 什么阶段都能改"带来的歧义。

### Q49. 用 CameraX 设置 Camera2 独有参数（流用途、时间戳基准、色彩空间）怎么做？ ★★★

走 Camera2Interop V2 / Kotlin DSL（→《接口文档》2.8.9）：

```kotlin
val preview = preview {
    camera2Interop { setStreamUseCase(CameraMetadata.SCALER_AVAILABLE_STREAM_USE_CASES_PREVIEW) }  // API 33+
}
val sessionConfig = sessionConfig(listOf(preview)) {
    camera2Interop { setColorSpace(ColorSpace.Named.DISPLAY_P3) }                                    // API 34+
}
```

运行时改参数用 `cameraControl.applyCamera2InteropAsync { setCaptureRequestOption(key, value) }`。注意 API level 门控（这些 Key 本身有版本要求）。

### Q50. 1.4→1.7 各版本最重要的变化？升级要注意什么？ ★★

1.4：10 位 HDR 全链路、实时效果、预览防抖、屏幕闪光、Kotlin 挂起函数；1.5：`SessionConfig`/Feature Group、高速录制、低光增强、RAW 输出，且 **minSdk 23 + compileSdk 35**；1.6：CameraPipe 堆栈、Media3 Muxer、`SessionConfig` 稳定、`ExtensionSessionConfig`、动态相机监听；1.7：Kotlin DSL、Camera2Interop V2、自动旋转、夜景指示、GPU 分析。升级注意：Android 17 上旧版（≤1.5.1）有动态范围崩溃，需 1.5.2+/1.6.0+；1.7 废弃了一批 V1 interop 与 `getExtensionEnabledCameraSelector`；Java 11 目标。

---

## 附录：与其它资料的对照

| 主题 | 本题集 | 深入资料 |
|---|---|---|
| CameraX 全量 API 与示例 | 全部 | 《Android_Camera_接口文档》第 2 章（含 2.8 版本演进） |
| Camera2 新 API（流用途/10 位/低光增强等） | Q10~Q15、Q30、Q49、Q50 | 《Android_Camera_新特性面试题》、《Android_Camera_接口文档》第 6 章 |
| 预览显示底层（SurfaceView/TextureView/BufferQueue） | Q27、Q28、Q35 | 《Android_Camera_显示链路文档》4.2/4.3/5.5 |
| 扩展的 OEM 实现（Basic/Advanced Extender） | Q46/Q47 | 《Android_Camera_学习文档》5.4 |
| 录像链路（Media3/编码/封装/音画同步） | Q42~Q45 | 《Android_Camera_录像链路文档》 |
| Camera2Interop 底层 Key 语义 | Q49 | 《Android_Camera_接口文档》第 1 章、第 6 章 |
