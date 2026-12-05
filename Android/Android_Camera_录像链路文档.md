# Android Camera 录像链路文档（Camera → 编码 → 封装 / 推流）

> 本文讲清"相机画面如何变成一段可播放的视频"，以及"如何变成一路可直播的流"：Camera2/CameraX 的录像会话怎么搭、MediaCodec 怎么编、MediaMuxer 怎么封装、音频怎么同步、推流与文件录制差在哪，最后给一套延迟/丢帧/故障的定位方法。
>
> 整理日期：2026-12-05。事实来源：Android SDK `api-versions.xml`（android-36，各媒体 API 的 `since`）、AOSP 媒体与相机源码、AndroidX `camera-video` 1.7.0-rc01 与 CameraX 发布说明、Android 16 CDD（MPC 的录制要求）。A 层为可逐条对应的官方内容，B 层为工程经验。

## 文档结构

| 章节 | 内容 |
|---|---|
| 第 1 章 录像链路全景 | 端到端数据流、三条实现路线、时间戳与同步的三个域 |
| 第 2 章 Camera2 侧的录像会话 | 流组合、MediaRecorder 路线、MediaCodec 路线、会话控制、高速/慢动作 |
| 第 3 章 编码 | MediaCodec 用法、参数选择、10 位/HDR、质量与性能 |
| 第 4 章 封装与文件 | MediaMuxer、CameraX 的 Media3 Muxer、暂停/恢复与 PTS、元数据 |
| 第 5 章 音频 | 采集、编码、音画同步与漂移、静音 |
| 第 6 章 CameraX 录像实践 | Recorder/Quality、事件与错误码、输出选项、高级配置、常见问题 |
| 第 7 章 推流（直播） | 与文件录制的差异、低延迟参数、协议与延迟预算、弱网 |
| 第 8 章 性能、调试与故障 | 起录延迟、丢帧定位、热与功耗、故障速查 |
| 第 9 章 速记 | 高频结论 |
| 附录 | 官方源索引、术语、修改记录 |

## 与其它文档的关系

- 相机请求/会话与元数据 →《Android_Camera_接口文档》第 1、5、6 章；
- 保证的流组合（录像需要哪些流）→《Android_Camera_测试与认证体系文档》第 6 章；
- 起录延迟、编码器预热、帧率稳定与热 →《Android_Camera_性能分析文档》5.6、第 7 章；
- CameraX 的 VideoCapture/Recorder 基础 →《Android_Camera_接口文档》2.5、2.8.5；
- 预览显示（录制时同时看取景器）→《Android_Camera_显示链路文档》。

## 建议阅读路径

- **应用开发（用 CameraX）**：1 → 6 → 4.3 → 8；
- **应用开发（用 Camera2 自建）**：1 → 2 → 3 → 4 → 5 → 8；
- **直播/推流**：1 → 2（或 6）→ 7 → 8；
- **系统/性能方向**：1.3 → 3.4 → 8。

---

# 第 1 章 录像链路全景

## 1.1 端到端数据流

```mermaid
flowchart LR
    subgraph Camera[相机侧]
        S[Sensor] --> ISP[ISP/3A] --> HAL[HAL] --> PRIV[PRIV 流<br/>预览]
        HAL --> ENCIN[PRIV 流<br/>编码器输入 Surface]
    end
    subgraph Video[视频编码]
        ENCIN --> VE[MediaCodec 编码器<br/>AVC/HEVC]
        VE --> MUX[MediaMuxer / Media3 Muxer]
    end
    subgraph Audio[音频]
        MIC[麦克风] --> AR[AudioRecord / MediaRecorder]
        AR --> AE[AAC 编码器]
        AE --> MUX
    end
    MUX --> FILE[(MP4/WebM 文件)]
```

关键点（A 层 + B 层）：
- 相机只负责往 **Surface** 里写帧；录像的"编码器输入 Surface"是 `MediaCodec.createInputSurface()`（API 18）或 `MediaRecorder.getSurface()`（API 21，`VideoSource.SURFACE`）；
- 编码器输出**压缩码流**（带 `BufferInfo.presentationTimeUs`），由 Muxer 按轨道写入；
- 音频走独立链路，最终在 Muxer 里按时间戳与视频对齐；
- 预览与编码是**两条流**（同一会话的两个输出），因此需要保证流组合（第 2.1 节）。

## 1.2 三条实现路线

| 路线 | 组成 | 优点 | 缺点 | 适用 |
|---|---|---|---|---|
| **MediaRecorder** | 系统封装的"相机+编码+封装" | 代码最少、稳定 | 可控性差（码率/帧率/GOP 有限）、难做自定义处理 | 简单录制 |
| **MediaCodec + MediaMuxer** | 自己管编码与封装 | 全参数可控、可接自定义处理/推流 | 代码多、要处理 buffer 与时间戳 | 专业录制/推流 |
| **CameraX `Recorder`** | CameraX 封装（内部走 MediaCodec + Media3 Muxer，1.6+） | API 简洁、自动处理旋转/镜像/暂停恢复/错误 | 极端定制受限（可用 Camera2Interop 补） | 绝大多数应用 |

## 1.3 时间戳与同步的三个域（B 层，A 层锚点）

| 域 | 来源 | 用途 |
|---|---|---|
| 相机时间戳 | `CaptureResult.SENSOR_TIMESTAMP`（ns，`SENSOR_INFO_TIMESTAMP_SOURCE` 决定时基） | 帧的"拍摄时刻"；与音频对齐的基准之一 |
| 编码器 PTS | `MediaCodec.BufferInfo.presentationTimeUs`（µs） | Muxer 写样本的时间轴；音画同步的实际依据 |
| 音频时间戳 | `AudioRecord.getTimestamp()`（API 24）/ 音频帧计数 | 音频轨 PTS；与视频对齐 |

实践要点：
- **统一时基**：视频 PTS 与音频 PTS 必须落在同一时间轴（通常是 `System.nanoTime()`/`elapsedRealtimeNanos` 的单调时基）；
- **偏移与漂移**：音视频启动时刻不同（麦克风/编码器延迟不同），需要记录"第一帧音频/视频的实际时刻"做偏移；长时间录制还要防采样率漂移（B 层）；
- **暂停/恢复**：暂停期间时间轴如何处理（跳过 vs 连续）会直接影响播放器行为，见 4.3。

## 1.4 与拍照链路的差异

| 维度 | 拍照 | 录像 |
|---|---|---|
| 数据形态 | 单帧（JPEG/RAW） | 连续码流 |
| 会话 | 可短会话 | 长会话，期间参数可变 |
| 背压 | 单帧慢影响小 | 编码/封装慢会**反压相机**（丢帧/卡顿） |
| 方向 | 单张 Exif | 轨道元数据或逐帧旋转 |
| 失败恢复 | 重拍 | 文件可恢复性（Media3 Muxer 的崩溃恢复） |

---

# 第 2 章 Camera2 侧的录像会话

## 2.1 流组合

录像会话至少两条输出（A 层，保证组合见《测试与认证体系文档》6.3）：
- **预览**：`PRIV`（`SurfaceView`/`SurfaceTexture`/`ImageReader` 的 surface）；
- **编码器输入**：`PRIV`（`MediaCodec` 输入 surface 或 `MediaRecorder.getSurface()`）。

保证组合（A 层）：
- LIMITED 起保证 `PRIV PREVIEW + PRIV RECORD`（高分辨率录像）、`PRIV PREVIEW + PRIV RECORD + JPEG RECORD`（录像 + 视频快照）；
- 10 位/HDR 录像还要看 `SCALER_MANDATORY_TEN_BIT_OUTPUT_STREAM_COMBINATIONS` 与动态范围档位（接口文档 6.6.2）；
- 高速录像走 `createConstrainedHighSpeedCaptureSession`，组合由 `StreamConfigurationMap.getHighSpeedVideoSizes()`/`getHighSpeedVideoFpsRangesFor()` 约束。

## 2.2 MediaRecorder 路线

`MediaRecorder` 把"编码 + 封装"打包，最小实现（Java）：

```java
// 1) 配置 MediaRecorder（顺序固定：source → format → encoder → output → prepare）
MediaRecorder recorder = new MediaRecorder();
recorder.setVideoSource(MediaRecorder.VideoSource.SURFACE);      // API 21+
recorder.setAudioSource(MediaRecorder.AudioSource.CAMCORDER);
recorder.setOutputFormat(MediaRecorder.OutputFormat.MPEG_4);
recorder.setVideoEncoder(MediaRecorder.VideoEncoder.H264);
recorder.setAudioEncoder(MediaRecorder.AudioEncoder.AAC);
recorder.setVideoSize(1920, 1080);
recorder.setVideoFrameRate(30);
recorder.setVideoEncodingBitRate(20_000_000);
recorder.setOrientationHint(jpegOrientation);                    // API 9+，写旋转元数据
recorder.setMaxDuration(60_000);                                 // 可选
recorder.setOutputFile(outputFile);
recorder.prepare();

// 2) 用 recorder.getSurface()（API 21+）作为会话的编码输出
Surface recorderSurface = recorder.getSurface();
List<Surface> outputs = Arrays.asList(previewSurface, recorderSurface);
session = device.createCaptureSession(outputs, stateCallback, handler);

// 3) 会话就绪后开始录制，并下发 TEMPLATE_RECORD 重复请求
recorder.start();
CaptureRequest.Builder b = device.createCaptureRequest(CameraDevice.TEMPLATE_RECORD);
b.addTarget(previewSurface);
b.addTarget(recorderSurface);
session.setRepeatingRequest(b.build(), captureCallback, handler);

// 4) 停止：先停请求，再 stop（顺序反了会丢尾帧/损坏文件）
session.stopRepeating();
session.abortCaptures();
recorder.stop();      // 触发文件收尾
recorder.release();
```

要点：
- **调用顺序**：`setVideoSource` → `setOutputFormat` → `setVideoEncoder` → `setOutputFile` → `prepare()`；顺序错会抛 `IllegalStateException`；
- **pause/resume**（API 24）：`recorder.pause()`/`resume()`，语义与 CameraX 的 `Recording.pause/resume` 一致；
- **时长/大小限制**：`setMaxDuration`/`setMaxFileSize` 触发 `MEDIA_RECORDER_INFO_MAX_DURATION_REACHED`/`MAX_FILESIZE_REACHED`；`setNextOutputFile`（API 26）可无缝分段；
- **停止顺序**：`stopRepeating` → `abortCaptures` → `stop`，否则可能丢最后一帧或文件损坏（B 层经验）。

## 2.3 MediaCodec 路线

需要全参数控制（码率模式、GOP、HDR、推流）时自己搭：

```java
// 1) 配置视频编码器
MediaFormat format = MediaFormat.createVideoFormat("video/avc", 1920, 1080);
format.setInteger(MediaFormat.KEY_COLOR_FORMAT,
        MediaCodecInfo.CodecCapabilities.COLOR_FormatSurface);   // API 18
format.setInteger(MediaFormat.KEY_BIT_RATE, 20_000_000);
format.setInteger(MediaFormat.KEY_FRAME_RATE, 30);
format.setInteger(MediaFormat.KEY_I_FRAME_INTERVAL, 1);          // 秒
format.setInteger(MediaFormat.KEY_BITRATE_MODE,
        MediaCodecInfo.EncoderCapabilities.BITRATE_MODE_CBR);    // API 21
MediaCodec encoder = MediaCodec.createEncoderByType("video/avc");
encoder.configure(format, null, null, MediaCodec.CONFIGURE_FLAG_ENCODE);
Surface inputSurface = encoder.createInputSurface();             // API 18
encoder.start();

// 2) inputSurface 作为相机会话的输出；isRecording=true 时每帧都写
// 3) 停止时发 EOS，然后把输出码流 drain 到 muxer
encoder.signalEndOfInputStream();
// drain 循环：dequeueOutputBuffer → muxer.writeSampleData(track, buffer, info)
// （info.flags 含 BUFFER_FLAG_CODEC_CONFIG 时不要写样本；直到 BUFFER_FLAG_END_OF_STREAM）
```

要点：
- **持久化 Surface**：`createPersistentInputSurface()`（API 23）+ `setInputSurface()`（API 23）可跨会话复用编码器输入，减少重建开销（起录更快）；
- **异步模式**：`setCallback(Handler, Callback)`（API 21）比同步 `dequeueOutputBuffer` 更省线程；
- **运行时调参**：`setParameters(Bundle)` 支持 `PARAMETER_KEY_VIDEO_BITRATE`（API 19，动态改码率）、`PARAMETER_KEY_REQUEST_SYNC_FRAME`（API 19，请求 I 帧）、`PARAMETER_KEY_LOW_LATENCY`（API 30，低延迟模式）。

## 2.4 会话与请求控制

| 控制 | API | 说明 |
|---|---|---|
| 重复请求模板 | `TEMPLATE_RECORD` | 录像常用模板（与 PREVIEW 的 3A 策略不同） |
| 目标帧率 | `CONTROL_AE_TARGET_FPS_RANGE` | 固定帧率对视频稳定性很重要（如 30,30） |
| 防抖 | `CONTROL_VIDEO_STABILIZATION_MODE_ON`；预览防抖 `PREVIEW_STABILIZATION`（接口文档 6.6.3） | 预览防抖需要保证组合 |
| 光学防抖 | `LENS_OPTICAL_STABILIZATION_MODE` | 与 EIS 可能互斥 |
| 录像中拍照 | `capture()` 单发（优先级高于 repeating） | 需要 JPEG 流在会话里（`PRIV+PRIV+JPEG` 组合） |
| 手电筒 | `FLASH_MODE_TORCH` / `CameraManager.turnOnTorchWithStrengthLevel` | 长时间录像注意发热 |
| 音频限制 | `CameraDevice.setCameraAudioRestriction`（API 30） | 抑制铃声/振动对 OIS 的干扰 |

## 2.5 高速/慢动作（Camera2）

- 用 `createConstrainedHighSpeedCaptureSession`（API 21）创建高速会话，输出 `PRIV` 流；用 `setRepeatingBurst()` 提交固定帧率的请求；
- 帧率与尺寸必须来自 `StreamConfigurationMap.getHighSpeedVideoSizes()` / `getHighSpeedVideoFpsRangesFor(size)`；
- 慢动作的"慢"是**播放侧**效果：以 120/240fps 录制，播放器按 30fps 播放即 4×/8× 慢；也可在封装时拉伸 PTS（B 层做法，注意音轨处理）；
- CameraX 侧用 `HighSpeedVideoSessionConfig`（1.5 实验 → 1.6 稳定），见 6.4。

---

# 第 3 章 编码

## 3.1 MediaCodec 基本用法

- 输入：编码器只接受 **Surface** 输入（`COLOR_FormatSurface`），从相机直接喂帧，避免 CPU 拷贝；
- 输出：`dequeueOutputBuffer` 拿到 `ByteBuffer` + `BufferInfo`（`offset/size/presentationTimeUs/flags`）；
- 标志：`BUFFER_FLAG_CODEC_CONFIG`（SPS/PPS，交给 Muxer 的 `addTrack` 格式而不是写样本）、`BUFFER_FLAG_KEY_FRAME`、`BUFFER_FLAG_END_OF_STREAM`；
- 生命周期：`configure → start → (queue/drain) → stop → release`；异常时 `reset()` 复用实例。

## 3.2 参数选择

| 参数 | Key（MediaFormat） | 建议（B 层） |
|---|---|---|
| MIME | — | 兼容性优先 `video/avc`（H.264）；高压缩/10 位用 `video/hevc` |
| Profile/Level | `KEY_PROFILE`/`KEY_LEVEL` | 1080p30 常用 AVC High@4.0；4K 用 High@5.1+；用 `CodecCapabilities` 校验 |
| 分辨率/帧率 | `KEY_WIDTH`/`KEY_HEIGHT`/`KEY_FRAME_RATE` | 与相机流一致；4K60 需要设备/编码器能力（MPC 35 门槛） |
| 码率 | `KEY_BIT_RATE` | 1080p30 约 10–20 Mbps，4K30 约 40–60 Mbps（内容相关） |
| 码控 | `KEY_BITRATE_MODE`：`BITRATE_MODE_CBR`/`VBR`/`CQ`（API 21） | 录像 VBR；直播 CBR；`CBR_FD`（API 31）用于更严格恒定码率 |
| I 帧间隔 | `KEY_I_FRAME_INTERVAL`（秒） | 录像 1s；直播 1–2s（兼顾秒开与码率） |
| B 帧 | 编码器默认策略（部分厂商提供私有参数键） | 录像可开；**直播必须关**（增加延迟） |
| 低延迟 | `PARAMETER_KEY_LOW_LATENCY`（API 30） | 直播/视频通话开启 |

## 3.3 10 位与 HDR 视频

- 能力：`REQUEST_AVAILABLE_CAPABILITIES_DYNAMIC_RANGE_TEN_BIT` + `DynamicRangeProfiles`（接口文档 6.6.2）；CameraX 1.4 起支持 HLG + 10 位 HEVC 编码（A 层，发布说明）；
- 编码器：`video/hevc` + `MediaCodecInfo.CodecProfileLevel.HEVCProfileMain10`（HDR10 用 `HEVCProfileMain10HDR10`）；
- 色彩元数据：`MediaFormat.KEY_COLOR_STANDARD`（如 `COLOR_STANDARD_BT2020`）、`KEY_COLOR_TRANSFER`（HLG 用 `COLOR_TRANSFER_HLG`）、`KEY_COLOR_RANGE`（API 24）、`KEY_HDR_STATIC_INFO`（API 24）；
- 端到端：相机输出 `YCBCR_P010`/10 位 PRIV → 编码器 Main10 → Muxer 写入 HDR 元数据；播放侧需 HDR 屏与解码器支持；
- 10 位链路的流组合要查 `SCALER_MANDATORY_TEN_BIT_OUTPUT_STREAM_COMBINATIONS`。

## 3.4 质量与性能

- **编码器预热**：首次 `configure/start` 可能耗时数百毫秒（查找编码器、分配缓冲），起录前预热可显著降低首帧延迟（→《性能分析文档》5.6）；
- **复杂度档位**：`EncoderCapabilities.getComplexityRange()` 可调（部分编码器），画质/功耗折中；
- **热**：4K/60fps/10 位编码功耗高，长时间录制会触发热降频——用 `PowerManager.getThermalHeadroom` 预测并降档（→《性能分析文档》7.2）；
- **丢帧**：编码器输出慢会反压相机（BufferQueue 满）→ 相机丢帧；监控 `RecordingStats`/编码器队列。

---

# 第 4 章 封装与文件

## 4.1 MediaMuxer（API 18）

```java
MediaMuxer muxer = new MediaMuxer(path, MediaMuxer.OutputFormat.MUXER_OUTPUT_MPEG_4);
int videoTrack = muxer.addTrack(videoFormat);     // 来自 encoder.getOutputFormat()
int audioTrack = muxer.addTrack(audioFormat);
muxer.start();
muxer.writeSampleData(videoTrack, buffer, info);  // info.presentationTimeUs 决定时间轴
muxer.writeSampleData(audioTrack, buffer, info);
muxer.stop();                                     // 写 moov，收尾
muxer.release();
```

要点：
- `addTrack` 必须在 `start` 之前；`writeSampleData` 的 `BufferInfo` 必须带正确的 `presentationTimeUs` 与 `flags`；
- 视频/音频各一条 track 即可覆盖绝大多数场景；WebM 用 `MUXER_OUTPUT_WEBM`（API 21）；
- `setOrientationHint`/`setLocation` 写元数据；FileDescriptor 构造（API 26）支持 SAF/管道输出。

## 4.2 CameraX 的 Media3 Muxer（A 层）

CameraX 1.6 起 `VideoCapture` 默认集成 **Media3 Muxer**（发布说明）：
- 性能更好（多路复用效率）；
- **崩溃恢复**：录制中应用意外终止时，已写入的数据不易损坏——这对"拍到一半被杀"的体验很关键。

## 4.3 暂停/恢复与 PTS

- `Recording.pause()/resume()`（CameraX）或 `MediaRecorder.pause()/resume()`（API 24）：暂停期间不产生新样本；
- 时间轴两种处理（B 层）：
  - **连续时间轴**（暂停期间时间照走，恢复后 PTS 继续增长）→ 播放时暂停段表现为"静止"或空洞；
  - **压缩时间轴**（恢复后 PTS 接在暂停点之后）→ 播放时无缝衔接；
- CameraX/MediaRecorder 的具体行为由实现决定；自研 MediaCodec 路线要自己决定并对齐音频 PTS，否则音画不同步；
- 剪辑点：I 帧对齐能让播放器 seek 更准；暂停恢复点最好强制一个 I 帧（`PARAMETER_KEY_REQUEST_SYNC_FRAME`）。

## 4.4 元数据

| 元数据 | 写入方式 |
|---|---|
| 旋转 | `MediaMuxer.setOrientationHint` / `MediaRecorder.setOrientationHint` / CameraX `setTargetRotation` |
| 位置 | `setLocation`（Muxer API 19 / Recorder `setLocation`） |
| 时长 | Muxer 在 `stop()` 时按样本计算；异常中断可能缺失（Media3 Muxer 缓解） |
| HDR | `MediaFormat` 的 color/HDR keys（3.3） |

---

# 第 5 章 音频

## 5.1 采集

| 路线 | API | 说明 |
|---|---|---|
| MediaRecorder 内置 | `setAudioSource(MediaRecorder.AudioSource.CAMCORDER)` | 最简单；CAMCORDER 针对录像调优（可能带降噪/AGC） |
| 自采 + 自编 | `AudioRecord`（`AudioFormat` 48kHz/16bit/立体声） | 可控；需自己做 AAC 编码 |
| 音频源选择 | `MIC`/`CAMCORDER`/`VOICE_RECOGNITION`/`UNPROCESSED`（API 24） | 录像默认 CAMCORDER；`UNPROCESSED` 关处理但兼容性差 |

## 5.2 编码

- AAC LC（`audio/mp4a-latm`，`KEY_AAC_PROFILE`），采样率 48kHz、立体声、码率 128–256kbps（B 层常用值）；
- MediaCodec 编码音频时输入是 PCM `ByteBuffer`（非 Surface），注意 `KEY_CHANNEL_COUNT`/`KEY_SAMPLE_RATE`/`KEY_BIT_RATE`；
- 音频帧大小固定（1024 samples/frame），PTS 按采样数累计，**不要用系统时钟**（会漂移）。

## 5.3 同步与漂移

- 起录对齐：记录首帧视频与首帧音频的采集时刻，算偏移；
- 长录漂移：按样本数计算音频 PTS、按帧号计算视频 PTS，二者用同一时基；发现漂移时以音频为基准微调视频 PTS（B 层）；
- 蓝牙耳机：麦克风路径延迟大且不稳定，直播场景要评估（或强制本机麦克风）；
- 回声：视频通话/直播用 `AcousticEchoCanceler`（AEC）与 `NoiseSuppressor`（视场景）。

## 5.4 静音与音轨

- CameraX：`PendingRecording.withAudioEnabled(boolean initialMuted)`（1.5）——可"带音轨但初始静音"，后续 `Recording.mute(boolean)` 切换（`Recording.mute` 已有 API）；
- 权限：`RECORD_AUDIO` 运行时权限；无权限时要么无音轨，要么明确提示（不要静默产出无声视频）。

---

# 第 6 章 CameraX 录像实践

## 6.1 组成

```kotlin
val recorder = Recorder.Builder()
    .setQualitySelector(
        QualitySelector.from(Quality.FHD, FallbackStrategy.higherQualityOrLowerThan(Quality.FHD)))
    .build()
val videoCapture = VideoCapture.withOutput(recorder)      // 1.6 稳定
// 绑定：Preview + VideoCapture（可再加 ImageCapture）
```

- `Quality`：`SD`/`HD`/`FHD`/`UHD`（1.7 增 `QHD`）；实际选中的用 `videoCapture.getSelectedQuality()`（1.5+）查；
- `FallbackStrategy`：目标画质不支持时的回退策略（更高或更低）；
- 能力查询：`Recorder.getVideoCapabilities(cameraInfo)`、`VideoCapabilities.getSupportedDynamicRanges()`、`isStabilizationSupported()`。

## 6.2 事件与错误码

`VideoRecordEvent` 子类：`Start`、`Status`（含 `RecordingStats`：`getRecordedDurationNanos()`/`getNumBytesRecorded()`/`getAudioStats()`）、`Pause`、`Resume`、`Finalize`。

`VideoRecordEvent.Finalize` 的常见错误码（A 层，`VideoRecordEvent.Finalize.ERROR_*`）：

| 错误码 | 含义 |
|---|---|
| `ERROR_NONE`（0） | 正常结束 |
| `ERROR_UNKNOWN`（1） | 未知错误 |
| `ERROR_FILE_SIZE_LIMIT_REACHED`（2） | 达到文件大小限制 |
| `ERROR_INSUFFICIENT_STORAGE`（3） | 存储不足（1.5 起触发） |
| `ERROR_SOURCE_INACTIVE`（4） | 源失效（如相机被关闭） |
| `ERROR_INVALID_OUTPUT_OPTIONS`（5） | 输出选项非法 |
| `ERROR_ENCODING_FAILED`（6） | 编码失败 |
| `ERROR_RECORDER_ERROR`（7） | Recorder 内部错误 |
| `ERROR_NO_VALID_DATA`（8） | 无有效数据 |
| `ERROR_DURATION_LIMIT_REACHED`（9） | 达到时长限制 |
| `ERROR_RECORDING_GARBAGE_COLLECTED`（10） | Recording 对象被回收但未停止 |

## 6.3 输出选项

| 选项 | 用途 |
|---|---|
| `FileOutputOptions` | 直接写文件 |
| `MediaStoreOutputOptions` | 写入相册（推荐给用户可见的视频） |
| `FileDescriptorOutputOptions`（API 26） | SAF/管道/自定义输出 |

结果：`Finalize.getOutputResults()` → `OutputResults.getOutputUri()`。

## 6.4 高级配置

| 能力 | API | 版本 |
|---|---|---|
| 动态范围（HDR） | `VideoCapture.Builder.setDynamicRange(DynamicRange.HLG_10_BIT)` | 1.3+ |
| 镜像 | `VideoCapture.Builder.setMirrorMode(MirrorMode.MIRROR_MODE_ON_FRONT_ONLY)` | 1.4 实验 → 1.7 稳定 |
| 视频防抖 | `VideoCapture.Builder.setVideoStabilizationEnabled(true)` | 1.4 |
| 目标帧率 | `VideoCapture.Builder.setTargetFrameRate(Range)`；确定性帧率用 `SessionConfig` | 1.3 / 1.5 |
| 高速/慢动作 | `HighSpeedVideoSessionConfig(videoCapture[, preview][, frameRateRange][, slowMotionEnabled])` | 1.5 实验 → 1.6 稳定 |
| 编码格式 | `Recorder.Builder.setVideoMimeType()/setAudioMimeType()`；`getSupportedVideoMimeTypes()`（实验） | 1.7 |
| 音频参数 | `Recorder.Builder.setTargetAudioChannelCount()/setTargetAudioEncodingBitRate()` | 1.7 |
| 画质功能组 | `GroupableFeatures.UHD_RECORDING` 等 + `SessionConfig` | 1.6 |

## 6.5 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 录出的视频没声音 | 没申请 `RECORD_AUDIO` / 没 `withAudioEnabled()` | 运行时权限 + 明确 UI 状态 |
| 录制中切相机失败/黑屏 | 会话不支持跨物理相机切换 | 先停录再切；或用 `MultiResolutionImageReader`/多摄能力 |
| `Finalize.ERROR_INSUFFICIENT_STORAGE` | 磁盘满 | 录前检查剩余空间；监听 Status 提前提示 |
| 暂停后恢复音画不同步 | PTS 处理不一致 | 用 CameraX 的 pause/resume；自研时统一时间轴 |
| 录像中拍照卡顿 | 拍照占用流/带宽 | 用 `capture()` 单发、降低拍照分辨率、避免同时高负载 |
| 录制被中断后文件损坏 | Muxer 未收尾 | 升级 CameraX 1.6+（Media3 Muxer 崩溃恢复） |

---

# 第 7 章 推流（直播）

## 7.1 与文件录制的差异

| 环节 | 文件录制 | 推流 |
|---|---|---|
| 封装 | MediaMuxer 写 MP4 | 不落盘；编码输出直接打包（FLV/TS/RTP） |
| 传输 | 本地文件 | RTMP/RTSP/SRT/WebRTC |
| 码控 | VBR 为主 | **CBR**（稳定带宽） |
| 延迟 | 不敏感 | 敏感（编码、GOP、传输、播放缓冲） |
| 容错 | 文件可恢复 | 断线重连、丢包重传/FEC |

## 7.2 低延迟参数（B 层）

- 码控 `BITRATE_MODE_CBR`；必要时 `CBR_FD`（API 31）；
- **关闭 B 帧**、I 帧间隔 1–2s（太小码率飙升，太大秒开慢）；
- 编码器低延迟：`PARAMETER_KEY_LOW_LATENCY`（API 30）；
- 音频：AAC-LC 或 Opus（WebRTC），帧长 20ms 左右；
- 采集端不要开"高画质优先"的相机模板，避免额外帧延迟。

## 7.3 协议与延迟预算

| 协议 | 典型延迟 | 特点 |
|---|---|---|
| RTMP | 1–3s | 生态成熟（推流到 CDN），基于 TCP，弱网易卡 |
| RTSP | 0.5–2s | 监控常用，TCP/UDP 可选 |
| SRT | 0.5–2s | 抗弱网（ARQ），适合远距离 |
| WebRTC | < 500ms | 超低延迟，NACK/FEC/拥塞控制，适合互动 |

延迟预算拆解（B 层）：采集（1 帧）→ 编码（1–3 帧+编码器缓冲）→ 传输（RTT/抖动缓冲）→ 播放器缓冲（通常最大项）。

## 7.4 弱网与热

- 自适应码率：根据发送队列/丢包/带宽估计动态 `setParameters(PARAMETER_KEY_VIDEO_BITRATE)`；
- 降级顺序：分辨率 → 帧率 → 码率（保证流畅优先）；
- 长时间直播：热与功耗是硬约束（→《性能分析文档》第 7 章），必要时降档或提示用户。

---

# 第 8 章 性能、调试与故障

## 8.1 起录延迟

链路拆解（B 层）：
1. 建/复用会话（几百 ms，取决于流组合与 HAL）；
2. 编码器 `configure/start`（首次可能数百 ms，**预热**可省）；
3. 首帧采集与编码（受 3A 收敛、首帧 I 帧影响）；
4. Muxer 写头。

优化：复用会话与编码器（持久化 input surface）、预建 Muxer、提前申请权限与检查存储、避免起录瞬间切分辨率。

## 8.2 丢帧/卡顿定位

- **trace**：看相机 track 的出帧间隔、编码器输入/输出节奏、Muxer 写入；`CameraX` 的 `VideoRecordEvent.Status` 的字节数增长可判断是否停写；
- **dumpsys**：`adb shell dumpsys media.camera`（相机会话/流）、媒体编解码器状态；
- **判据**：相机出帧正常但文件掉帧 → 编码/封装侧；相机出帧就断 → 会话/带宽/热。

## 8.3 热与功耗

- 4K/60/10 位是功耗大户；壳温升高会触发 HAL/编码器降频；
- 用 `getThermalHeadroom`（API 30）预测，提前降分辨率/帧率（→《性能分析文档》7.2）；
- 录像期间关闭不必要的分析流与高刷预览。

## 8.4 故障速查表

| 症状 | 可能原因 | 排查 |
|---|---|---|
| 起录慢 | 编码器未预热、会话重建、3A 未收敛 | trace + 预热开关对比 |
| 录制卡顿/掉帧 | 编码器过载、码率过高、热降频 | 降码率/分辨率；看 thermal |
| 音画不同步 | PTS 时基不一致、暂停恢复处理 | 统一时基；用 CameraX 默认行为 |
| 文件无法播放 | Muxer 未 stop、轨道缺 config | 检查 `BUFFER_FLAG_CODEC_CONFIG` 与 stop 流程 |
| 视频方向错 | orientation hint/元数据未设 | 设 `setOrientationHint`/`setTargetRotation`（折叠屏注意方向映射） |
| 录制中断文件损坏 | 异常退出 | CameraX 1.6+（Media3 Muxer） |

---

# 第 9 章 速记

- **链路**：相机 → 编码器输入 Surface → MediaCodec → Muxer → 文件；音频独立链路在 Muxer 汇合；
- **三条路线**：MediaRecorder（简单）、MediaCodec+MediaMuxer（可控）、CameraX Recorder（推荐，1.6 起 Media3 Muxer）；
- **关键 API 级别**：`VideoSource.SURFACE`/`getSurface` 21、`createInputSurface` 18、`createPersistentInputSurface`/`setInputSurface` 23、`MediaRecorder.pause/resume` 24、`BITRATE_MODE_*` 21、`COLOR_TRANSFER_HLG` 24、`MediaMuxer` 18；
- **同步**：视频 PTS 与音频 PTS 必须同一时基；暂停/恢复要统一时间轴；长录防漂移；
- **HDR**：10 位 + HLG/HDR10，编码 HEVC Main10，MediaFormat 写 color/HDR 元数据；
- **推流**：CBR、关 B 帧、I 帧 1–2s、低延迟模式；延迟预算里播放器缓冲通常最大。

---

## 附录 A：官方源索引

| 主题 | 链接 |
|---|---|
| MediaCodec | https://developer.android.google.cn/reference/android/media/MediaCodec |
| MediaMuxer | https://developer.android.google.cn/reference/android/media/MediaMuxer |
| MediaRecorder | https://developer.android.google.cn/reference/android/media/MediaRecorder |
| MediaFormat | https://developer.android.google.cn/reference/android/media/MediaFormat |
| AudioRecord | https://developer.android.google.cn/reference/android/media/AudioRecord |
| CameraX VideoCapture / Recorder | https://developer.android.google.cn/media/camera/camerax/video-capture |
| CameraX 发布说明（1.5/1.6/1.7） | https://developer.android.google.cn/jetpack/androidx/releases/camera |
| 相机 10 位输出 | https://source.android.google.cn/docs/core/camera/10-bit-camera-output |

## 附录 B：术语对照

| 术语 | 含义 |
|---|---|
| PTS | Presentation Time Stamp，样本的显示时间戳（µs） |
| GOP | Group of Pictures，两个 I 帧之间的帧组 |
| CBR/VBR | 恒定码率 / 可变码率 |
| EOS | End of Stream，输入结束标志 |
| Muxer | 封装器，把音视频轨道合成容器文件 |
| HLG10 | 10 位 HLG（HDR）动态范围档位 |
| 高速会话 | `CameraConstrainedHighSpeedCaptureSession`，用于 120/240fps 录制 |

## 修改记录

| 日期 | 说明 |
|---|---|
| 2026-12-05 | 首版：端到端录像链路、Camera2/CameraX 两条实现路径、编码/封装/音频/推流与故障定位 |
