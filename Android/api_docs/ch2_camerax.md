# 第 2 章 CameraX（androidx.camera）

> 本文为分章源文件，供单章阅读；若与主文档不一致，以主文档最新版为准。

## 2.1 CameraX 概览

> 来源：[CameraX | Android Developers（Jetpack Release 页）](https://developer.android.google.cn/jetpack/androidx/releases/camera)

**定位**：CameraX 是 Jetpack 的相机库，官方描述为"利用该库，可以更轻松地向应用添加相机功能，并提供了很多兼容性修复和解决方法，有助于在众多设备上打造一致的开发者体验"。它不是新的底层框架，而是**对 Camera2 API 的封装**：默认实现由 `androidx.camera:camera-camera2` 提供（入口类 `Camera2Config`），最终仍通过 `android.hardware.camera2` 走 HAL。CameraX 带来的核心价值：

- **生命周期感知**：camera 与 `LifecycleOwner` 绑定，自动处理 open/start/stop/close，无需手写 Resume/Pause 逻辑；
- **Use Case 抽象**：把"预览、拍照、分析、录像"建模为四个 Use Case 类，应用声明需求即可，分辨率协商、stream 配置由 CameraX 决定；
- **设备兼容性**：内置大量 OEM 机型 workaround，官方维护设备实验室做兼容性测试；
- **向后兼容**：1.4.x 及以前最低支持 API 21，1.5.0 起默认 minSdk 提高到 API 23；比直接使用 Camera2（API 21+ 但行为碎片化）省心。

**四大 artifact 与周边库**（稳定版 1.7.0 已于 2026-11 发布到 Google Maven，上一稳定线为 1.6.x；版本时间线见 2.8.1）：

| Artifact | 包名 | 核心内容 | 职责 |
|---|---|---|---|
| `camera-core` | `androidx.camera.core`（含 `resolutionselector`、`featuregroup` 子包） | `Preview`、`ImageCapture`、`ImageAnalysis`、`CameraSelector`、`CameraXConfig`、`SessionConfig`、`UseCase`/`Camera`/`CameraControl`/`CameraInfo`、`SurfaceRequest`、`ViewPort` | Use Case 与公共基础设施 |
| `camera-camera2` | `androidx.camera.camera2`（含 `interop`） | `Camera2Config`、`Camera2Interop`（1.7 起以配置器工厂方法为主，旧 `Extender`/`Camera2CameraControl`/`Camera2CameraInfo` 已废弃） | Camera2 默认实现 + 互操作层 |
| `camera-lifecycle` | `androidx.camera.lifecycle` | `ProcessCameraProvider`、`LifecycleCameraProvider` | 绑定 lifecycle 的 provider |
| `camera-video` | `androidx.camera.video` | `VideoCapture`、`Recorder`、`Recording`、`PendingRecording`、`FileOutputOptions`/`MediaStoreOutputOptions`、`QualitySelector`、`VideoRecordEvent`、`HighSpeedVideoSessionConfig` | 视频录制 |
| `camera-view` | `androidx.camera.view` | `PreviewView`、`CameraController`、`LifecycleCameraController`、`ScreenFlashView` | UI 层封装 |
| `camera-effects` | `androidx.camera.effects` | `OverlayEffect`、`Frame` | 实时效果（水印/高亮叠加） |
| `camera-extensions` | `androidx.camera.extensions` | `ExtensionsManager`、`ExtensionSessionConfig`、`ExtensionMode` | OEM 厂商扩展（夜景/HDR/焦外/美颜/人脸修饰）的 Jetpack 封装 |
| `camera-compose` | `androidx.camera.compose` | `CameraXViewfinder` | Compose 取景器 |
| 其他（按需） | — | `camera-mlkit-vision`（MLKit 集成）、`camera-featurecombinationquery`（流/功能组合查询库，通常由 CameraX 内部使用） | 扩展能力 |

**Use Case 模型**：应用不直接创建 `CaptureSession`，而是构建若干 Use Case 实例，通过 `ProcessCameraProvider.bindToLifecycle()` 一次性绑定。同一 camera 同时最多绑定 3 个 Use Case；单次 bind 多个 Use Case 时，分辨率协商优先级为 **ImageCapture > Preview > ImageAnalysis**（VideoCapture 参与各自的组合协商）。常用组合：预览+拍照（Preview + ImageCapture）、预览+分析（Preview + ImageAnalysis）、预览+录像（Preview + VideoCapture）。

**与 Camera2 的关系和互操作（Camera2Interop）**：
- 正常使用无需接触 Camera2；需要 Camera2 独有参数时走 `androidx.camera.camera2.interop` 包；
- **V1 写法**（1.7 起废弃，仍可用）：`Camera2Interop.Extender` 挂在各 Use Case 的 `Builder` 上，往 `CaptureRequest` 里塞 Camera2 key（如 `CaptureRequest.CONTROL_AE_MODE`）；`Camera2CameraControl.from(cameraControl).setCaptureRequestOptions(...)` 运行时动态下发/合并 CaptureRequest options；`Camera2CameraInfo.from(cameraInfo).getCameraCharacteristic(...)` 读取底层 `CameraCharacteristics`；
- **V2 写法**（1.7 推荐）：`Camera2Interop.forUseCase { }` / `forSessionConfig { }` / `forImageCapture { }` / `forCameraControl { }` 四类配置器 + Kotlin DSL `camera2Interop { }`，按"构建期 / 会话配置期 / 拍照 / 运行时"分阶段配置，详见 2.8.9；
- 反向：`Camera2Config.defaultConfig()` 即 CameraX 的默认 Camera2 实现，用于 `CameraXConfig.Builder.fromConfig(...)`。

---

## 2.2 Preview

> 来源：[Preview | API reference | Android Developers](https://developer.android.google.cn/reference/androidx/camera/core/Preview)

**职责**：官方定义 "A use case that provides a camera preview stream for displaying on-screen."——向外提供一块可渲染预览流的 `Surface`。本身不落盘、不输出图像数据给应用消费，只负责把帧送进你提供的 Surface（典型消费者是 `camera-view` 的 `PreviewView`）。

**Preview.Builder 关键配置方法**：

| 方法 | 说明 |
|---|---|
| `setSurfaceProvider(SurfaceProvider)` | 阻塞版：设置接收 `SurfaceRequest` 的回调，回调在主线程执行，要求 `onSurfaceRequested()` 内**立即**调用 `request.provideSurface(...)` 并快速返回 |
| `setSurfaceProvider(Executor, SurfaceProvider)` | 非阻塞版（推荐）：回调在指定 Executor 上执行，`onSurfaceRequested` 可稍后异步 provide Surface |
| `setTargetRotation(int)` | 目标旋转，`ROTATION_0/90/180/270`；绑定后可随时调用更新 |
| `setResolutionSelector(ResolutionSelector)` | 1.3+ 的分辨率/宽高比选择入口（取代已废弃的 `setTargetResolution`/`setTargetAspectRatio`） |
| `setTargetFrameRate(Range<Integer>)` | 目标帧率区间（不保证生效，是协商参考值） |
| `setDynamicRange(DynamicRange)` | 动态范围，默认 SDR，可设 HDR（如 `DynamicRange.HLG_10_BIT`）；设备支持的档位用 `CameraInfo.querySupportedDynamicRanges(...)`（1.4+）查询 |
| `setMirrorMode(int)` | 镜像模式（1.4 实验 → 1.7 稳定）：`MirrorMode.MIRROR_MODE_OFF` / `_ON` / `_ON_FRONT_ONLY`；底层走 API 33 的 `OutputConfiguration.setMirrorMode`，低版本不生效 |
| `setPreviewStabilizationEnabled(boolean)` | 1.4+ 预览防抖；设备是否支持需查 `Preview.getPreviewCapabilities(cameraInfo).isStabilizationSupported()` |

**Preview.SurfaceProvider 与 SurfaceRequest**（Preview 的核心回调机制）：

```kotlin
preview.setSurfaceProvider { request ->          // onSurfaceRequested(SurfaceRequest)
    val surface = ...                            // 例如由 PreviewView/SurfaceTexture 提供
    request.provideSurface(surface, executor) { result ->   // provideSurface(Surface, Executor, Consumer<Result>)
        // 回调时相机已不再使用该 surface（result.resultCode 说明结果），此时才能释放它
    }
    // 无法提供 Surface 时：调用 request.willNotProvideSurface()，否则相机流会一直等待
}
```

- `SurfaceRequest` 关键成员：`getResolution()`（协商出的分辨率）、`getDynamicRange()`、`provideSurface(Surface, Executor, Consumer<SurfaceRequest.Result>)`（结果码如 `RESULT_SURFACE_USED_SUCCESSFULLY` / `RESULT_REQUEST_CANCELLED` / `RESULT_INVALID_SURFACE`）、`willNotProvideSurface()`（无法提供时通知）、`invalidate()`（已提供的 Surface 不再有效）、`addRequestCancellationListener(Executor, Runnable)`（请求被取消时清理资源）、`setTransformationInfoListener(Executor, listener)`（裁剪/旋转/镜像变化）。
- 使用 `PreviewView` 时无需手写：`previewView.surfaceProvider` 直接传给 `setSurfaceProvider`。

**输出/查询**：`getResolutionInfo()` 返回 `ResolutionInfo`（`getResolution()` / `getRotationDegrees()` / `getCropRect()`），用于查询当前实际生效的分辨率与旋转裁剪信息。

---

## 2.3 ImageCapture

> 来源：[ImageCapture | API reference | Android Developers](https://developer.android.google.cn/reference/androidx/camera/core/ImageCapture)

**职责**：官方定义 "A use case that allows the application to take a picture and save image to file."——提供拍照能力与简化的相机控制，管理底层 camera 与 capture session，把 JPEG（或 RAW/JPEG_R）数据落盘或以内存形式回调。是三个 Use Case 中分辨率协商优先级最高的。

**关键常量**：

| 常量 | 含义 |
|---|---|
| `CAPTURE_MODE_MAXIMIZE_QUALITY`（默认） | 最大化画质，可能引入额外帧以优化曝光，延迟较高 |
| `CAPTURE_MODE_MINIMIZE_LATENCY` | 最小化快门延迟（配合 ZSL 思路，牺牲少量画质） |
| `FLASH_MODE_OFF` / `FLASH_MODE_ON` / `FLASH_MODE_AUTO` | 闪光灯模式；注意与 `CameraControl.enableTorch()`（持续常亮）区分 |
| `FLASH_MODE_SCREEN` | 1.4+ 屏幕闪光：前摄无闪光灯时用屏幕提亮，配合 `setScreenFlash(ScreenFlash)` |
| `OUTPUT_FORMAT_JPEG`（默认）/ `OUTPUT_FORMAT_JPEG_ULTRA_HDR` / `OUTPUT_FORMAT_RAW`（DNG）/ `OUTPUT_FORMAT_RAW_JPEG`（JPEG + DNG 双输出） | 输出格式：JPEG 与 JPEG_ULTRA_HDR 自 1.4（1.5 转稳定），RAW 系列为 1.5+ |

**ImageCapture.Builder 关键配置方法**：

| 方法 | 说明 |
|---|---|
| `setCaptureMode(int)` | 画质优先 / 延迟优先 |
| `setFlashMode(int)` | 闪光灯模式 |
| `setTargetRotation(int)` | 目标旋转，决定照片 Exif 旋转元数据，绑定后可更新 |
| `setJpegQuality(int)` | JPEG 压缩质量 1~100 |
| `setResolutionSelector(ResolutionSelector)` | 分辨率/宽高比选择 |
| `setOutputFormat(int)` | 选择 `OUTPUT_FORMAT_JPEG` / `_JPEG_ULTRA_HDR` / `_RAW` / `_RAW_JPEG`；是否支持查 `ImageCapture.getImageCaptureCapabilities(cameraInfo).supportedOutputFormats` |
| `setScreenFlash(ScreenFlash)` | 1.4+ 屏幕闪光时的 UI 回调（见 2.8.3） |
| `setPostviewEnabled(boolean)` / `setPostviewResolutionSelector(ResolutionSelector)` | 1.4+ postview：最终图出来前先回一张低分辨率位图 |
| `setViewPort(ViewPort)` | 与其他 Use Case 共享同一裁剪视口 |

**takePicture 两个重载（核心 API）**：

```kotlin
// 方式一：落盘（File / MediaStore / Uri），最常用
imageCapture.takePicture(
    ImageCapture.OutputFileOptions.Builder(file).build(),
    executor,
    object : ImageCapture.OnImageSavedCallback {
        override fun onImageSaved(results: ImageCapture.OutputFileResults) { /* results.savedUri */ }
        override fun onError(exception: ImageCaptureException) { /* 按错误码处理 */ }
    })

// 方式二：内存回调，返回 ImageProxy（应用自行处理、必须 close()）
imageCapture.takePicture(executor, object : ImageCapture.OnImageCapturedCallback() {
    override fun onCaptureSuccess(image: ImageProxy) { image.use { /* JPEG buffer */ } }
    override fun onError(exception: ImageCaptureException) { }
})
```

除这两个重载外，1.5+ 还有 **RAW + JPEG 双输出重载** `takePicture(jpegOptions, rawOptions, executor, callback)`（结果用 `OutputFileResults.getImageFormat()` 区分两种格式），以及 Kotlin 挂起函数版本 `imageCapture.takePicture(...)`（1.4+，见 2.8.3）。

**关键回调 / 输出类**：

| 类型 | 关键成员 | 说明 |
|---|---|---|
| `OnImageSavedCallback` | `onImageSaved(OutputFileResults)`、`onError(ImageCaptureException)` | 落盘回调；`OutputFileResults.getSavedUri()` 返回保存位置 |
| `OnImageCapturedCallback` | `onCaptureSuccess(ImageProxy)`、`onError(ImageCaptureException)` | 内存回调；拿到的 `ImageProxy` 用完必须 `close()` |
| 两者共有的体验类回调（1.4+） | `onCaptureStarted()`、`onCaptureProcessProgressed(int progress)`、`onPostviewBitmapAvailable(Bitmap postview)` | 快门时刻、扩展处理进度、postview 占位图；是否支持查 `ImageCaptureCapabilities.isCaptureProcessProgressSupported()` / `isPostviewSupported()` |
| `ImageCaptureException` | `getImageCaptureError()`、`getCause()` | 错误码（如 `ImageCapture.ERROR_CAMERA_CLOSED`、`ERROR_FILE_IO`）+ 原因 |
| `OutputFileOptions.Builder` | 构造参数分别接受 `File`、`OutputStream`、`(ContentResolver, Uri, ContentValues)`；`setMetadata(Metadata)`、`build()` | Metadata 可写入 GPS（`setLocation`）、水平镜像标记等 |
| `ImageProxy` | `getPlanes()`、`getImageInfo().rotationDegrees`、`getFormat()` | 照片数据包装；旋转信息主要靠 Exif + rotationDegrees |

**运行时控制**：`getTargetRotation()` / `setTargetRotation(int)` 可在绑定后随时更新（典型做法是监听 `OrientationEventListener`）；`getResolutionInfo()` 查询实际生效分辨率；`setFlashMode` / `setCaptureMode` 等也提供了运行时 setter/getter。

---

## 2.4 ImageAnalysis

> 来源：[ImageAnalysis | API reference | Android Developers](https://developer.android.google.cn/reference/androidx/camera/core/ImageAnalysis)

**职责**：官方定义 "A use case that provides CPU accessible images for the application to perform image analysis on, by default in YUV_420_888 format."——把相机帧以可编程访问的图像流交给应用做分析（机器学习、扫码、实时滤镜输入等）。默认分辨率 640x480（分析场景通常不需要高分辨率）。

**关键常量（背压与格式）**：

| 常量 | 含义 |
|---|---|
| `BackpressureStrategy.STRATEGY_KEEP_ONLY_LATEST`（默认） | 处理不过来时只保留最新一帧，旧帧丢弃（推荐，实时性最好） |
| `BackpressureStrategy.STRATEGY_BLOCK_PRODUCER` | 处理不过来时阻塞上游产出（保证不丢帧，但延迟会累积） |
| `OutputImageFormat.OUTPUT_IMAGE_FORMAT_YUV_420_888`（默认） | 输出 YUV_420_888（标准分析格式） |
| `OutputImageFormat.OUTPUT_IMAGE_FORMAT_RGBA_8888` | 输出 RGBA，可直接转 Bitmap（部分推理引擎/ML Kit 更友好） |
| `OutputImageFormat.OUTPUT_IMAGE_FORMAT_NV21` | 1.5+ 输出 NV21 |
| `OutputImageFormat.OUTPUT_IMAGE_FORMAT_PRIVATE` | 1.7+ 输出 PRIVATE 格式（`HardwareBuffer`），面向 OpenGL/Vulkan 的 GPU 分析，见 2.8.4 |

**ImageAnalysis.Builder 关键配置方法**：

| 方法 | 说明 |
|---|---|
| `setBackpressureStrategy(int)` | 背压策略 |
| `setOutputImageFormat(int)` | YUV、RGBA，1.5 起另有 NV21，1.7 起有 PRIVATE |
| `setTargetRotation(int)` | 目标旋转（影响 `ImageInfo.rotationDegrees`） |
| `setResolutionSelector(ResolutionSelector)` | 分辨率/宽高比选择 |
| `setOutputImageRotationEnabled(boolean)` | 1.2+ 由 CameraX 直接旋转图像缓冲（`rotationDegrees` 变为 0），省去应用侧旋转 |

**setAnalyzer 与 Analyzer（核心回调）**：

```kotlin
val analysis = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .build()
analysis.setAnalyzer(executor) { imageProxy ->      // Analyzer.analyze(ImageProxy)
    try {
        val rotation = imageProxy.imageInfo.rotationDegrees
        // ... 分析 planes / buffer（例如送入 ML 模型）
    } finally {
        imageProxy.close()                          // 必须关闭，否则帧流会停止
    }
}
```

- `setAnalyzer(Executor, Analyzer)`：在指定 Executor 上回调；只保留这一个双参数版本。
- `ImageAnalysis.Analyzer` 接口只有一个方法 `analyze(ImageProxy imageProxy)`。
- **必须**在处理完成后调用 `imageProxy.close()`；否则按 KEEP_ONLY_LATEST 策略后续帧无法送达，表现为"分析流卡死"。

**ImageProxy 常用方法**：`getWidth()` / `getHeight()`、`getPlanes()`（各平面 buffer、rowStride、pixelStride）、`getFormat()`、`getImageInfo()`（`getRotationDegrees()`、`getTimestamp()`，1.4 起有 `getSensorToBufferTransformMatrix()`，1.5 起有 `getFlashState()`），以及 `close()`。`getImage()`（直接拿 `android.media.Image`）属实验性 API（`@ExperimentalGetImage`），建议统一走 `ImageProxy` 抽象；1.7 起可用 `unwrapAs(Image::class.java)` 取底层对象。

---

## 2.5 VideoCapture

> 来源：[VideoCapture | API reference | Android Developers](https://developer.android.google.cn/reference/androidx/camera/video/VideoCapture)

**职责**：官方定义 "A use case that provides camera stream suitable for video application."——为录像提供相机流。它是一个泛型类 `VideoCapture<T extends VideoOutput>`，本身只负责"流"，**录制/编码逻辑委托给 `VideoOutput` 实现**（标准实现是 `androidx.camera.video.Recorder`），因此录像的输出选项、暂停恢复、事件监听都在 `Recorder`/`Recording` 一侧。

**创建方式（静态工厂）**：

```kotlin
val videoCapture = VideoCapture.withOutput(Recorder.Builder().build())  // 返回 VideoCapture<Recorder>
val recorder: Recorder = videoCapture.output                            // getOutput() 取回 VideoOutput
```

**VideoCapture.Builder 关键配置方法**：

| 方法 | 说明 |
|---|---|
| `setTargetRotation(int)` | 目标旋转；对 Recorder 的最终旋转策略：写入视频元数据、直接旋转内容或两者结合 |
| `setDynamicRange(DynamicRange)` | 动态范围，默认 SDR；HDR 录制用 `HDR_UNSPECIFIED_10_BIT`，支持范围可经 `VideoCapabilities.getSupportedDynamicRanges()` 查询 |
| `setMirrorMode(int)` | 镜像模式：`MIRROR_MODE_OFF` / `MIRROR_MODE_ON` / `MIRROR_MODE_ON_FRONT_ONLY`（推荐后者：与 Preview 默认镜像行为一致） |
| `setTargetFrameRate(Range<Integer>)` | 目标帧率区间（协商参考值，不保证生效） |
| `setVideoStabilizationEnabled(boolean)` | 1.4+ 视频防抖；启用前建议查 `isStabilizationSupported()` |

注意：录像输出质量不在这里配置，而是由 `Recorder.Builder().setQualitySelector(QualitySelector.from(Quality.HD))` 控制；`getSelectedQuality()`（1.5+）可查询实际选中的 `Quality`。`HighSpeedVideoSessionConfig`、画质功能组（`GroupableFeatures.UHD_RECORDING` 等）与编码格式 API 见 2.8.5；完整录像链路见《录像链路文档》。

**录制流程（Recorder / PendingRecording / Recording）**：

```kotlin
// 1. 准备输出选项：存到 MediaStore 或 File
val outputOptions = MediaStoreOutputOptions.Builder(context.contentResolver,
        MediaStore.Video.Media.EXTERNAL_CONTENT_URI).build()
// 2. 准备录制（PendingRecording），带音频需 RECORD_AUDIO 权限
val pendingRecording = videoCapture.output
    .prepareRecording(context, outputOptions)
    .withAudioEnabled()
// 3. 启动，监听 VideoRecordEvent
val recording: Recording = pendingRecording.start(executor) { event: VideoRecordEvent ->
    when (event) {
        is VideoRecordEvent.Start -> { /* 录制开始 */ }
        is VideoRecordEvent.Status -> { /* recordingStats: 时长/大小 */ }
        is VideoRecordEvent.Finalize -> {
            if (!event.hasError()) { /* event.outputResults.outputUri */ }
        }
    }
}
// 4. 运行时控制
recording.pause(); recording.resume()
recording.stop()        // 正常结束（触发 Finalize 事件并落盘）
```

**运行时控制**：`getTargetRotation()` / `setTargetRotation(int)` 绑定后可更新；`getResolutionInfo()` 查询当前分辨率（可能随所选 Quality 动态变化）。常用 bind 组合为 `Preview + VideoCapture`（可再加 `ImageCapture` 做录像中拍照）。

---

## 2.6 ProcessCameraProvider、CameraSelector 与 CameraXConfig

> 来源：[ProcessCameraProvider | API reference](https://developer.android.google.cn/reference/androidx/camera/lifecycle/ProcessCameraProvider)、[CameraSelector | API reference](https://developer.android.google.cn/reference/androidx/camera/core/CameraSelector)、[CameraXConfig | API reference](https://developer.android.google.cn/reference/androidx/camera/core/CameraXConfig)

### 2.6.1 ProcessCameraProvider

官方定义："A singleton which can be used to bind the lifecycle of cameras to any LifecycleOwner within an application's process."——进程级单例，把 camera 及 Use Case 的生命周期与任意 `LifecycleOwner` 绑定，是**应用标准入口**（实现自 `CameraProvider` 接口）。

| 方法 | 签名要点 | 说明 |
|---|---|---|
| `getInstance(Context)` | `static ListenableFuture<ProcessCameraProvider>` | 异步初始化并获取 provider；Kotlin 中常用 `.await()`（`ListenableFuture.await()`） |
| `bindToLifecycle(owner, selector, UseCase...)` | `@MainThread`，返回 `Camera` | 核心方法：把若干 Use Case 绑到 LifecycleOwner；owner 处于 `STARTED` 即开流，回退自动 stop/close |
| `bindToLifecycle(owner, selector, UseCaseGroup)` | `@MainThread` | Use Case 组绑定，组内共享 `ViewPort`/`CameraEffect` 等，保证取景一致 |
| `bindToLifecycle(List<SingleCameraConfig>)` | `@MainThread`，返回 `ConcurrentCamera` | 1.3+ 并发双摄（组合需匹配 `getAvailableConcurrentCameraInfos()`） |
| `unbind(UseCase...)` | `@MainThread` | 解绑指定 Use Case；未绑定的会被忽略 |
| `unbindAll()` | `@MainThread` | 解绑全部 Use Case 并关闭相机 |
| `isBound(UseCase)` | `boolean` | 判断 Use Case 是否仍在绑定 |
| `getAvailableCameraInfos()` | `List<CameraInfo>` | 当前可用相机信息；`CameraInfo.getCameraSelector()` 可反查选择器 |
| `hasCamera(CameraSelector)` | `boolean` | 是否存在满足条件的相机（绑定前检查） |
| `getCameraInfo(CameraSelector)` | `CameraInfo` | 按选择器解析出将要绑定的 `CameraInfo`；1.4 起无需绑定即可查询 |
| `bindToLifecycle(owner, selector, SessionConfig)` | 返回 `Camera`；1.5 实验 → 1.6 稳定 | 以会话配置为单位绑定：帧率、效果、功能组集中声明，绑定前可用 `CameraInfo.isSessionConfigSupported()` 查询，详见 2.8.2 |
| `isBound(SessionConfig)` / `unbind(SessionConfig)` | — | 按会话配置查询/解绑（同上版本） |
| `getCameraInfo(CameraSelector, SessionConfig)` | `CameraInfo`，1.6 | 会话配置会影响相机选择时（如扩展会话）取对应的 `CameraInfo` |
| `addCameraPresenceListener(Executor, CameraPresenceListener)` / `removeCameraPresenceListener(...)` | 1.6 | 动态相机（USB/外接）增删监听，详见 2.8.6 |
| `configureInstance(CameraXConfig)` | `static`，1.4+ 实验性 | 不便继承 `Application` 时（如库代码）的一次性预配置 |

**绑定规则要点**：所有 bind/unbind 必须在**主线程**调用（否则 `IllegalStateException`）；同一 Use Case 不能同时绑定两个 Lifecycle；单个 camera 最多 3 个 Use Case；用不同 selector 解析到不同 camera 再绑同一 owner 会抛异常；重新 bind 同一 UseCase 即更新其配置。

### 2.6.2 CameraSelector

官方定义："A set of requirements and priorities used to select a camera or return a filtered set of cameras."——声明式选相机。

| 常量 / 方法 | 说明 |
|---|---|
| `DEFAULT_BACK_CAMERA` / `DEFAULT_FRONT_CAMERA` | 预置的后置 / 前置选择器（最常用） |
| `LENS_FACING_FRONT = 0` / `LENS_FACING_BACK = 1` | lensFacing 常量 |
| `LENS_FACING_EXTERNAL = 2` | 外置相机（实验性，`@ExperimentalLensFacing`，行为依赖厂商） |
| `Builder.requireLensFacing(int)` | 要求指定朝向；多次调用是叠加条件而非覆盖 |
| `Builder.addCameraFilter(CameraFilter)` | 自定义过滤器（可基于 Camera2 characteristics 挑相机）；多个 filter 依添加顺序生效，取首个命中结果 |
| `Builder.setPhysicalCameraId(String)` | 1.4+ 选择逻辑多摄中的某个物理摄像头（如超广角） |
| `filter(List<CameraInfo>)` | 对传入列表按 filter 过滤，例如"取出所有后置相机" |
| `of(CameraIdentifier...)` | 1.6+ 用 `CameraIdentifier` 构造选择器（配合 `CameraInfo.getCameraIdentifier()`、动态相机监听） |

### 2.6.3 CameraXConfig

官方定义："A configuration for adding implementation and user-specific behavior to CameraX."——初始化配置，作用于 provider 的整个生命周期。

**配置途径**（二选一，不配置则使用默认值）：
1. 继承 `Application` 并实现 `CameraXConfig.Provider`，返回 `getCameraXConfig()`；
2. 库代码场景：首次 `getInstance()` 前调用 `ProcessCameraProvider.configureInstance(config)`（实验性）。

| `CameraXConfig.Builder` 方法 | 说明 |
|---|---|
| `fromConfig(Camera2Config.defaultConfig())` | 以 Camera2 默认实现为基底（固定写法） |
| `setAvailableCamerasLimiter(CameraSelector)` | 限定可用相机（如只要后置可显著缩短初始化时间，省去前置枚举） |
| `setCameraExecutor(Executor)` | 驱动 camera 栈的线程池（不设则用内部默认） |
| `setSchedulerHandler(Handler)` | 内部任务调度 Handler（一般无需设置） |
| `setMinimumLoggingLevel(int)` | 最低日志级别（默认 DEBUG；release 建议设 ERROR） |
| `setCameraOpenRetryMaxTimeoutInMillisWhileResuming(long)` | 1.4+ 前台恢复时反复尝试打开相机的超时 |
| `setCameraProviderInitRetryPolicy(RetryPolicy)` | 1.4+ 实验：provider 初始化失败（相机不可用/配置失败）时的重试策略，详见 2.8.6 |
| `build()` | 生成不可变 `CameraXConfig` |

```kotlin
class MyApplication : Application(), CameraXConfig.Provider {
    override fun getCameraXConfig(): CameraXConfig =
        CameraXConfig.Builder.fromConfig(Camera2Config.defaultConfig())
            .setMinimumLoggingLevel(Log.ERROR)
            .build()
}
```

---

## 2.7 典型使用流程

> 来源：[ProcessCameraProvider | API reference | Android Developers](https://developer.android.google.cn/reference/androidx/camera/lifecycle/ProcessCameraProvider)

标准流程：**加依赖 → 初始化 provider → 构建 Use Case → bindToLifecycle → 运行时操作（拍照/分析/录像）→ unbind（或交由 lifecycle 自动管理）**。

```kotlin
// ── 0. 依赖（build.gradle.kts，版本以官方 release 页为准）──
// val cameraxVersion = "1.7.0" // 示例：稳定版（发布时间线见 2.8.1）
// implementation("androidx.camera:camera-core:${cameraxVersion}")
// implementation("androidx.camera:camera-camera2:${cameraxVersion}")   // Camera2 实现
// implementation("androidx.camera:camera-lifecycle:${cameraxVersion}")
// implementation("androidx.camera:camera-view:${cameraxVersion}")      // PreviewView

class CameraFragment : Fragment() {
    private lateinit var imageCapture: ImageCapture

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        // ── 1. 初始化：异步获取 ProcessCameraProvider ──
        val cameraProviderFuture = ProcessCameraProvider.getInstance(requireContext())
        cameraProviderFuture.addListener({
            val cameraProvider = cameraProviderFuture.get()   // 或 await()（suspend）

            // ── 2. 构建 Use Case ──
            val preview = Preview.Builder().build().also {
                it.setSurfaceProvider(previewView.surfaceProvider)  // PreviewView 提供的 provider
            }
            imageCapture = ImageCapture.Builder()
                .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
                .setTargetRotation(previewView.display.rotation)
                .build()

            // ── 3. 绑定到 lifecycle（主线程；STARTED 即开流）──
            val camera = cameraProvider.bindToLifecycle(
                viewLifecycleOwner,
                CameraSelector.DEFAULT_BACK_CAMERA,
                preview, imageCapture
            )
            // camera.cameraControl 可做 zoom / focus / torch 等运行时操作

            // ── 4. 拍照（点击快门时调用）──
            takePhoto()

            // ── 5. 解绑（通常交给 lifecycle 自动处理，离开页面时调用更稳妥）──
            // cameraProvider.unbindAll()
        }, ContextCompat.getMainExecutor(requireContext()))
    }

    private fun takePhoto() {
        val file = File(requireContext().filesDir, "capture_${System.currentTimeMillis()}.jpg")
        val options = ImageCapture.OutputFileOptions.Builder(file).build()
        imageCapture.takePicture(options, ContextCompat.getMainExecutor(requireContext()),
            object : ImageCapture.OnImageSavedCallback {
                override fun onImageSaved(results: ImageCapture.OutputFileResults) {
                    // results.savedUri
                }
                override fun onError(exception: ImageCaptureException) {
                    // 按 exception.errorCode 处理
                }
            })
    }
}
```

流程要点小结：
1. **初始化是异步的**：`getInstance()` 返回 `ListenableFuture`，完成前不可 bind；初始化成本可用 `setAvailableCamerasLimiter` 降低；
2. **bind 是幂等入口**：配置变化时直接重新 `bindToLifecycle` 即可更新，不必手动 unbind；
3. **生命周期自动管理**：Fragment/Activity 进入 `STARTED` 自动恢复、`DESTROYED` 自动关闭；主动停止（如切换相机）才调 `unbind`/`unbindAll`；
4. **目标旋转**：屏幕方向变化时应更新各 Use Case 的 `setTargetRotation`，否则照片/视频方向可能不对；
5. **回调线程自选**：`takePicture`、`startRecording`、`setAnalyzer` 均要求显式传 `Executor`。

---

## 2.8 版本演进：CameraX 1.4 → 1.7 新增能力

> 来源：[CameraX 发布说明](https://developer.android.google.cn/jetpack/androidx/releases/camera)、[SessionConfig](https://developer.android.google.cn/reference/androidx/camera/core/SessionConfig)、[ExtensionsManager](https://developer.android.google.cn/reference/androidx/camera/extensions/ExtensionsManager)、[Camera2Interop](https://developer.android.google.cn/reference/androidx/camera/camera2/interop/Camera2Interop)。各 API 的"首发版本"以 AndroidX 仓库 `camera/<artifact>/api/` 下的发布基线签名（1.4.0-beta03、1.5.0-beta02、1.6.0-rc01、1.7.0-rc01）逐项比对为准；版本状态以 Google Maven 为准（`1.7.0` 已发布，官方发布说明页截至 1.7.0-rc01）。延伸文档简称：《学习文档》= `Android_Camera_学习文档.md`，《录像链路文档》= `Android_Camera_录像链路文档.md`。

### 2.8.1 版本时间线与兼容性

| 版本线 | 首发 / 最新 | 要点（官方发布说明） |
|---|---|---|
| 1.4.x | 1.4.0（2024-10-30）/ 1.4.2（2025-03-26） | **10 位 HDR** 主打（HLG、10 位 HEVC、UltraHDR 图片、HDR 视频预览与能力查询）；实时效果（`OverlayEffect`）；预览防抖；屏幕闪光（`FLASH_MODE_SCREEN`）；Kotlin 扩展（`takePicture`、`awaitInstance` 挂起函数）；`CameraController` 视频配置；扩展强度/当前模式；快门声音 API |
| 1.5.x | 1.5.0（2025-09-10）/ 1.5.3（2026-01-28） | **`SessionConfig` + Feature Group**（HLG / UltraHDR / 60 FPS / 预览防抖的组合查询与配置）；确定性帧率；高速与慢动作录制（`HighSpeedVideoSessionConfig`）；低光增强；手电筒强度；DNG（RAW）与 JPEG+DNG 输出；ImageAnalysis 的 NV21 输出；扩展支持 UltraHDR |
| 1.6.x | 1.6.0（2026-03-25）/ 1.6.2（2026-08-26） | 迁移到统一的高性能相机堆栈 **CameraPipe**（Pixel 相机同款）；`VideoCapture` 默认集成 **Media3 Muxer**；`SessionConfig`、`HighSpeedVideoSessionConfig` 转为稳定 API；`ExtensionSessionConfig`；`isSessionConfigSupported()`；`CameraPresenceListener` 动态相机增删 |
| 1.7.x | 1.7.0（Google Maven 2026-11 发布；发布说明页最新为 1.7.0-rc01，2026-10-21） | **Kotlin DSL 构建器**（`preview { }` 等）；**Camera2Interop V2**（旧 `Camera2Interop.Extender` 等废弃）；`setAutoRotationEnabled`；Compose 取景器内置捏合缩放/点按对焦手势；夜景模式指示；`OUTPUT_IMAGE_FORMAT_PRIVATE`（GPU 分析）；并发相机合成样式（圆角/边框/z 序）；QHD 画质与编码格式 API |

兼容性要点：

- **minSdk**：1.5.0 起默认 minSdk 由 API 21 提高到 **API 23**；1.5.0-alpha05 起需要 compileSdk 35。
- **Android 17 兼容**：设备公开了 CameraX 不认识的新动态范围档位时，`bindToLifecycle()` 可能抛 `NullPointerException` / `IllegalArgumentException`——1.5 线需升到 **1.5.2**，1.6 线自 1.6.0 起已修复。
- **字节码**：1.7.0 起 library 以 Java 11 为目标（类文件版本 55），旧工具链可能需要脱糖。
- **API 迁移**：1.7 废弃 `Camera2Interop.Extender`、`Camera2CameraControl`、`Camera2CameraInfo`、`CaptureRequestOptions` 与 `ExtensionsManager.getExtensionEnabledCameraSelector()`。

### 2.8.2 SessionConfig 与 Feature Group（1.5 引入，1.6 转稳定）

**解决的问题**：`bindToLifecycle(owner, selector, useCases...)` 只能表达"绑哪些用例"，帧率、效果、功能组合散落各处，"HLG + 60FPS + 防抖能不能一起开"要靠试错。`SessionConfig` 把一次会话的意图集中成一份配置，并支持**先查询后绑定**。

| API | 版本 | 作用 |
|---|---|---|
| `SessionConfig(useCases, viewPort, effects, frameRateRange, requiredFeatureGroup, preferredFeatureGroup)` / `SessionConfig.Builder` | 1.5（1.6 稳定） | 聚合用例、`ViewPort`、`CameraEffect`、帧率区间、必需/首选功能组；Builder 另有 `setAutoRotationEnabled(true)`（1.7） |
| `GroupableFeature.HDR_HLG10` / `FPS_60` / `PREVIEW_STABILIZATION` / `IMAGE_ULTRA_HDR` | 1.5 | 可分组功能；类型见 `FEATURE_TYPE_DYNAMIC_RANGE` / `_FPS_RANGE` / `_VIDEO_STABILIZATION` / `_IMAGE_FORMAT` |
| `GroupableFeatures.UHD_RECORDING` / `FHD_RECORDING` / `HD_RECORDING` / `SD_RECORDING` / `VIDEO_STABILIZATION`（`camera-video`；1.7 增 `QHD_RECORDING`） | 1.6 | 录制画质/视频防抖也可作为功能组成员（`FEATURE_TYPE_RECORDING_QUALITY`） |
| `setRequiredFeatureGroup(vararg GroupableFeature)` | 1.5 | **必需功能**：任一不支持、或不能同时支持，绑定时抛 `IllegalArgumentException`（顺序无关） |
| `setPreferredFeatureGroup(vararg GroupableFeature)` | 1.5 | **首选功能**：按列表顺序优先级从高到低，尽力满足——不支持的跳过，继续看下一个 |
| `SessionConfig.setFeatureSelectionListener(executor) { selected -> }` | 1.5 | 回调最终选中的功能集合 |
| `setFrameRateRange(Range<Int>)` + `CameraInfo.getSupportedFrameRateRanges(sessionConfig)` | 1.5 | **确定性帧率**：必须是查询结果之一，否则绑定时抛异常；设置了之后各用例不能再设 `setTargetFrameRate` |
| `CameraInfo.isFeatureGroupSupported(SessionConfig)` → `isSessionConfigSupported(SessionConfig)` | 1.5 实验 → 1.6 稳定 | 绑定前查询"这组用例 + 功能组合"是否支持 |
| `bindToLifecycle(owner, selector, sessionConfig)`、`isBound(sessionConfig)`、`unbind(sessionConfig)` | 1.5 实验 → 1.6 稳定 | 以 `SessionConfig` 为单位绑定/查询/解绑；再次绑定新的 `SessionConfig` 即更新会话 |
| `CameraProvider.getCameraInfo(selector, sessionConfig)` | 1.6 | 会话配置会影响相机选择时（如扩展会话）取对应的 `CameraInfo` |
| `CameraController.setSessionConfig(sessionConfig, cameraSelector)` | 1.7 | `CameraController` 也能用 `SessionConfig`；生效期间其它配置方法被停用 |

帧率区间的取值口径（官方源码注释）：动态区间（如 `[15, 30]`）让相机在范围内自适应，弱光下可用更长的曝光换更亮更干净的预览；固定区间（如 `[30, 30]`）保证帧率稳定，适合录像，但弱光下画面会更暗、噪点更多。

约束（官方源码注释归纳）：`useCases` 不能为空；同一 `featureType` 不要同时设为必需（互相冲突），设为首选时只会按优先级选中一个；凡是可分组的功能，不要再走旧的单独 API（如同时 `setDynamicRange` 又设 `HDR_HLG10`），否则可能配置冲突。

```kotlin
val sessionConfig = SessionConfig.Builder(preview, videoCapture)   // 或 SessionConfig(listOf(...))
    .setRequiredFeatureGroup(GroupableFeature.HDR_HLG10)          // 必需：不支持则绑定抛异常
    .setPreferredFeatureGroup(                                    // 首选：按优先级择优
        GroupableFeatures.UHD_RECORDING, GroupableFeature.FPS_60)
    .setFrameRateRange(Range(30, 30))                             // 须是 getSupportedFrameRateRanges() 的结果之一
    .build()
sessionConfig.setFeatureSelectionListener(mainExecutor) { selected ->   // 最终生效的功能集合
    val uhd = GroupableFeatures.UHD_RECORDING in selected
}

val cameraInfo = cameraProvider.getCameraInfo(selector, sessionConfig)
if (cameraInfo.isSessionConfigSupported(sessionConfig)) {         // 先查询
    cameraProvider.bindToLifecycle(lifecycleOwner, selector, sessionConfig)   // 后绑定
}
```

### 2.8.3 拍摄增强：低光增强、闪光、RAW、postview

| 能力 | API | 版本 | 说明 |
|---|---|---|---|
| 低光增强 | `CameraInfo.isLowLightBoostSupported`、`CameraControl.enableLowLightBoostAsync(Boolean)`、`CameraInfo.getLowLightBoostState()`（`LiveData<Int>`） | 1.5 | 封装 Camera2 的 `CONTROL_AE_MODE_ON_LOW_LIGHT_BOOST_BRIGHTNESS_PRIORITY`；状态 `LowLightBoostState.ACTIVE`（正在提亮）/ `INACTIVE`（已开启但环境足够亮）/ `OFF`（未开启或不支持）。1.7.0-rc01 起与手电筒遵循"最后设置优先"：开一个自动关另一个 |
| 手电筒强度 | `CameraInfo.isTorchStrengthSupported()`、`getMaxTorchStrengthLevel()`、`CameraControl.setTorchStrengthLevel(Int)`、`CameraInfo.getTorchStrengthLevel()` | 1.5 | 不支持时最大档为 `TORCH_STRENGTH_LEVEL_UNSUPPORTED`（0） |
| 夜景模式指示 | `CameraInfo.isNightModeIndicatorSupported()`、`getNightModeIndicator()`（`NightModeIndicator.UNKNOWN` / `NOT_RECOMMENDED` / `RECOMMENDED`） | 1.7 | 封装 `EXTENSION_NIGHT_MODE_INDICATOR`：`RECOMMENDED` 时可引导用户切到夜景扩展 |
| RAW / DNG 输出 | `ImageCapture.Builder.setOutputFormat(OUTPUT_FORMAT_RAW)`（DNG）/ `OUTPUT_FORMAT_RAW_JPEG`（JPEG + DNG 双输出） | 1.5 | 支持与否查 `ImageCapture.getImageCaptureCapabilities(cameraInfo).supportedOutputFormats`；双输出用 `takePicture(jpegOptions, rawOptions, executor, callback)`，结果用 `OutputFileResults.getImageFormat()` 区分 |
| Ultra HDR 输出 | `OUTPUT_FORMAT_JPEG_ULTRA_HDR` | 1.4 实验 → 1.5 稳定 | HDR 静态图输出；1.5 起扩展模式下也支持该格式；功能组形式为 `GroupableFeature.IMAGE_ULTRA_HDR` |
| postview | `ImageCaptureCapabilities.isPostviewSupported()`、`Builder.setPostviewEnabled(true)`、`setPostviewResolutionSelector(...)`；回调 `onPostviewBitmapAvailable(Bitmap)` | 1.4 | 长处理（夜景扩展）时先回一张低分辨率位图占位；位图已按目标旋转转正 |
| 拍摄进度与延迟 | `ImageCaptureCapabilities.isCaptureProcessProgressSupported()`、回调 `onCaptureStarted()` / `onCaptureProcessProgressed(progress)`、`ImageCapture.getRealtimeCaptureLatencyEstimate()` → `ImageCaptureLatencyEstimate` | 1.4 | 延迟估计含 `captureLatencyMillis` / `processingLatencyMillis` / `totalCaptureLatencyMillis`，未知时为 `UNDEFINED_*`（-1） |
| 屏幕闪光 | `ImageCapture.Builder.setFlashMode(FLASH_MODE_SCREEN)` + `setScreenFlash(ScreenFlash)`；`camera-view` 的 `PreviewView.setScreenFlashWindow(Window)` / `ScreenFlashView` | 1.4 | 前摄无闪光灯时用屏幕提亮。语义类似 `FLASH_MODE_ON`（每次必触发，不是 AUTO）：`apply(expirationTimeMillis, listener)` 里把界面变白并拉高亮度，完成后调 `listener.onCompleted()`；拍摄结束后 `clear()` 复位。参数是基于 `System.currentTimeMillis()` 的过期时刻（至少在开始后 3 秒） |
| 闪光状态 | `ImageInfo.getFlashState()`（`FlashState.UNKNOWN` / `FIRED` / `NOT_FIRED` / `UNAVAILABLE`） | 1.5 | 从结果得知这张照片闪光灯是否真的亮了 |
| 扩展强度/当前模式 | `ExtensionsManager.getCameraExtensionsControl(cameraControl).setExtensionStrength(0..100)`、`getCameraExtensionsInfo(cameraInfo).getCurrentExtensionMode()` / `getExtensionStrength()` / `isExtensionStrengthAvailable()` | 1.4 | 配合 `ExtensionMode.AUTO`：调节美颜等效果强度、得知设备实际选了哪种扩展 |

```kotlin
// 低光增强（1.5+）：先查支持，再开启，再观察状态
val camera = cameraProvider.bindToLifecycle(lifecycleOwner, selector, preview, imageCapture)
if (camera.cameraInfo.isLowLightBoostSupported) {
    camera.cameraControl.enableLowLightBoostAsync(true).addListener({
        // Future 完成即表示设置已应用
    }, mainExecutor)
}
camera.cameraInfo.lowLightBoostState.observe(lifecycleOwner) { state ->
    val active = state == LowLightBoostState.ACTIVE      // 可据此显示"月亮"图标
}
```

### 2.8.4 预览、分析与实时效果

| 能力 | API | 版本 | 说明 |
|---|---|---|---|
| 预览防抖 | `Preview.getPreviewCapabilities(cameraInfo).isStabilizationSupported()`、`Preview.Builder.setPreviewStabilizationEnabled(true)`；功能组形式 `GroupableFeature.PREVIEW_STABILIZATION` | 1.4 / 1.5 | 封装 Camera2 的 `CONTROL_VIDEO_STABILIZATION_MODE_PREVIEW_STABILIZATION`：预览与非 RAW 流同等防抖（所见即所得） |
| 预览动态范围 | `Preview.Builder.setDynamicRange(DynamicRange.HLG_10_BIT)`；`CameraInfo.querySupportedDynamicRanges(setOf(...))` | 1.3 / 1.4 | 10 位 HDR 预览；先查询设备支持哪些档位 |
| 镜像模式 | `Preview.Builder.setMirrorMode(MirrorMode.MIRROR_MODE_ON_FRONT_ONLY)`、`VideoCapture.Builder.setMirrorMode(...)` | 1.4 实验 → 1.7 稳定 | `MIRROR_MODE_OFF` / `MIRROR_MODE_ON` / `MIRROR_MODE_ON_FRONT_ONLY`；底层走 API 33 的 `OutputConfiguration.setMirrorMode`，低版本不生效 |
| 坐标变换 | `ImageInfo.getSensorToBufferTransformMatrix()`、`TransformationInfo.getSensorToBufferTransform()` / `hasCameraTransform()` / `isMirroring()`、`PreviewView.getSensorToViewTransform()` | 1.4 | 把人脸框等结果从传感器坐标映射到缓冲/视图坐标，不再手算旋转与镜像 |
| 分析输出格式 | `ImageAnalysis.Builder.setOutputImageFormat(OUTPUT_IMAGE_FORMAT_NV21)` | 1.5 | YUV_420_888 / RGBA_8888 之外的第三种 CPU 格式 |
| GPU 分析 | `OUTPUT_IMAGE_FORMAT_PRIVATE` + `ImageProxy.unwrapAs(Class)` 取 `HardwareBuffer` | 1.7 | 面向 OpenGL/Vulkan 的 GPU 侧分析；`unwrapAs(Image::class.java)` 也可用于取代已废弃的 `getImage()` |
| 实时效果 | `OverlayEffect(targets, queueDepth, handler, errorListener)`（`camera-effects`）：`setOnDrawListener { frame -> ... true }`、`drawFrameAsync(timestampNanos)`；`Frame.getOverlayCanvas()` / `getCropRect()` / `getRotationDegrees()` / `getSize()` / `getTimestampNanos()` / `isMirroring()` / `getSensorToBufferTransform()` | 1.4 | 在相机帧上叠加水印/高亮。`targets` 取 `CameraEffect.PREVIEW` / `VIDEO_CAPTURE` / `IMAGE_CAPTURE` 的组合，用 `UseCaseGroup.Builder.addEffect(effect)` 或 `SessionConfig` 的 `effects` 挂载。绘制在 `handler` 线程回调：`getOverlayCanvas()` 作画（需要传感器坐标时 `canvas.setMatrix(frame.sensorToBufferTransform)`），返回 `true` 才会画到输出，返回 `false` 丢弃该帧；`queueDepth` 决定多少帧可排队等待分析结果 |

### 2.8.5 高速/慢动作与视频增强（链路细节见《录像链路文档》）

| 能力 | API | 版本 |
|---|---|---|
| 高速/慢动作录制 | `Recorder.getHighSpeedVideoCapabilities(cameraInfo)` 查询；`HighSpeedVideoSessionConfig(videoCapture[, preview][, frameRateRange][, slowMotionEnabled])`（或 `Builder.setPreview` / `setFrameRateRange` / `setSlowMotionEnabled`）作为 `SessionConfig` 绑定 | 1.5 实验 → 1.6 稳定 |
| 视频防抖 | `VideoCapture.Builder.setVideoStabilizationEnabled(true)`，`VideoCapabilities.isStabilizationSupported()`；功能组 `GroupableFeatures.VIDEO_STABILIZATION` | 1.4 / 1.6 |
| 能力来源 | `Recorder.Builder.setVideoCapabilitiesSource(VIDEO_CAPABILITIES_SOURCE_CAMCORDER_PROFILE / VIDEO_CAPABILITIES_SOURCE_CODEC_CAPABILITIES)` | 1.4 |
| 录制画质协商 | `VideoCapture.getSelectedQuality()`（实际选中的 `Quality`）；功能组 `GroupableFeatures.UHD/FHD/HD/SD_RECORDING`（1.7 增 `QHD_RECORDING`、`Quality.QHD`） | 1.5 / 1.6 / 1.7 |
| 音频 | `PendingRecording.withAudioEnabled(initialMuted)`（初始静音）；`AudioStats.getAudioAmplitude()`；`Recorder.Builder.setTargetAudioChannelCount()` / `setTargetAudioEncodingBitRate()` | 1.5 / 1.4 / 1.7 |
| 编码格式 | `Recorder.Builder.setVideoMimeType(String)` / `setAudioMimeType(String)`；`Recorder.getSupportedVideoMimeTypes()` / `getSupportedAudioMimeTypes()`（实验性） | 1.7 |
| 存储不足 | `VideoRecordEvent.Finalize.ERROR_INSUFFICIENT_STORAGE` | 1.5 |
| 封装器 | `VideoCapture` 默认改用 Media3 Muxer：录制中意外中断时文件不易损坏 | 1.6 |

### 2.8.6 动态相机、初始化重试与自动旋转

| 能力 | API | 版本 | 说明 |
|---|---|---|---|
| 相机增删监听 | `CameraIdentifier`（`CameraInfo.getCameraIdentifier()`、`isOf(Camera)` / `isOf(CameraInfo)`）、`CameraProvider.addCameraPresenceListener(executor, listener)` / `removeCameraPresenceListener(...)`、`CameraPresenceListener.onCamerasAdded(Set)` / `onCamerasRemoved(Set)`、`CameraState.ERROR_CAMERA_REMOVED` | 1.6 | USB/外接相机热插拔：相机被移除后，绑定它的 `Camera` 进入 `ERROR_CAMERA_REMOVED` 错误状态 |
| 按 ID 选相机 | `CameraSelector.of(vararg CameraIdentifier)` | 1.6 | 用 `CameraIdentifier` 直接构造选择器 |
| 物理相机 | `CameraInfo.getPhysicalCameraInfos()`、`CameraSelector.getPhysicalCameraId()`、`isLogicalMultiCameraSupported()` | 1.4 | 1.7.0-rc01 起可从 `getPhysicalCameraInfos()` 取物理相机的 `CameraSelector` 并直接绑定用例 |
| 初始化重试策略 | `CameraXConfig.Builder.setCameraProviderInitRetryPolicy(RetryPolicy)`；`RetryPolicy.onRetryDecisionRequested(ExecutionState)` → `RetryConfig`（`shouldRetry()` / `getRetryDelayInMillis()`）；预设 `RetryPolicy.DEFAULT` / `NEVER` / `RETRY_UNAVAILABLE_CAMERA`；状态 `ExecutionState.STATUS_UNKNOWN_ERROR` / `_CONFIGURATION_FAIL` / `_CAMERA_UNAVAILABLE` | 1.4 实验 | provider 初始化失败时按策略决定是否重试、间隔多久 |
| 前台恢复重试 | `CameraXConfig.Builder.setCameraOpenRetryMaxTimeoutInMillisWhileResuming(long)` | 1.4 | 回到前台时相机暂被占用的重试窗口 |
| 快门声 | `CameraInfo.mustPlayShutterSound()` | 1.4 | 地区法规（如日本）是否要求拍快门声 |
| 自动旋转 | `SessionConfig.Builder` / `HighSpeedVideoSessionConfig.Builder` / `ExtensionSessionConfig.Builder` 的 `setAutoRotationEnabled(true)`；`CameraController.setAutoRotationEnabled(true)` | 1.7 | 由 CameraX 监听设备旋转自动更新各用例的旋转角度，取代手写 `OrientationEventListener` + `setTargetRotation` |

### 2.8.7 Jetpack Extensions（`camera-extensions`）

**是什么**：Camera2 厂商扩展（Android 12+，见 6.4.1）的 CameraX 封装——夜景、HDR、焦外、美颜、人脸修饰由 OEM 在系统里实现，CameraX 负责按设备能力查询并建立扩展会话。扩展模式（`ExtensionMode`）：`NIGHT` / `HDR` / `BOKEH` / `BEAUTY` / `FACE_RETOUCH` / `AUTO`（由设备选择）。扩展作用于绑定的 `Preview` 与 `ImageCapture`。

| 用法 | API | 版本 | 说明 |
|---|---|---|---|
| 旧法（已废弃） | `ExtensionsManager.getInstanceAsync(context, cameraProvider)` → `isExtensionAvailable(selector, mode)` → `getExtensionEnabledCameraSelector(selector, mode)` 得到带扩展的 `CameraSelector`，再正常 `bindToLifecycle` | `getExtensionEnabledCameraSelector` 在 1.7 废弃 | 扩展信息藏在选择器里，难以在绑定前预知会话配置 |
| 新法（推荐） | `ExtensionSessionConfig(mode, extensionsManager[, useCases][, viewPort][, effects])` 或 `ExtensionSessionConfig.Builder(mode, manager).addUseCase(...)`，`bindToLifecycle(owner, selector, extensionSessionConfig)` | 1.6 | `SessionConfig` 的子类：扩展模式成为会话配置的一部分，可用 `isSessionConfigSupported()` 先查询 |

```kotlin
val extensionsManager = ExtensionsManager.getInstanceAsync(context, cameraProvider).await()
val mode = ExtensionMode.NIGHT
val sessionConfig = ExtensionSessionConfig.Builder(mode, extensionsManager)
    .addUseCase(preview)
    .addUseCase(imageCapture)
    .build()
val cameraInfo = cameraProvider.getCameraInfo(selector, sessionConfig)
if (extensionsManager.isExtensionAvailable(selector, mode)
        && cameraInfo.isSessionConfigSupported(sessionConfig)) {
    cameraProvider.bindToLifecycle(lifecycleOwner, selector, sessionConfig)
}
```

配套查询与控制：

| API | 版本 | 说明 |
|---|---|---|
| `isExtensionAvailable(selector, mode)` | 1.0 | 设备是否支持该扩展 |
| `isImageAnalysisSupported(selector, mode)` | 1.6 | 扩展会话能否加 `ImageAnalysis` |
| `getEstimatedCaptureLatencyRange(selector, mode)` | 1.6 | 拍摄延迟估计（毫秒区间），决定是否显示进度 |
| `getCameraExtensionsInfo(cameraInfo)`：`isExtensionStrengthAvailable()`、`getExtensionStrength()`、`isCurrentExtensionModeAvailable()`、`getCurrentExtensionMode()` | 1.4 | 强度与当前模式（`LiveData`），`AUTO` 模式下得知实际生效的扩展 |
| `getCameraExtensionsControl(cameraControl)`：`setExtensionStrength(0..100)` | 1.4 | 调节效果强度 |
| `CameraInfo.isNightModeIndicatorSupported()` / `getNightModeIndicator()` | 1.7 | 环境是否达到夜景模式标准，用于引导用户 |

注意：扩展由 OEM 实现，同一模式在不同机型上的效果、支持的输出尺寸、能否用于视频/分析差异很大——一律先查询再使用。OEM 侧的 Basic / Advanced Extender 区别见《学习文档》5.4.5。

### 2.8.8 `CameraController`、`PreviewView` 与 Compose 取景器

| 组件 | API | 版本 | 说明 |
|---|---|---|---|
| `CameraController` | `setPreviewResolutionSelector` / `setImageCaptureResolutionSelector` / `setImageAnalysisResolutionSelector`、`setImageAnalysisOutputImageFormat` | 1.4 | 取代已废弃的 `setXxxTargetSize(OutputSize)` |
| `CameraController` | `setVideoCaptureDynamicRange(DynamicRange)`、`setVideoCaptureMirrorMode(int)`、`setVideoCaptureTargetFrameRate(Range)` | 1.4 | 视频拍摄配置（HDR、镜像、帧率） |
| `CameraController` | `getTapToFocusInfoState()`（`TapToFocusInfo` 的 `focusState` / `tapPoint`）、`setTapToFocusAutoCancelDuration` | 1.5 | 点按对焦的状态与位置；`getTapToFocusState()` 已废弃 |
| `CameraController` | `setAutoRotationEnabled(true)`、`setSessionConfig(sessionConfig, cameraSelector)` | 1.7 | 见 2.8.6 / 2.8.2 |
| `PreviewView` | `setScreenFlashWindow(Window)`、`getScreenFlash()`、`setScreenFlashOverlayColor(int)`；`ScreenFlashView` | 1.4 | 屏幕闪光的 View 侧实现（配合 `FLASH_MODE_SCREEN`） |
| `PreviewView` | `getSensorToViewTransform()` | 1.4 | 传感器 → 视图坐标的变换矩阵 |
| `CameraXViewfinder`（`camera-compose`） | `CameraXViewfinder(surfaceRequest, modifier, implementationMode, coordinateTransformer, alignment, contentScale, …)` | 1.5；1.7 增手势参数 | Compose 取景器：`Preview.setSurfaceProvider { request -> … }` 把 `SurfaceRequest` 交给它；`MutableCoordinateTransformer` 做坐标变换（如点按对焦）。1.7 内置点按对焦/捏合缩放手势（`onTapToFocus`、`isPinchToZoomEnabled`、`onZoomRatioChanged`）、`onStreamStateChanged` 与屏幕闪光参数 |

### 2.8.9 Camera2Interop V2 与 Kotlin DSL（1.7）

**V1（1.7 起废弃）**：`Camera2Interop.Extender(builder).setCaptureRequestOption(key, value)`、`Camera2CameraControl.from(cameraControl)`、`Camera2CameraInfo.from(cameraInfo)`、`CaptureRequestOptions`——仍可编译，但已标 `@Deprecated`。

**V2（推荐）**：按配置阶段分四类入口，统一成"配置器（configurator）"：

| 入口（`Camera2Interop` 静态方法） | 配置阶段 | 配置器能力（节选） |
|---|---|---|
| `forUseCase { }`（`UseCaseCamera2Interop`） | UseCase 构建期 | `OutputConfigurationInterop`：`setStreamUseCase(long)`（API 33）、`setDynamicRangeProfile(long)`、`setMirrorMode(int)`、`setTimestampBase(int)`、`setPhysicalCameraId(String)`（API 28）、`setSensorPixelModesUsed(Set)`（API 31） |
| `forSessionConfig { }`（`SessionConfigCamera2Interop`） | 会话配置期 | `SessionConfigurationInterop`：`setSessionType(int)`、`setSessionParameter(key, value)`、`setSessionStateCallback(...)`、`setColorSpace(ColorSpace.Named)`（API 34）；另含设备状态回调与 repeating 请求回调 |
| `forImageCapture { }`（`ImageCaptureCamera2Interop`） | 拍照用例 | `StillCaptureInterop`：`setStillCaptureRequestOption(key, value)`、`setStillCaptureCallback(...)`、`setStillCaptureRequestTemplateType(int)` |
| `forCameraControl { }` / `applyCamera2InteropAsync { }`（`CameraControlCamera2Interop`） | 绑定后的运行时 | `CameraCaptureSessionInterop`：`setCaptureRequestOption(key, value)` / `clearCaptureRequestOption(key)` / `clearAllCaptureRequestOptions()`、`setRepeatingCaptureCallback(executor, callback)` |

Java 侧的接法：`Preview.Builder.setInterop(Camera2Interop.forUseCase(interop -> ...))`、`SessionConfig.Builder.setInterop(Camera2Interop.forSessionConfig(...))`、`ImageCapture.Builder.setInterop(Camera2Interop.forImageCapture(...))`、`cameraControl.applyInteropAsync(Camera2Interop.forCameraControl(...))`。

辅助方法（取代 V1 的 `Camera2CameraInfo`）：`Camera2Interop.getCameraId(cameraInfo)`、`getCameraCharacteristics(cameraInfo)`、`getCameraSelectorFromCameraId(String)`、`getCameraFilterFromCameraId(String)`；Kotlin 扩展属性 `cameraInfo.cameraId` / `cameraInfo.cameraCharacteristics` 与 `"0".toCameraSelector()`。

**Kotlin DSL**（1.7，`@CameraXDsl`）：`preview { }`、`imageCapture { }`、`imageAnalysis { }`、`videoCapture(output) { }` 创建用例，`sessionConfig(useCases) { }`、`highSpeedVideoSessionConfig(videoCapture) { }`、`extensionSessionConfig(mode, manager) { }` 创建会话配置；作用域代理了对应 Builder 的 setter，并可嵌套 `camera2Interop { }`。

```kotlin
val preview = preview {
    setTargetRotation(Surface.ROTATION_0)
    setPreviewStabilizationEnabled(true)
    camera2Interop { setStreamUseCase(CameraMetadata.SCALER_AVAILABLE_STREAM_USE_CASES_PREVIEW) }   // API 33+
}
val videoCapture = videoCapture(Recorder.Builder().build()) {
    setDynamicRange(DynamicRange.HLG_10_BIT)
}
val sessionConfig = sessionConfig(listOf(preview, videoCapture)) {
    requiredFeatureGroup = setOf(GroupableFeature.HDR_HLG10)                                 // 必需
    preferredFeatureGroup = listOf(GroupableFeatures.UHD_RECORDING, GroupableFeature.FPS_60) // 首选，按优先级
    frameRateRange = Range(30, 30)
}
```

### 2.8.10 CameraX ↔ Camera2 新 API 对照

| Camera2（第 6 章） | CameraX 对应 API | 版本 |
|---|---|---|
| `CONTROL_ZOOM_RATIO`（API 30） | `CameraControl.setZoomRatio(float)`、`CameraInfo.getZoomState()` | 早期版本即有 |
| Camera Extensions（API 31） | `camera-extensions`：`ExtensionsManager` / `ExtensionSessionConfig` | 1.0 / 1.6 |
| `SCALER_ROTATE_AND_CROP`（API 31） | `camera-view` 的 `RotationProvider`（读取考虑裁剪旋转后的显示方向） | 早期版本即有 |
| 10 位输出（API 33） | `DynamicRange` + `setDynamicRange`；功能组 `GroupableFeature.HDR_HLG10` | 1.3 / 1.5 |
| 流用途（API 33） | `Camera2Interop` 的 `setStreamUseCase(long)` | 1.4（V1）/ 1.7（V2） |
| 预览防抖（API 33） | `setPreviewStabilizationEnabled`；功能组 `PREVIEW_STABILIZATION` | 1.4 / 1.5 |
| 镜像模式 / 时间戳基准（API 33） | `setMirrorMode`；Interop `setMirrorMode` / `setTimestampBase` | 1.4 实验 → 1.7 稳定 |
| 手电筒强度（API 33） | `CameraControl.setTorchStrengthLevel` | 1.5 |
| Ultra HDR `JPEG_R`（API 34） | `OUTPUT_FORMAT_JPEG_ULTRA_HDR`；功能组 `IMAGE_ULTRA_HDR` | 1.4 / 1.5 |
| 会话色彩空间（API 34） | Interop `SessionConfigurationInterop.setColorSpace` | 1.7 |
| 会话配置查询 `CameraDeviceSetup`（API 35） | `CameraInfo.isSessionConfigSupported`（新系统上由平台查询支撑） | 1.6 |
| 低光增强 AE（API 35） | `enableLowLightBoostAsync` / `getLowLightBoostState` | 1.5 |
| 夜景模式指示（API 36） | `CameraInfo.getNightModeIndicator` | 1.7 |
| 手动闪光强度、混合 AE、CCT（API 35/36） | 无专门 API，经 Interop 设置对应请求 Key（`FLASH_STRENGTH_LEVEL`、`CONTROL_AE_PRIORITY_MODE`、`COLOR_CORRECTION_MODE_CCT` 等） | 1.7（V2） |

小结：CameraX 把"平台能力 + 设备差异 + 降级"封装成 `isXxxSupported()` + 一个开关；平台没有包装的能力走 Camera2Interop。升级时先看 2.8.1 的兼容性要点（minSdk、Android 17 修复、废弃 API），再按 2.8.2 的"先查询后绑定"模式组织代码。

<!-- ch2 done -->
