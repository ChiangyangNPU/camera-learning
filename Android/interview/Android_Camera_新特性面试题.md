# Android Camera 新特性面试题（Android 11 → 17 / API 30 → 37）

> 依据《Android_Camera_接口文档》第 6 章整理：版本总览与适配策略、变焦/裁剪/旋转、高分辨率与 10 位输出、会话与查询、AI 类控制与闪光灯、形态与扩展、实战场景。各 API 的"最低级别"以 SDK `api-versions.xml` 的 `since` 字段为准（A 层）；机制细节回溯《Android_Camera_学习文档》对应章节。
> 难度标注：★ 基础 / ★★ 中级 / ★★★ 高级（应用框架/系统方向加分项）。

## 目录

- [一、版本总览与适配策略](#一版本总览与适配策略)
- [二、变焦、裁剪与旋转](#二变焦裁剪与旋转)
- [三、高分辨率、10 位输出与色彩](#三高分辨率10-位输出与色彩)
- [四、会话、流组合与查询](#四会话流组合与查询)
- [五、AI 类控制、闪光灯与时间戳](#五ai-类控制闪光灯与时间戳)
- [六、形态、扩展与 Intent](#六形态扩展与-intent)
- [七、实战场景](#七实战场景)
- [附录：与其它资料的对照](#附录与其它资料的对照)

---

## 一、版本总览与适配策略

### Q1. Android 11 到 17，每一代相机的"主线"各是什么？ ★

一句话版（→《接口文档》6.2）：

| 版本 | API | 主线 |
|---|---|---|
| Android 11 | 30 | 会话编排：变焦比例、离线会话、并发相机 |
| Android 12 / 12L | 31 / 32 | 厂商扩展登场、旋转裁剪、超高分辨率；12L 补折叠态方向映射 |
| Android 13 | 33 | 流用途、10 位输出、预览防抖、时间戳基准/镜像、手电筒强度 |
| Android 14 | 34 | Ultra HDR（`JPEG_R`）、色彩空间、自动取景、缩放先行、读出时间戳 |
| Android 15 | 35 | 会话配置查询 `CameraDeviceSetup`、低光增强 AE、手动闪光强度 |
| Android 16 | 36 | 混合 AE、色温色调、变焦方式声明、夜景指示 |
| Android 17 | 37 | 相机 API 无新增；大屏适配强制化 |

### Q2. 为什么说 Android 13 是相机 API 新增最多的一版？它主要在解决什么？ ★★

按 SDK 统计，Android 13 在相机相关范围新增 89 项公开成员，是 11→17 之最（→《接口文档》6.1）。三条主线：

1. **让设备按场景优化管线**：Stream Use Case 逐流说明用途，设备据此选调校参数、选传感器模式、搭处理管线；
2. **高质量输出**：10 位输出（`DynamicRangeProfiles`）、预览防抖（所见即所得）；
3. **显示与多形态的基础设施**：输出流的时间戳基准、镜像模式，以及车机相机的镜头朝向/安装位置常量。

### Q3. 判断"某个新能力能不能用"，为什么必须分 API level 和 characteristics 两步？ ★★

两步回答的是不同问题（→《接口文档》6.12）：

- **API level** 回答"这个常量/类在这台设备的系统上**存不存在**"——决定代码能不能引用；
- **characteristics** 回答"这台设备的这个相机**支不支持**"——例如 API 35 的设备未必列出低光增强 AE 模式，API 33 的相机未必声明 `DYNAMIC_RANGE_TEN_BIT` 能力位。

只做第一步会在不支持的设备上设置请求时抛 `IllegalArgumentException`；只做第二步在低版本系统上直接 `NoClassDefFoundError`。

### Q4. 版本门控漏写，在低版本设备上具体会怎样？怎么防？ ★★

- 引用了新版本才有的类/字段 → `NoClassDefFoundError` / `NoSuchFieldError`，不是可恢复的业务异常；
- 防法：调用处用 `Build.VERSION.SDK_INT >= N` 包裹，方法级用 `@RequiresApi(N)` 让 lint 在缺门控时报错；把"版本判断 + 能力判断 + 调用"收敛到一个工具类，避免散落。

### Q5. Android 17 在相机方面有什么新 API？对相机应用有什么影响？ ★

- **公开 API**：无新增（AOSP `main` 分支比对，`android.hardware.camera2` 包没有新公开成员）；
- **影响在行为变更**：targetSdk 37 起，Android 16 那条"大屏（sw ≥ 600dp）忽略方向、可调整大小、宽高比限制"不再允许停用；另有后台音频强化（后台请求音频焦点等须有前台服务）。相机应用要做的是适配，不是学新接口。

### Q6. 网上流传的一些"新 API"（如 head tracking capability、`SessionConfiguration.getSessionConfigurationId()`）为什么在官方文档里查不到？ ★★

因为它们不是公开 API：在 SDK 的 `api-versions.xml` 与 AOSP 发布分支的公开成员里都查不到这个名字（或是 `@hide`）。类似的还有 `TIMESTAMP_BASE_READOUT_SENSOR`——javadoc 明确写着 "do not use"，公开做法是 API 34 的 `OutputConfiguration.setReadoutTimestampEnabled(true)`。被问到"某 API 是哪一版加的"时，先确认它是不是公开 API，是加分点。

## 二、变焦、裁剪与旋转

### Q7. `CONTROL_ZOOM_RATIO` 相比 `SCALER_CROP_REGION` 有什么优势？ ★★

三点（API 30，→《接口文档》6.3、《学习文档》2.5.4）：

1. **语义直观**：浮点线性倍率，1.0 为不变焦，天然对应滑杆/捏合手势；
2. **精度更高**：广角→长焦切换时浮点比率比整数像素裁剪框精确；
3. **支持"缩小"**：小于 1.0 表示切到超广角，裁剪框方式做不到（裁剪框只能取 active array 的子区域）。

倍率可以是光学 + 数字变焦的组合，由逻辑多摄决定落在哪个镜头上。

### Q8. 用 zoom ratio 变焦后，点击对焦（AE/AF regions）的坐标系有什么变化？RAW 相关元数据呢？ ★★★

- 坐标系**变了**：`SCALER_CROP_REGION`、`CONTROL_AE/AF/AWB_REGIONS`、`STATISTICS_FACES` 都改为相对"**变焦后的有效视场**"，该视场被映射回 `(0, 0, activeArrayWidth, activeArrayHeight)` 矩形。例如 2.0 倍下想对准画面左上 1/4，AE regions 直接写 `(0, 0, width/2, height/2)`；若用裁剪框方式变焦，则要写成整个 active array 坐标里对应的子矩形；
- **例外**：RAW 拍摄及其相关元数据（`LENS_INTRINSIC_CALIBRATION`、`LENS_SHADING_MAP`）不适用这个坐标变换。

### Q9. 用 zoom ratio 变焦时还能做 FREEFORM 裁剪吗？ ★★

不能。javadoc 限定：用 `CONTROL_ZOOM_RATIO` 控制变焦时，`SCALER_CROP_REGION` 只能用于对 active array 做 letterbox/pillarbox（为宽高比服务），不支持 FREEFORM 裁剪。需要自由裁剪的算法（取画面任意子区域做分析）应在应用侧对输出图像裁剪，或改用裁剪框方式变焦。

### Q10. `SCALER_ROTATE_AND_CROP` 是给谁用的？`AUTO` 模式下框架做了什么？ ★★★

（API 31，→《接口文档》6.4.2）

- **给不支持多窗口/尺寸调整的旧应用兜底**：折叠屏某些折叠态、笔记本把竖屏应用 pillarbox 进横屏时，由相机 API 把输出转过来；
- **`AUTO`（默认）**：相机 API 根据应用是否支持调整尺寸、是否处于多窗口模式自动选——不支持的才启用兜底（`90` 等具体值），否则 `NONE`；
- **兜底激活时框架自动换算坐标系**：`CONTROL_AE/AF/AWB_REGIONS` 与 `STATISTICS_FACES` 在 active array 与裁剪旋转后的坐标系之间转换，人脸框、点击对焦对应用透明；
- **结果里不会出现 `AUTO`**；处理顺序是"数字变焦 → 旋转裁剪 → 各输出流单独裁剪缩放"，只影响处理后输出（YUV/PRIVATE/JPEG），不影响 RAW。

### Q11. Android 16 的 `CONTROL_ZOOM_METHOD` 是解决什么问题？ ★★★

声明应用**用哪个 Key 控制变焦**：`AUTO` 由设备自行检测（应用用 `SCALER_CROP_REGION` 还是 `CONTROL_ZOOM_RATIO`），并据此决定结果里哪个 Key 反映有效变焦；`ZOOM_RATIO` 则明确声明用倍率控制，有效变焦体现在结果的 `CONTROL_ZOOM_RATIO` 上。背景是同一请求里两个 Key 可能同时出现（倍率负责变焦、裁剪框负责 letterbox），不声明的话设备难以判断应用本意（B 层理解）。

### Q12. `CONTROL_SETTINGS_OVERRIDE_ZOOM`（Android 14）的"缩放先行"是什么意思？适用场景？ ★★★

- **含义**：设为 `_ZOOM` 后，请求里与缩放相关的 Key（`CONTROL_ZOOM_RATIO`、`SCALER_CROP_REGION`、AE/AWB/AF regions）**比请求里的其余 Key 先生效**；
- **场景**（B 层）：多摄切换镜头、快速连续变焦时，缩放参数立刻跟上，其余参数（3A 状态等）随后收敛，画面不容易出现"先跳其它、再跳变焦"的不同步感；
- 支持与否查 `CONTROL_AVAILABLE_SETTINGS_OVERRIDES`，结果里回读 `CONTROL_SETTINGS_OVERRIDE`。

### Q13. 自动取景（`CONTROL_AUTOFRAMING`）开启后，哪些控制会失效？ ★★

- **缩放与视频防抖控制失效**（由自动取景接管画面的裁剪/平移/缩放）；
- 结果里的 `CONTROL_ZOOM_RATIO` 表示自动取景后的区域；3A regions 要按结果返回的裁剪框（而非整个 active array）映射；
- 状态看 `CONTROL_AUTOFRAMING_STATE`：`INACTIVE`（不可用或未开启）/ `FRAMING`（调整中）/ `CONVERGED`（已稳定）。

## 三、高分辨率、10 位输出与色彩

### Q14. 超高分辨率传感器的两种像素模式有什么区别？如何查询 MAXIMUM_RESOLUTION 模式的流配置？ ★★★

- `SENSOR_PIXEL_MODE_DEFAULT`（默认）：传感器通常做像素合并（binning），弱光/噪声表现好；
- `SENSOR_PIXEL_MODE_MAXIMUM_RESOLUTION`：通常不合并，可输出更大尺寸；
- MAXIMUM_RESOLUTION 模式的流配置查 `SCALER_STREAM_CONFIGURATION_MAP_MAXIMUM_RESOLUTION`，与普通的 `SCALER_STREAM_CONFIGURATION_MAP` **分开**；除两张表都列出的输出外，不能在同一请求里混用。相关几何（有效阵列/像素阵列）与标定（镜头内参/畸变）也各有 `_MAXIMUM_RESOLUTION` 版本的 Key。

### Q15. `MultiResolutionImageReader` 解决什么问题？ ★★★

同一路"逻辑流"在不同物理相机/像素模式下分辨率不同（例如变焦跨越镜头、或像素模式切换）时，用一个 `ImageReader` 接不住。它把一组实际 `ImageReader`（各自对应一个 `MultiResolutionStreamInfo`：宽、高、物理相机 ID）聚合起来，对外提供统一 surface，应用通过 `getStreamInfoForImageReader()` 知道某张图来自哪一路。配套 API：`OutputConfiguration.createInstancesForMultiResolutionOutput()`、`addSensorPixelModeUsed()`。

### Q16. `SENSOR_INFO_BINNING_FACTOR` 与 `SENSOR_RAW_BINNING_FACTOR_USED` 的区别？ ★★

- 前者是**静态特性**：传感器的像素合并因子（m × n 个同色滤光片像素为一组）；
- 后者是**逐帧结果**：本帧 RAW 实际使用的合并因子。RAW 处理算法要据此判断 Bayer 图案；若设备声明 `REQUEST_AVAILABLE_CAPABILITIES_REMOSAIC_REPROCESSING`，还可把合并后的图做 remosaic 再处理成常规 Bayer。

### Q17. Camera2 如何开启 10 位输出？`DynamicRangeProfiles` 怎么用？ ★★★

（API 33，→《接口文档》6.6.2、《学习文档》5.1）

1. 查能力位 `REQUEST_AVAILABLE_CAPABILITIES_DYNAMIC_RANGE_TEN_BIT`；
2. `REQUEST_AVAILABLE_DYNAMIC_RANGE_PROFILES` 取 `DynamicRangeProfiles`，`getSupportedProfiles()` 列出档位（`HLG10`、`HDR10`、`HDR10_PLUS`、`DOLBY_VISION_*` 等）；`REQUEST_RECOMMENDED_TEN_BIT_DYNAMIC_RANGE_PROFILE` 给出推荐档；
3. 在输出流上 `OutputConfiguration.setDynamicRangeProfile(profile)`——**建会话之前**设置；
4. 可用 `isExtraLatencyPresent(profile)` 判断是否带来额外延迟，用 `SCALER_MANDATORY_TEN_BIT_OUTPUT_STREAM_COMBINATIONS` 查保证组合。

### Q18. `getProfileCaptureRequestConstraints()` 返回的是什么约束？ ★★★

**"哪些档位可以和给定档位出现在同一个请求里"**。javadoc 原例：设备支持 `{STANDARD, HLG10, HDR10}`，对 `STANDARD` 返回 `{STANDARD, HLG10}`——表示同一请求的输出要么全是 HLG10，要么是 STANDARD/HLG10 的组合；把 HDR10 与 STANDARD/HLG10 混进同一请求会抛 `IllegalArgumentException`。返回空列表表示无约束。

### Q19. `YCBCR_P010`、`YCBCR_P210`、`JPEG_R`、`HEIC_ULTRAHDR` 分别是什么、哪个版本引入？ ★★

| 格式 | 版本 | 含义 |
|---|---|---|
| `ImageFormat.YCBCR_P010` | API 31 | 10 位 YUV 4:2:0 半平面，每样本 16 位（低 6 位为 0） |
| `ImageFormat.YCBCR_P210` | API 36 | 10 位 YUV 4:2:2 半平面，存储方式同上 |
| `ImageFormat.JPEG_R` | API 34 | 内嵌恢复图（增益图）的 JPEG，Ultra HDR 规范 |
| `ImageFormat.HEIC_ULTRAHDR` | API 36 | 带 HDR 增益图的 HEIC |

### Q20. Ultra HDR 的 `JPEG_R` 与普通 JPEG、10 位 HDR 输出有什么区别？ ★★★

- **普通 JPEG**：8 位 SDR，无 HDR 信息；
- **`JPEG_R`（Ultra HDR）**：SDR 基础图 + 增益图（recovery map）合在一个文件里，不支持的解码器按普通 JPEG 解，支持的设备按 HDR 显示——**单文件、向后兼容**，适合拍照分享；
- **10 位 HDR 输出**（`HLG10`/`HDR10` 等）：整条流都是 10 位，主要面向预览/录像与专业拍摄，依赖 `DynamicRangeProfiles` 逐流声明。

### Q21. Android 14 的 `ColorSpaceProfiles` 与 `SessionConfiguration.setColorSpace()` 怎么配合？ ★★★

（→《接口文档》6.7.3、《学习文档》7.6）

- `REQUEST_AVAILABLE_COLOR_SPACE_PROFILES` 取 `ColorSpaceProfiles`：按格式查 `getSupportedColorSpaces(imageFormat)`、按格式 + 动态范围查 `getSupportedColorSpacesForDynamicRange(imageFormat, profile)`；
- 选定后在会话级 `SessionConfiguration.setColorSpace(ColorSpace.Named)` 声明；能力位是 `REQUEST_AVAILABLE_CAPABILITIES_COLOR_SPACE_PROFILES`。

### Q22. Cropped RAW 是什么？为什么需要 `SCALER_RAW_CROP_REGION`？ ★★

（API 34）把 RAW 流的用途设为 `SCALER_AVAILABLE_STREAM_USE_CASES_CROPPED_RAW`，设备可以在"裁剪部分视场"与"合并全视场"之间取舍，在变焦等场景下换取更好的信噪比。实际读出的区域由设备决定，所以结果用 `SCALER_RAW_CROP_REGION` 告知本帧 RAW 实际读取的传感器区域（坐标系为 `SENSOR_INFO_PRE_CORRECTION_ACTIVE_ARRAY_SIZE`，不一定居中）；RAW 的视场角总是不小于同帧的非 RAW 流。

## 四、会话、流组合与查询

### Q23. Stream Use Case（流用途）与 capture intent 有什么区别？ ★★★

（→《接口文档》6.6.1，javadoc 原意）

- **粒度不同**：流用途是**逐流**的；capture intent 是**整个会话**的模板；
- **作用不同**：流用途让设备据此选调校参数、选传感器模式、搭处理管线（结构性决策）；capture intent 主要是给 3A 策略的提示（如 AE/AF 收敛速度），且可在会话生命周期内变化；
- 例：一条 `PREVIEW_VIDEO_STILL` 流 + 一条 `STILL_CAPTURE` 流的会话，intent 可以在预览、拍照、录像间切换，而流用途不变。

### Q24. 列举流用途的取值及适用场景。 ★★

| 常量 | 值 | 场景 |
|---|---|---|
| `DEFAULT` | 0 | 未指定，设备按格式/dataSpace 推断 |
| `PREVIEW` | 0x1 | 取景器；为性能与可用性优化 |
| `STILL_CAPTURE` | 0x2 | 高画质高分辨率拍照，可能有 stall |
| `VIDEO_RECORD` | 0x3 | 高质量录像，可能明显落后实时 |
| `PREVIEW_VIDEO_STILL` | 0x4 | 预览 + 录像 + 拍照三合一单流 |
| `VIDEO_CALL` | 0x5 | 长时间视频通话：省电优先，暗光配可变帧率 |
| `CROPPED_RAW`（API 34） | 0x6 | 裁剪的 RAW 流 |

### Q25. 使用 `setStreamUseCase()` 有哪些约束/注意事项？ ★★

- **必须在 `createCaptureSession` 之前**调用；会话建好后再调用对该会话无效；
- 支持的取值查 `SCALER_AVAILABLE_STREAM_USE_CASES`，能力位 `REQUEST_AVAILABLE_CAPABILITIES_STREAM_USE_CASE`；
- **强烈建议选保证组合**（`SCALER_MANDATORY_USE_CASE_STREAM_COMBINATIONS`，且各流用途非 DEFAULT）；选保证列表之外的组合，设备可能因硬件约束忽略部分用途标志。

### Q26. Android 15 的 `CameraDeviceSetup` 解决了什么问题？与 API 28 的两个 `isXxxSupported` 有何不同？ ★★★

- **解决的问题**：在不打开相机的前提下回答"这组会话配置能不能建起来、建起来之后特性是什么"；
- **对比**：`CameraDevice.isStreamCombinationSupported()`（API 28）只看流组合；`CameraDevice.isSessionConfigurationSupported()`（API 28）要先 `openCamera()`；`CameraDeviceSetup`（API 35）用 `CameraManager.getCameraDeviceSetup(cameraId)` 拿到句柄，`isSessionConfigurationSupported(cfg)` + `getSessionCharacteristics(cfg)` 都在打开相机之前完成，确认可行后再 `openCamera()`。

### Q27. `getSessionCharacteristics()` 返回的特性和 `CameraManager.getCameraCharacteristics()` 有何不同？ ★★★

前者是"**假如按这份会话配置去建会话**"时更准确的设备能力——某些 Key 会随会话配置变化（如变焦范围）。可能变化的 Key 列在 `getAvailableSessionCharacteristicsKeys()`；查询的范围由 `INFO_SESSION_CONFIGURATION_QUERY_VERSION` 规定。

### Q28. OfflineSession（API 30）是什么？典型场景？ ★★

把会话里**不依赖后续请求**的输出流（如连拍 JPEG、深度图）交给一个离线会话继续出图，原相机会话即可切换模式或让出相机。前提是能力位 `REQUEST_AVAILABLE_CAPABILITIES_OFFLINE_PROCESSING`，且逐流 `supportsOfflineProcessing(Surface)` 为真；切换走 `CameraCaptureSession.switchToOffline()`，状态由 `CameraOfflineSessionCallback` 的 `onReady/onIdle/onClosed` 反映。（→《OfflineSession 文档》）

### Q29. 并发相机（API 30）为什么要分两步查询？`params.Capability` 描述了什么？ ★★

- 第一步 `getConcurrentCameraIds()`：哪些相机组合是**保证可并发**的；
- 第二步 `isConcurrentSessionConfigurationSupported(Map)`：这组**具体会话配置**是否支持；
- `params.Capability`：描述受限（constrained）模式下的能力——`getMode()`、`getMaxStreamingSize()`（最大流尺寸被压到多少）、`getZoomRatioRange()`（变焦范围）。（→《学习文档》5.3）

### Q30. 10 位输出、流用途、离线会话各自的"保证流组合"在哪里查？ ★★

- 10 位输出：`SCALER_MANDATORY_TEN_BIT_OUTPUT_STREAM_COMBINATIONS`（另有 `RecommendedStreamConfigurationMap.USECASE_10BIT_OUTPUT`）；
- 流用途：`SCALER_MANDATORY_USE_CASE_STREAM_COMBINATIONS`；
- 离线会话：没有独立的 mandatory Key，约束写在 `CameraOfflineSession` 文档与 `CameraDevice.createCaptureSession` 文档里（→《OfflineSession 文档》6.5）；
- 上述 `MandatoryStreamCombination` 都可用 `params.MandatoryStreamCombination` 解析，逐流信息看 `getStreamUseCase()`、`is10BitCapable()` 等。

## 五、AI 类控制、闪光灯与时间戳

### Q31. 低光增强 AE 模式的接入步骤？与夜景扩展有什么区别？ ★★★

（API 35，→《接口文档》6.8.2）

1. **查可用性**：`CONTROL_AE_AVAILABLE_MODES` 是否包含 `CONTROL_AE_MODE_ON_LOW_LIGHT_BOOST_BRIGHTNESS_PRIORITY`；
2. **启用**：重复请求里 `CONTROL_AE_MODE` 设为该模式；
3. **确认生效**：结果里回读 `CONTROL_AE_MODE`（并非所有会话配置都兼容，如高速录像会话不支持）；
4. **看状态**：`CONTROL_LOW_LIGHT_BOOST_STATE == ACTIVE` 表示正在提亮，可显示"月亮"图标。

与夜景扩展的区别：夜景扩展合并连拍多帧生成**一张**增强后的静态图；低光增强 AE 产出**连续帧流**（预览、扫码、弱光录像）。只要拍单张照片，夜景扩展效果更好。

### Q32. 低光增强为什么要在结果里检查 `CONTROL_AE_MODE`？ ★★

因为请求设了不等于生效：弱光增强有自己的 AE 设置，且并非与所有相机配置兼容（官方举的例子是高速录制出于帧率考虑不支持）。结果里 `CONTROL_AE_MODE` 仍是该模式才说明真的开启了，否则要改配置重试或降级（夜景扩展 / 普通预览）。

### Q33. `CONTROL_LOW_LIGHT_BOOST_INFO_LUMINANCE_RANGE` 的上下界各表示什么？ ★★★

照度范围，单位 lux：下界是该模式能工作的最低照度，低于它提亮减弱、噪声与伪影增加；上界是停止提亮的阈值，环境比它亮时不再提亮。用途：据此决定 UI 提示与降级策略。

### Q34. Android 16 混合 AE（`CONTROL_AE_PRIORITY_MODE`）怎么用？生效条件？ ★★★

（→《接口文档》6.9.1）

- 用法：`CONTROL_AE_MODE = ON` + `CONTROL_AE_PRIORITY_MODE = SENSOR_SENSITIVITY_PRIORITY`（保持应用设的 ISO）或 `SENSOR_EXPOSURE_TIME_PRIORITY`（保持应用设的曝光时间）；其余参数由 AE 决定，覆盖后的值在结果里可读；
- 生效条件：`CONTROL_MODE` 为 `AUTO` 且 `CONTROL_AE_MODE` 为 `ON` 系列——`ON_LOW_LIGHT_BOOST_BRIGHTNESS_PRIORITY` 除外；支持的档位查 `CONTROL_AE_AVAILABLE_PRIORITY_MODES`。

### Q35. CCT 模式（`COLOR_CORRECTION_MODE_CCT`）怎么用？为什么必须关 AWB？ ★★

（API 36）`CONTROL_AWB_MODE = OFF` + `COLOR_CORRECTION_MODE = CCT` + `COLOR_CORRECTION_COLOR_TEMPERATURE`（K）+ `COLOR_CORRECTION_COLOR_TINT`；可请求范围查 `COLOR_CORRECTION_COLOR_TEMPERATURE_RANGE`。AWB 开着时设备自己决定白平衡，CCT 被忽略，所以必须先关。

### Q36. `EXTENSION_NIGHT_MODE_INDICATOR` 是做什么的？与低光增强 AE 状态有何不同？ ★★

- `EXTENSION_NIGHT_MODE_INDICATOR`（API 36，结果 Key）：`ON` 表示设备检测到弱光，**建议改用夜景扩展**去拍高质量照片；`OFF`/`UNKNOWN` 为不推荐/未知；
- `CONTROL_LOW_LIGHT_BOOST_STATE`（API 35）：当前低光增强 AE **是否正在提亮预览**；
- 一个是"该换拍摄模式了"的建议，一个是"预览提亮中"的状态。

### Q37. 手电筒强度（API 33）与会话内手动闪光强度（API 35）有什么区别？ ★★

| | 手电筒强度（API 33） | 手动闪光强度（API 35） |
|---|---|---|
| 入口 | `CameraManager.turnOnTorchWithStrengthLevel()` / `getTorchStrengthLevel()` | `CaptureRequest.FLASH_STRENGTH_LEVEL`（`FLASH_MODE` 为 `SINGLE`/`TORCH` 时生效） |
| 是否需要相机 | 不需要打开相机 | 在捕获会话内 |
| 档位信息 | `FLASH_INFO_STRENGTH_DEFAULT_LEVEL` / `_MAXIMUM_LEVEL` | `FLASH_SINGLE_STRENGTH_DEFAULT_LEVEL`/`_MAX_LEVEL`、`FLASH_TORCH_STRENGTH_DEFAULT_LEVEL`/`_MAX_LEVEL` |
| 回调 / 结果 | `TorchCallback.onTorchStrengthLevelChanged()` | `CaptureResult.FLASH_STRENGTH_LEVEL` |

判断支持：最大档大于 1；档位只是"支持的级数"（控制粒度），不对应物理功率单位。

### Q38. 读出时间戳（API 34）是什么？相比曝光时间戳有什么优势？ ★★★

- 能力位 `SENSOR_READOUT_TIMESTAMP == HARDWARE`；对输出流 `OutputConfiguration.setReadoutTimestampEnabled(true)`；回调 `CaptureCallback.onReadoutStarted()` 紧跟 `onCaptureStarted()` 之后，时间戳是"读出开始"而非"曝光开始"；
- 优势：固定帧率下"读出开始"的间隔是固定的，而"曝光开始"会随 AE 改变曝光时长而漂移——做帧节奏分析、稳定对齐时更可用。

### Q39. `OutputConfiguration.setTimestampBase()` 的五个时间基分别适合什么？做音画同步选哪个？ ★★★

| 时间基 | 特点 |
|---|---|
| `TIMESTAMP_BASE_DEFAULT` | 设备按输出 surface 属性决定；`SurfaceView` 默认为 `CHOREOGRAPHER_SYNCED` |
| `TIMESTAMP_BASE_SENSOR` | `SENSOR_INFO_TIMESTAMP_SOURCE` 指定的传感器时间基，可与 `onCaptureStarted` 对上 |
| `TIMESTAMP_BASE_MONOTONIC` | 近似 `SystemClock.uptimeMillis()` 时基，**可直接用于音画同步** |
| `TIMESTAMP_BASE_REALTIME` | 近似 `SystemClock.elapsedRealtime()` 时基，**不能直接用于音画同步** |
| `TIMESTAMP_BASE_CHOREOGRAPHER_SYNCED` | 用显示端 choreographer 脉冲覆盖时间戳，仅对固定帧率生效，不该用于音画同步 |

选法：录像做音画同步选 `MONOTONIC`；预览追求顺滑可用默认（`SurfaceView` 自动是 `CHOREOGRAPHER_SYNCED`）。

### Q40. `MIRROR_MODE_AUTO` 的默认规则是什么？ ★

前摄水平镜像，后摄与外接相机不镜像。可用 `MIRROR_MODE_NONE/H/V` 显式关闭或改方向——典型用途是前摄自拍预览与录制流希望一致（预览镜像、录制不镜像），或后摄扫描类应用要翻转画面。（→《接口文档》6.6.4）

## 六、形态、扩展与 Intent

### Q41. 折叠屏上传感器方向为什么要用 `INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP`？ ★★

静态的 `SENSOR_ORIENTATION` 假设相机与屏幕的相对关系固定；折叠屏在展开/折叠之间切换时，后摄相对屏幕的角度可能改变。API 32 的映射给出每个折叠状态（`NORMAL`/`FOLDED`）下各自的传感器方向（`getSensorOrientation(deviceState)`），应用在收到设备状态变化后重新计算预览旋转与 `JPEG_ORIENTATION`。API 34 增加 `Builder` 便于测试与模拟。

### Q42. Camera Extensions（Camera2 接口）从哪个版本开始？之后各版加了什么？ ★★

- **API 31**：`CameraDevice.createExtensionSession()` + `CameraExtensionCharacteristics`，5 种模式（`NIGHT/HDR/BOKEH/BEAUTY/AUTOMATIC`）；
- **API 33**：`EXTENSION_FACE_RETOUCH`、按模式查可用请求/结果 Key（`getAvailableCaptureRequestKeys/ResultKeys`）、`onCaptureResultAvailable()` 回调完整结果；
- **API 34**：postview、处理进度、实时拍摄延迟、效果强度（`EXTENSION_STRENGTH`）与当前类型（`EXTENSION_CURRENT_TYPE`）；
- **API 35**：`get(int, Key)`/`getKeys(int)` 查扩展后的特性，`onCaptureFailed()` 带原因。

### Q43. 扩展的 postview、处理进度、实时延迟、效果强度分别解决什么体验问题？ ★★

| API | 解决的体验问题 |
|---|---|
| postview（`isPostviewAvailable`/`setPostviewOutputConfiguration`） | 夜景等长处理时先给一张较粗的图占位，避免快门后长时间空白 |
| 处理进度（`onCaptureProcessProgressed`） | 进度条/动画有真实依据 |
| 实时延迟（`getRealtimeStillCaptureLatency()` → `StillCaptureLatency`） | 拍摄前就能告诉用户"这次要等多久"（捕获延迟 + 处理延迟） |
| 效果强度（`EXTENSION_STRENGTH` 0–100） | 用户可调美颜/虚化强弱；0 表示不做后处理、返回普通帧 |

### Q44. 预览防抖（`PREVIEW_STABILIZATION`）与传统的 `CONTROL_VIDEO_STABILIZATION_MODE_ON` 有何不同？代价？ ★★

传统 `ON` 模式下预览与录制的防抖效果可能不一致，预览看到的和成片不同；`PREVIEW_STABILIZATION`（API 33）让预览连同所有非 RAW 流以**同等质量**被稳定，追求所见即所得。代价：视场在水平、垂直方向各最多缩小 20%（上下左右各 10%）。（→《学习文档》5.6）

### Q45. `MediaStore.ACTION_MOTION_PHOTO_CAPTURE` 怎么用？ ★

（API 36）请求系统相机拍**动态照片**（Motion Photo）：

- 调用方需传 `EXTRA_OUTPUT` 或 `ClipData` 指定保存位置；
- 若应用声明了 `CAMERA` 权限但未获授予，使用该 action 会抛 `SecurityException`；
- 拍完不会广播 `ACTION_NEW_PICTURE`；
- `_SECURE` 变体用于锁屏等安全场景，响应方不得展示设备上已有的照片/视频。

### Q46. `CameraDevice.setCameraAudioRestriction()`（API 30）是做什么的？ ★

带光学防抖等对振动敏感的硬件，录像可能被铃声、闹钟带来的振动或声音破坏。会话期间调用它可抑制振动（`AUDIO_RESTRICTION_VIBRATION`）、声音（`_VIBRATION_SOUND`），或恢复默认（`_NONE`）。典型用途：长曝光/录像期间避免来电振动毁片。

## 七、实战场景

### Q47. 场景：视频会议 App，暗光、人不在画面中心、还要省电。用哪些新 API？ ★★★

| 需求 | API | 注意 |
|---|---|---|
| 省电 + 暗光可用的流 | `OutputConfiguration.setStreamUseCase(SCALER_AVAILABLE_STREAM_USE_CASES_VIDEO_CALL)`（API 33） | 建会话前设置；设备可让传感器跑低分辨率省电 |
| 人保持在画面里 | `CONTROL_AUTOFRAMING = ON`（API 34） | 查 `CONTROL_AUTOFRAMING_AVAILABLE`；开启后缩放与视频防抖控制失效 |
| 暗处预览可见 | `CONTROL_AE_MODE = ON_LOW_LIGHT_BOOST_BRIGHTNESS_PRIORITY`（API 35） | 结果里确认 `CONTROL_AE_MODE` 生效，再看 `CONTROL_LOW_LIGHT_BOOST_STATE` |

三者的共同纪律：先查能力，再设置，最后在结果里确认。

### Q48. 场景：旗舰 200MP 传感器，白天要拍高分辨率照片，晚上要有好的弱光表现。怎么设计？ ★★★

- 白天拍照：`SENSOR_PIXEL_MODE = MAXIMUM_RESOLUTION`，流配置查 `SCALER_STREAM_CONFIGURATION_MAP_MAXIMUM_RESOLUTION`，保证组合看 `SCALER_MANDATORY_MAXIMUM_RESOLUTION_STREAM_COMBINATIONS`；
- 晚上或预览：保持默认（像素合并）模式，弱光与噪声表现更好；
- 两种模式的流配置不能在同一请求里混用（除非两张表都列出）；跨越模式/镜头的输出用 `MultiResolutionImageReader` 统一接收；
- 加分：若设备支持 `REQUEST_AVAILABLE_CAPABILITIES_REMOSAIC_REPROCESSING`，可对合并 RAW 做 remosaic 再处理，兼顾弱光与分辨率。

### Q49. 场景：相机应用升级 targetSdk 到 37，需要做哪些适配？ ★★★

1. **大屏适配不能再停用**：在 sw ≥ 600dp 的显示屏上，方向、可调整大小、宽高比限制一律被忽略——移除对 `PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY` 的依赖，让 Activity 可调整大小，按窗口尺寸而非屏幕尺寸布局取景器；
2. **方向与折叠态**：用 `INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP` 跟随设备状态修正方向；应用已自适应时可把 `SCALER_ROTATE_AND_CROP` 设为 `NONE`，不让框架再做兜底换算；
3. **后台音频**：后台请求音频焦点/播放/调音量须有前台服务——录像前请求焦点的流程要核对前台服务声明；
4. **前台服务**：`foregroundServiceType="camera"` 必须声明 `FOREGROUND_SERVICE_CAMERA` 权限（API 34 起）。

### Q50. 场景：做一个通用相机 SDK，如何设计"能力探测 + 降级"层？ ★★★

分三层（B 层实践）：

1. **版本门控层**：把所有新 API 的调用收敛到按 `SDK_INT` 分派的实现类里（如 `Api35Impl.lowLightBoost()`），业务代码不直接碰新常量；
2. **能力探测层**：打开相机前集中查询一次并缓存——能力位（`REQUEST_AVAILABLE_CAPABILITIES_*`）、可用模式（`CONTROL_*_AVAILABLE_*`、`SCALER_AVAILABLE_*`）；会话级问题在 API 35+ 上走 `CameraDeviceSetup.isSessionConfigurationSupported()`，低版本回落到"打开后用 `CameraDevice.isSessionConfigurationSupported()`";
3. **降级链层**：每个功能定义降级顺序（低光增强 → 夜景扩展 → 普通预览；10 位 → 8 位 SDR；变焦比例 → 裁剪框），设置后在 `CaptureResult` 里校验是否生效，未生效就走下一档。

用 CameraX 的话，第 2 层可交给库：`CameraInfo` 的各 `isXxxSupported()` 与 1.5 起的 `SessionConfig` 能力查询。

---

## 附录：与其它资料的对照

| 主题 | 本题集 | 深入资料 |
|---|---|---|
| 新 API 逐版本清单与语义 | 板块一~六 | 《Android_Camera_接口文档》第 6 章 |
| 变焦比例、10 位输出、预览防抖、扩展、Ultra HDR、广色域的机制 | Q7~Q9、Q17、Q42~Q44 | 《Android_Camera_学习文档》2.5.4、5.1、5.2、5.4、5.6、7.4、7.6 |
| 离线会话源码级 | Q28 | 《Android_Camera_OfflineSession文档》 |
| 会话配置查询 | Q26/Q27 | 《Android_Camera_学习文档》2.7.3 |
| 大屏/折叠屏适配 | Q41/Q49 | 《Android_Camera_多形态与多窗口适配文档》 |
| CameraX 侧对应 API | Q50 | 《Android_Camera_接口文档》第 2 章 |
