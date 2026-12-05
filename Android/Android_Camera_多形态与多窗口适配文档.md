# Android Camera 多形态与多窗口适配文档（大屏 / 折叠屏 / 平板 / 自适应 / 方向 / 相机资源竞争）

> 本文面向相机 App 与相机系统开发，讲清三件事：**为什么**相机应用必须做自适应（Android 16/17 的行为变更把"锁方向/锁比例"的路堵死）、**怎么算**折叠屏与多窗口下的方向、**怎么抢/让**相机资源。
>
> 整理日期：2026-12-05。事实来源：Android 16/17 行为变更页（`developer.android.google.cn`）、AOSP `CameraCharacteristics`/`CameraManager`/`DeviceStateSensorOrientationMap` 源码、AndroidX 仓库 `window` / `camera-*` 的 API 签名（window 1.3.0-beta01、1.4.0-beta01、1.5.0-beta01；CameraX 1.7.0-rc01）。A 层为可逐条对应的官方内容，B 层为工程经验。

## 文档结构

| 章节 | 内容 |
|---|---|
| 第 1 章 为什么相机 App 必须重做自适应 | 设备形态与窗口模型、Android 16/17 强制变更、对相机 App 的具体影响 |
| 第 2 章 折叠屏的物理事实与 API | 内/外屏与铰链、`INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP`、Jetpack WindowManager 的 `FoldingFeature`、方向计算、半折叠（桌面）模式、**小折叠（翻盖式）与外屏（rear display，2.6）** |
| 第 3 章 多窗口、多实例与资源竞争 | 多窗口生命周期、多 resume、相机访问优先级、PiP、窗口尺寸类别、**平板（Pad）适配（3.5）** |
| 第 4 章 预览与取景器的自适应实现 | 取景比例策略、CameraX ViewPort/ScaleType/ImplementationMode、Compose 取景器、方向与坐标映射 |
| 第 5 章 拍照/录像/分析的方向与尺寸 | 旋转元数据、分辨率与窗口匹配、折叠态切换时的会话策略 |
| 第 6 章 适配检查清单与常见坑 | targetSdk 36/37 清单、折叠/多窗口测试矩阵、常见错误 |
| 第 7 章 速记 | 高频结论 |
| 附录 | 官方源索引、术语、修改记录 |

## 与其它文档的关系

- 显示链路底层（SurfaceView/TextureView/BufferQueue、首帧、黑块）→《Android_Camera_显示链路文档》第 4、5 章；
- Camera2 新 API（`SCALER_ROTATE_AND_CROP`、`INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP`）→《Android_Camera_接口文档》6.4.2/6.5；
- CameraX 的旋转/会话配置 →《Android_Camera_接口文档》2.8.2/2.8.6/2.8.8；
- 大屏相关的认证条款 →《Android_Camera_测试与认证体系文档》。

---

# 第 1 章 为什么相机 App 必须重做自适应

## 1.1 设备形态与窗口模型已经变了

A 层（Android 16 行为变更页的原话）：应用现在要运行在手机、平板、可折叠设备、桌面设备、汽车和电视上，并支持大屏上的分屏、桌面窗口化等模式；"限制屏幕方向和尺寸可调整性等范式过于严格"。

对相机 App 来说，这意味着取景器不再有"固定的竖屏 9:16 画布"：
- 窗口可能是**任意宽高比**（分屏、自由窗口、桌面模式）；
- 窗口可能**随时改变尺寸**（拖动分屏线、折叠/展开、旋转）；
- 用户可能**同时看到两个相机 App**（分屏、PiP），相机硬件只有一个。

## 1.2 Android 16/17 的强制变更（A 层）

> 来源：[以 Android 16 为目标平台的行为变更](https://developer.android.google.cn/about/versions/16/behavior-changes-16)、[以 Android 17 为目标平台的行为变更](https://developer.android.google.cn/about/versions/17/behavior-changes-17)

| 项 | Android 16（targetSdk 36） | Android 17（targetSdk 37） |
|---|---|---|
| 生效条件 | 最小宽度 **≥ 600dp** 的显示屏 | 同左 |
| 被忽略的限制 | 屏幕方向、尺寸调整、宽高比 | 同左 |
| 表现 | 应用填满整个显示窗口，无论宽高比或用户偏好的方向；**不使用邮筒模式** | 同左 |
| 停用（opt-out） | `android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY`（activity 或 application 级） | **不再可用** |
| 例外 | 游戏（`android:appCategory`）、用户在设备的宽高比设置中明确选择启用应用默认行为、屏幕 < sw600dp | 同左 |

被忽略的清单属性与运行时 API（A 层原文列举）：
- 清单：`screenOrientation`、`resizableActivity`、`minAspectRatio`、`maxAspectRatio`；
- 运行时：`setRequestedOrientation()`、`getRequestedOrientation()`；
- 方向取值一律忽略：`portrait`/`reversePortrait`/`sensorPortrait`/`userPortrait`、`landscape`/`reverseLandscape`/`sensorLandscape`/`userLandscape`；
- `android:resizeableActivity="false"`、`minAspectRatio`、`maxAspectRatio` 对尺寸可调整性不再有任何影响。

两个连带影响（A 层原文）：
1. 允许旋转会导致**更多 Activity 重建**，未妥善保存的状态会丢——相机 App 的"拍摄参数/预览状态"要放进 `ViewModel` 或 `onSaveInstanceState`；
2. 任何"宽高比/方向假设"都可能导致布局拉伸、动画或组件超出屏幕。

测试手段（A 层）：可用应用兼容性框架启用 `UNIVERSAL_RESIZABLE_BY_DEFAULT` 兼容性标志验证该行为。

## 1.3 对相机 App 的具体影响

| 影响面 | 旧假设 | 新要求（B 层归纳） |
|---|---|---|
| 预览布局 | 竖屏全屏、固定 9:16 | 按**窗口**比例布局；FIT（黑边）或 FILL（裁剪）二选一，且与拍照比例一致 |
| 方向 | 锁竖屏，方向固定 | 跟随窗口/设备方向动态计算；拍照/录像元数据必须正确 |
| 折叠 | 不考虑铰链 | 折叠态变化后重新计算传感器方向与取景区域；半折叠可做"桌面模式" |
| 布局 | 一套竖屏 UI | 按窗口尺寸类别切换（单栏/双栏/侧边控制） |
| 资源 | 独占相机 | 多窗口/PiP 下与其它应用竞争，响应 `onCameraAccessPrioritiesChanged` |
| 状态 | 旋转重建即重置 | 参数、模式、拍摄中状态要能跨重建恢复 |

---

# 第 2 章 折叠屏的物理事实与 API

## 2.1 折叠屏与相机的关系

折叠屏对相机的影响有三层（B 层）：

1. **形态**：内屏（展开）/外屏（折叠）、上下折/左右折，铰链位置与方向不同；
2. **传感器朝向**：同一颗后摄在"折叠/展开"两种状态下相对**当前显示面**的角度可能不同——`SENSOR_ORIENTATION` 这个静态值不再总是成立；
3. **取景区域**：半折叠时用户往往只用一半屏幕取景（桌面模式），预览布局与控制区要分区。

## 2.2 `INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP`（A 层）

> 来源：AOSP `CameraCharacteristics.INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP`、`params.DeviceStateSensorOrientationMap`（API 32）

- 作用：描述**设备折叠状态 → 逻辑相机传感器方向**的映射——"折叠屏上的逻辑相机可能支持不同朝向的传感器，朝向值需要随折叠状态变化"；
- 可选 Key：可能为 `null`；出现在至少 LIMITED 级别、且通常支持 `SCALER_ROTATE_AND_CROP` 的设备上；
- 取值：`DeviceStateSensorOrientationMap.NORMAL`（0，正常物理形态）与 `FOLDED`（`1 << 2`，折叠），源码注释说明"需与 HIDL/AIDL 的 DeviceState 保持同步"；
- 查询：`getSensorOrientation(long deviceState)` 返回该状态下有效的 `SENSOR_ORIENTATION`（0/90/180/270），非法状态抛 `IllegalArgumentException`；
- API 34 增加 `DeviceStateSensorOrientationMap.Builder`（`addOrientationForState(long, long)`/`build()`），主要供测试/构造使用。

一个必须说清的现实（A/B 层边界）：设备**当前**折叠状态由系统的 device-state 服务管理（`DeviceStateManager` 属系统 API，不在公开 SDK 数据中）。因此：
- **系统相机/厂商相机**可以直接读设备状态并查这张表；
- **普通应用**通常依赖框架层的自动处理（`SCALER_ROTATE_AND_CROP`、CameraX 的自动旋转），或用 Jetpack WindowManager 的 `FoldingFeature` 观察折叠/铰链状态，再按 `NORMAL`/`FOLDED` 语义选择对应方向（B 层做法）。

```java
// 读取折叠态方向映射（设备支持时）
DeviceStateSensorOrientationMap map =
        chars.get(CameraCharacteristics.INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP);
if (map != null) {
    int normalOrientation = map.getSensorOrientation(DeviceStateSensorOrientationMap.NORMAL);
    int foldedOrientation = map.getSensorOrientation(DeviceStateSensorOrientationMap.FOLDED);
    // 结合当前折叠状态选用；当前状态需由系统/WindowManager 侧提供
}
```

## 2.3 Jetpack WindowManager 的 `FoldingFeature`（A 层）

> 来源：AndroidX `window` 1.5.0-beta01 签名（`androidx.window.layout`），历史版本说明见 WindowManager 发布说明

| 类 / 成员 | 说明 |
|---|---|
| `WindowInfoTracker.getOrCreate(context)` | 取 tracker |
| `windowLayoutInfo(Activity): Flow<WindowLayoutInfo>` | 监听窗口布局信息（含显示特性）；1.5 起还提供 `getCurrentWindowLayoutInfo(context)`（需 window SDK 扩展） |
| `WindowLayoutInfo.getDisplayFeatures(): List<DisplayFeature>` | 当前窗口内的显示特性列表 |
| `FoldingFeature`（继承 `DisplayFeature`） | 折叠/铰链特性：`getBounds()`、`getState()`、`getOrientation()`、`isSeparating()`、`getOcclusionType()` |
| `FoldingFeature.State.FLAT` / `HALF_OPENED` | 完全展开（平整）/ 半折叠（有夹角） |
| `FoldingFeature.Orientation.HORIZONTAL` / `VERTICAL` | 铰链方向（水平铰链 = 上下分区；垂直铰链 = 左右分区） |
| `FoldingFeature.OcclusionType.NONE` / `FULL` | 铰链区域是否**遮挡**内容（FULL = 有物理遮挡，别把 UI 放上去） |

B 层用法：
- `isSeparating == true`：窗口被铰链真正分隔，取景/控制应分区；
- `State.HALF_OPENED + Orientation.HORIZONTAL`：典型"桌面模式"——上半屏放预览、下半屏放控制；
- `OcclusionType.FULL`：铰链是物理遮挡，布局要避开 `bounds`；
- 注意 WindowManager 历史变更：`DeviceState` 曾从公共 API 移除（改用 `FoldingFeature`）、`STATE_FLIPPED` 被移除、`occlusionMode` 改名 `occlusionType`——老代码升级时留意。

```kotlin
val tracker = WindowInfoTracker.getOrCreate(this)
lifecycleScope.launch {
    lifecycle.repeatOnLifecycle(Lifecycle.State.STARTED) {
        tracker.windowLayoutInfo(this@MainActivity).collect { info ->
            val folding = info.displayFeatures.filterIsInstance<FoldingFeature>().firstOrNull()
            val tabletop = folding?.state == FoldingFeature.State.HALF_OPENED &&
                    folding.orientation == FoldingFeature.Orientation.HORIZONTAL
            updateLayoutForFold(tabletop, folding)
        }
    }
}
```

## 2.4 方向的完整算法（B 层，含 A 层锚点）

预览/拍照的方向由三个量决定：

```
显示方向 = f(传感器方向, 显示旋转, 前/后摄镜像)
```

| 量 | 来源 | 说明 |
|---|---|---|
| 传感器方向 | `SENSOR_ORIENTATION`（A 层，0/90/180/270，顺时针） | 折叠设备上用 `INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP` 按折叠状态取值 |
| 显示旋转 | 当前窗口所在 display 的 rotation（`Display.getRotation()` / CameraX `setTargetRotation` 的取值） | 多窗口下是**窗口所在显示**的旋转，不是手机自然方向 |
| 镜像 | 前摄预览通常水平镜像 | 与拍照/录像的元数据区分开（预览镜像 ≠ 照片镜像） |

落地建议：
- **CameraX**：预览用 `PreviewView`（自动处理显示方向）+ `setTargetRotation`/1.7 的 `setAutoRotationEnabled(true)`；拍照/录像用各自的 `setTargetRotation`，CameraX 负责写元数据；
- **Camera2**：按官方示例用 `SENSOR_ORIENTATION` + 显示旋转计算 `JPEG_ORIENTATION`；折叠态变化时用 2.2 的表刷新"传感器方向"，再重算；
- **兜底**：`SCALER_ROTATE_AND_CROP`（API 31）可以让框架帮"不支持多窗口的旧应用"旋转裁剪输出（默认 `AUTO`）；应用自己做自适应后可显式设 `NONE` 关闭兜底（见接口文档 6.4.2）。

## 2.5 相机孔、刘海与安全区域

- 折叠屏/大屏可能有**挖孔/刘海**：用 `WindowInsets.displayCutout` 取安全区，把关键 UI（快门、参数）避开；
- 取景器可以铺满，但**人脸框/网格**等叠加层要在安全区内；
- 半折叠桌面模式：铰链区域用 `FoldingFeature.bounds` 避让，别把快门压在铰链上。

## 2.6 小折叠（翻盖式）与外屏（rear display）

> 来源（A 层）：AOSP `core/java/android/hardware/devicestate/DeviceState.java`（系统 API）中的折叠/外屏属性；`FoldingFeature`/`WindowSizeClass` 见 2.3/3.1

小折叠（clamshell / flip，上下折）与大折叠（book-style，左右折）的差别不在"能不能折"，而在**折叠后还剩什么**：

| 维度 | 大折叠（book-style） | 小折叠（clamshell） |
|---|---|---|
| 折叠轴 | 垂直（左右折）为主 | 水平（上下折） |
| 展开后 | 接近平板尺寸 | 接近普通直板手机 |
| 折叠后可用屏幕 | 通常整机不可用/仅外屏（视机型） | **外屏（cover display）**，尺寸很小 |
| 典型相机用法 | 半折叠桌面模式（上半取景/下半控制） | **外屏后摄自拍**、半折叠"握持式"拍摄 |

### 2.6.1 外屏与 rear display mode（A 层，系统 API）

AOSP 的 `DeviceState`（**系统 API**，普通应用不可直接读取/请求）定义了与外屏相关的状态属性：

| 属性 | 含义 |
|---|---|
| `PROPERTY_FOLDABLE_DISPLAY_CONFIGURATION_OUTER_PRIMARY`（11） | 折叠设备的**外屏**当前是主显示区域（注意：不一定是 `Display.DEFAULT_DISPLAY`） |
| `PROPERTY_FOLDABLE_DISPLAY_CONFIGURATION_INNER_PRIMARY`（12） | **内屏**当前是主显示区域 |
| `PROPERTY_FEATURE_REAR_DISPLAY`（16） | **rear display mode**：当前活动显示面**朝向后摄同方向**——也就是"用外屏/后屏做后摄取景"（外屏自拍、被摄者预览） |
| `PROPERTY_FEATURE_REAR_DISPLAY_OUTER_DEFAULT`（1001，`@hide`） | RDM v2 的形态：外屏为默认显示、内屏显示退出提示；官方注明"一般不要用，应依赖 `PROPERTY_FEATURE_REAR_DISPLAY`" |

对第三方相机应用的现实边界（A/B 层）：
- 进入/退出 rear display mode 由**系统设备状态服务**控制（`DeviceStateManager.requestState` 一类接口属系统 API、受权限保护），**普通应用不能自行把预览"投"到外屏**；
- 外屏自拍取景通常由**系统相机 / OEM 相机**完成；第三方应用能做的是：折叠后窗口变成"极窄 + 小尺寸"时 UI 仍可用、方向正确、不崩溃，必要时引导用户用系统相机；
- 不要把外屏当普通副屏用 `Presentation`/`ActivityOptions.setLaunchDisplayId` 去投屏——外屏是设备状态的一部分，不是面向普通应用的公共副显示。

### 2.6.2 小折叠的方向与布局

- **方向**：折叠态（`FOLDED`）下后摄相对外屏的角度通常与展开态不同 → 用 `INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP` 的 `FOLDED` 项刷新传感器方向（2.2），或交给 CameraX 自动旋转；
- **窗口**：折叠后外屏窗口通常落在 **compact 宽度**（< 600dp），甚至更窄：只保留快门、变焦、前后摄切换等核心控件，隐藏次级设置；
- **折叠/展开切换**：显示面切换可能导致 Activity 重建或移动到另一块显示——用 `ViewModel`/`SavedStateHandle` 保存拍摄参数，预览用快照占位避免黑块；
- **半折叠握持**：小折叠半折叠约 90° 时，铰链是**水平**的（`FoldingFeature.Orientation.HORIZONTAL`）→ 按"上/下"分区：上半屏取景、下半屏大按钮/参数（与大折叠"桌面模式"同构，但握持方向相反，注意别把 UI 倒置）。

### 2.6.3 小折叠适配清单

- [ ] 折叠后（外屏/极窄窗口）UI 不溢出、核心拍摄路径可用；
- [ ] 折叠/展开切换不导致相机被意外关闭或黑屏（按 lifecycle 而非 display id 管理相机）；
- [ ] `FOLDED` 态照片/视频方向正确（方向映射 + `setTargetRotation`）；
- [ ] 半折叠握持布局可用（上下分区、铰链避让）；
- [ ] 外屏场景有明确策略：拉起系统相机 / 提示用户 / 只保证不崩，不假设外屏分辨率与比例。

---

# 第 3 章 多窗口、多实例与资源竞争

## 3.1 多窗口模式与尺寸变化

| API / 回调 | 用途 |
|---|---|
| `Activity.isInMultiWindowMode()` | 当前是否处于多窗口（分屏/自由窗口） |
| `Activity.onMultiWindowModeChanged(boolean)` | 进入/退出多窗口 |
| `Activity.isInPictureInPictureMode()` / `onPictureInPictureModeChanged(boolean, Configuration)` | PiP 状态 |
| `Configuration.screenWidthDp/screenHeightDp/smallestScreenWidthDp` | 窗口尺寸（注意：多窗口下是**窗口**尺寸，不一定是屏幕尺寸） |

B 层要点：
- 尺寸变化会触发配置变更（默认重建 Activity）——相机 App 要保状态（`ViewModel`/`SavedStateHandle`），或声明 `configChanges` 自行处理（但要自己处理所有相关配置，风险高）；
- 用 **WindowMetrics**（`WindowMetricsCalculator.getOrCreate().computeCurrentWindowMetrics(activity)`，window 1.4 起公开）或 `WindowManager.currentWindowMetrics`（API 30）而不是 `Resources.displayMetrics` 来算布局——后者在多窗口/折叠屏上可能给的是**非当前窗口**的尺寸；
- 布局按**窗口尺寸类别**切换：`WindowSizeClass`（`androidx.window.core.layout`，window 1.4 稳定；1.5 增加 large/extra-large 断点）或 Material 3 的自适应脚手架。

## 3.2 多 resume 与相机资源

Android 10 起，多个处于可见状态的 Activity 可以同时处于 `RESUMED`（多 resume）。对相机意味着：**分屏里两个相机 App 可能都"在前台"，但相机硬件只有一个**。

A 层（`CameraManager.AvailabilityCallback.onCameraAccessPrioritiesChanged()`，API 29，javadoc 原意）：

- 相机访问优先级变化时回调；
- 之前因"更高优先级用户占用相机"被拒绝打开、或因更高优先级应用尝试打开而被断开的应用，应在此回调后**重试打开**；
- 多个应用可能同时收到该回调，实际只有一个能成功（取决于优先级与时机）；
- 典型场景：多个应用同时处于 resumed 状态、用户在它们之间切换焦点，或正在使用相机的应用在**全屏与 PiP 之间切换**。

配套错误与状态：
| 错误/状态 | 含义 |
|---|---|
| `CameraDevice.StateCallback.onDisconnected(camera)` | 相机被更高优先级客户端接管，必须关闭并等待重试 |
| `CameraDevice.StateCallback.onError(camera, ERROR_CAMERA_IN_USE)` | 相机已被占用 |
| `CameraDevice.StateCallback.onError(camera, ERROR_MAX_CAMERAS_IN_USE)` | 已达最大并发相机数 |
| `AvailabilityCallback.onCameraUnavailable(String)` / `onCameraAvailable(String)` | 相机可用性变化 |

B 层实践：
- **不要**在 `onPause` 就关闭、`onResume` 立刻重开（多窗口下会反复抢相机）——用可见性/优先级回调决定；
- PiP 中继续用相机时，注意 PiP 窗口很小：预览分辨率/分析分辨率要降级；
- 后台使用相机（如录像继续）需要 `foregroundServiceType="camera"` 的前台服务，并声明 `FOREGROUND_SERVICE_CAMERA`（API 34 起）。

## 3.3 PiP 与相机的组合

- 进入 PiP：Activity 不销毁但窗口变小，`onPictureInPictureModeChanged(true, config)`；此时相机访问优先级可能变化（A 层 javadoc 明确提到 PiP 场景）；
- PiP 里的预览：CameraX `PreviewView` 会自动适配小窗口，但建议限制分辨率、关闭高开销分析；
- PiP 录制：确保前台服务类型正确，避免被系统回收。

## 3.4 Activity Embedding（可选，A 层 API）

大屏应用可用 Activity Embedding 把两个 Activity 并排显示（如"相机 + 相册"）：

| API | 说明 |
|---|---|
| `SplitPairRule.Builder(filters)` | 定义哪两个 Activity 并排（`setDefaultSplitAttributes`、`setMinWidthDp`、`setMaxAspectRatioInLandscape` 等） |
| `SplitAttributes.Builder` | 分割比例（`SplitType`）、布局方向（`LayoutDirection.LEFT_TO_RIGHT` 等）、动画/分隔线 |
| `SplitController.getInstance(context)` | 查询/控制分屏状态（`splitInfoList`、`setSplitAttributesCalculator`） |

相机 App 用它的典型场景：大屏上"取景 + 参数面板/相册"分栏。注意相机预览在分栏里同样是"任意尺寸窗口"，第 4 章的取景策略仍然适用。

## 3.5 平板（Pad）适配

> 来源（A 层）：Android 16/17 大屏行为变更（见 1.2）、CDD 16 §7.11（MPC 仅定义给手持设备）、相机 HAL 测试页（外接相机要求）

### 3.5.1 平板是"大屏强制自适应"的典型设备

Android 16（targetSdk 36）起，sw ≥ 600dp 显示屏上方向/尺寸调整/宽高比限制被忽略、17（targetSdk 37）起不能停用——**平板（横竖屏、分屏、桌面窗口化）就是这条规则的主要目标**。平板的窗口宽度跨度很大：

| 场景 | 典型宽度 | Material 3 窗口尺寸类别（B 层口径） |
|---|---|---|
| 手机竖屏 | < 600dp | compact |
| 平板竖屏 / 分屏一半 | 600–839dp | medium |
| 平板竖屏（大）/ 横屏分屏 | 840–1199dp | expanded |
| 平板横屏 | 1200–1599dp | large（window 1.5 起有该断点） |
| 大平板横屏 / 桌面窗口化全屏 | ≥ 1600dp | extra-large |

做法：用 `WindowSizeClass`（`androidx.window.core.layout`，1.4 稳定；1.5 增加 large/extra-large 断点）在 **compact / medium / expanded** 之间切换布局，不要用"是否平板"的布尔判断。

### 3.5.2 平板不参与 MPC（A 层）

CDD 16 §7.11 明确：媒体性能等级（MPC）**只定义给手持设备**（`[C-1-2] 必须是手持设备实现`），且"仅为搭载版本 T、S 或 R 的手持设备所定义"。因此：

- **不要**用 `Build.MEDIA_PERFORMANCE_CLASS` 判断平板的相机能力（它通常返回 0）；
- 平板的相机/编码能力一律用 `CameraCharacteristics`/`CameraInfo` 逐项查询（分辨率、帧率、10-bit、HDR、扩展、并发）；
- 厂商若在平板上做了"类 MPC"的宣传，也只是产品口径，不是 CDD 要求。

### 3.5.3 相机 App 的平板布局

| 项 | 做法（B 层） |
|---|---|
| 两栏布局 | 取景 + 控制/相册/参数：`SlidingPaneLayout` 或 Activity Embedding（3.4 的 `SplitPairRule`） |
| 横竖屏 | 平板多为**横屏自然方向**：横屏两栏、竖屏单栏+底部控制；两套都要测 |
| 控件尺寸 | 大屏上不要等比放大手机 UI：快门/变焦条按窗口宽度分档，次级参数收进侧栏 |
| 输入方式 | 键鼠 hover/滚轮变焦、手写笔（压感/悬停）、外接键盘快捷键 |
| 视频会议为主 | 平板前摄常用于视频通话：预览取 16:9/16:10、人脸居中、低照度优先（低光增强 AE） |
| 桌面窗口化 | 窗口可自由缩放：取景器与布局随窗口连续变化（第 4 章），不要假设固定尺寸 |

### 3.5.4 外接相机（USB/UVC）

平板/桌面底座上常见外接相机，相关能力位（A 层）：

| API / 常量 | 说明 |
|---|---|
| `PackageManager.FEATURE_CAMERA_EXTERNAL` | 设备是否支持外接相机 |
| `CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL_EXTERNAL`（API 28） | 外接相机的硬件级别（能力通常弱于内置） |
| `CameraCharacteristics.LENS_FACING_EXTERNAL` | 镜头朝向为外接 |
| `StreamConfigurationMap` / `MandatoryStreamCombination` | 外接相机的格式/尺寸/组合都要单独查（不要套用内置相机的保证组合） |

注意：支持外接相机的设备，CTS 相关用例要求**插入外接相机**才能跑（见《测试与认证体系文档》3.2）；应用侧要处理"热插拔"（CameraX 用 `CameraPresenceListener`，见接口文档 2.8.6）。

### 3.5.5 平板检查清单

- [ ] 横屏/竖屏两套布局、两栏布局可用（不拉伸手机 UI）；
- [ ] 桌面窗口化/自由窗口下连续缩放不破版（WindowSizeClass 断点切换）；
- [ ] 键鼠/手写笔可用（滚轮变焦、hover、快捷键）；
- [ ] 前摄视频会议比例与低光表现（按产品定位）；
- [ ] 外接 USB 相机（若支持）走 `EXTERNAL` 能力查询与热插拔处理；
- [ ] 不用 MPC 判断平板能力。

---

# 第 4 章 预览与取景器的自适应实现

## 4.1 取景比例策略：FIT 还是 FILL

| 策略 | 表现 | 优点 | 缺点 |
|---|---|---|---|
| **FIT**（完整显示） | 保持传感器比例，窗口比例不匹配时加黑边 | 所见即所得、不裁掉画面 | 黑边占空间 |
| **FILL**（填满裁剪） | 放大到填满窗口，裁掉多余部分 | 视觉沉浸 | 取景范围 ≠ 成片范围，构图可能"拍多了/拍少了" |

B 层建议：
- 拍照为主的界面用 **FIT**，并让拍照输出的宽高比与取景框一致（或明确提示"取景框外仍会拍到"）；
- 录像/直播可用 **FILL**（成片就是屏幕比例），但要接受裁切；
- 无论哪种，**叠加层（人脸框、网格）必须用同一套坐标变换**（见 4.5）。

## 4.2 CameraX 方案（A 层 API）

| 能力 | API | 备注 |
|---|---|---|
| 取景缩放方式 | `PreviewView.setScaleType(...)`：`FILL_CENTER` / `FILL_START` / `FILL_END` / `FIT_CENTER` / `FIT_START` / `FIT_END` | View 侧直接控制 |
| 渲染实现 | `PreviewView.ImplementationMode.PERFORMANCE`（SurfaceView 直通）/ `COMPATIBLE`（TextureView，可参与 View 变换） | 多窗口频繁改尺寸/动画时优先 COMPATIBLE；性能敏感用 PERFORMANCE（→《显示链路文档》5.5） |
| 统一取景区域 | `ViewPort`（`ViewPort.Builder(aspectRatio, rotation).setScaleType(ViewPort.FILL_CENTER/FILL_START/FILL_END/FIT)`）；`UseCaseGroup.Builder.setViewPort(...)` 或 `SessionConfig.Builder.setViewPort(...)` | 让 Preview/ImageCapture/VideoCapture **共享同一裁剪视口**，保证"看到的就是拍到的" |
| 方向 | 各 UseCase `setTargetRotation(int)`；1.7 起 `SessionConfig.Builder`/`HighSpeedVideoSessionConfig.Builder`/`ExtensionSessionConfig.Builder`/`CameraController` 支持 `setAutoRotationEnabled(true)` | 自动旋转由 CameraX 监听设备旋转并设置 |
| 会话配置 | `CameraController.setSessionConfig(sessionConfig, cameraSelector)`（1.7） | `SessionConfig` 生效期间其它配置方法被停用 |
| 传感器方向 | `CameraInfo.getSensorRotationDegrees()` / `getSensorRotationDegrees(int rotation)` | 查询传感器相对显示方向的旋转角 |
| 坐标变换 | `PreviewView.getSensorToViewTransform()` | 传感器 → 视图坐标矩阵 |

```kotlin
// 让预览/拍照共享视口，并跟随窗口旋转（CameraX 1.7）
val viewPort = ViewPort.Builder(Rational(4, 3), previewView.display.rotation)
    .setScaleType(ViewPort.FIT)
    .build()
val group = UseCaseGroup.Builder()
    .addUseCase(preview)
    .addUseCase(imageCapture)
    .setViewPort(viewPort)
    .build()
cameraProvider.bindToLifecycle(lifecycleOwner, CameraSelector.DEFAULT_BACK_CAMERA, group)
```

## 4.3 Compose 方案：`CameraXViewfinder`

| 类 / 参数 | 说明 |
|---|---|
| `CameraXViewfinder(surfaceRequest, modifier, implementationMode, coordinateTransformer, alignment, contentScale, …)`（`camera-compose`，1.5；1.7 增手势参数） | 把 `Preview.setSurfaceProvider { request -> … }` 的 `SurfaceRequest` 交给 Compose 取景器 |
| `ImplementationMode.EXTERNAL` / `EMBEDDED`（`androidx.camera.viewfinder.core`，1.7 签名） | EXTERNAL = 独立 Surface（性能优先，View 级变换受限）；EMBEDDED = 嵌入合成（可参与变换/动画，开销更高）——对应 View 体系的 PERFORMANCE/COMPATIBLE |
| `MutableCoordinateTransformer`（`androidx.camera.viewfinder.compose`） | 把点按坐标映射到取景器；配合 `onTapToFocus` 等手势参数（1.7） |
| `onStreamStateChanged`、`isTapToFocusEnabled`、`isPinchToZoomEnabled`、`onZoomRatioChanged`（1.7） | 内置取景手势与流状态回调 |

B 层要点：Compose 里同样要按**窗口**尺寸决定 ContentScale（`ContentScale.Fit` vs `Crop`），并为折叠/分屏变化触发重组；取景器尺寸变化不会自动帮你保持拍照比例，`ViewPort` 仍要在 CameraX 侧配。

## 4.4 方向与自动旋转的落地

推荐顺序（B 层）：
1. 优先用 CameraX 的 `setAutoRotationEnabled(true)`（1.7+）或 `setTargetRotation`（自行监听显示旋转）；
2. 折叠态变化（`FoldingFeature` 回调）后：更新 `setTargetRotation` / 重新计算视口，必要时重建会话；
3. 自己处理了方向的应用，把 `SCALER_ROTATE_AND_CROP` 显式设为 `NONE`，避免框架再做一次"兜底旋转"导致双重旋转（A 层语义见接口文档 6.4.2）。

## 4.5 坐标映射（人脸框、点按对焦）

| 场景 | 方法 |
|---|---|
| View 体系（CameraX） | `PreviewView.getSensorToViewTransform()`（1.4+）把传感器坐标映射到 View 坐标；`PreviewView.getMeteringPointFactory()`/`DisplayOrientedMeteringPointFactory` 生成对焦点 |
| Compose | `MutableCoordinateTransformer`（`CameraXViewfinder` 参数） |
| 原始 Camera2 | `TransformationInfo.getSensorToBufferTransform()`、`ImageInfo.getSensorToBufferTransformMatrix()`（1.4+） |
| 折叠/旋转后 | 上述矩阵/变换都要**重新获取**（它们随显示旋转与裁剪变化） |

## 4.6 性能与黑块（与显示链路呼应）

- 窗口连续改尺寸（拖分屏线）时，SurfaceView 类的取景器可能出现短暂黑边/拉伸；TextureView/EMBEDDED 更平滑但多一跳 GPU；
- 折叠/展开会触发配置变更 + 会话重建：首帧回来前显示**上一帧快照或占位图**，避免黑块（→《显示链路文档》5.7/5.9）；
- 多窗口下不要用"全屏分辨率"做预览：按窗口尺寸选 `ResolutionSelector`，省带宽也省电。

---

# 第 5 章 拍照/录像/分析的方向与尺寸

## 5.1 旋转元数据

| 输出 | 载体 | 谁负责 |
|---|---|---|
| JPEG | Exif `Orientation` | CameraX 按 `setTargetRotation`/自动旋转写入；Camera2 用 `JPEG_ORIENTATION` |
| 视频 | 容器/轨道旋转元数据（录制时可选择写入元数据或直接旋转内容） | CameraX `VideoCapture` 处理；Camera2 需自行与编码器/封装器对齐 |
| 分析帧 | `ImageInfo.rotationDegrees` / `ImageProxy.getImageInfo()` | CameraX 设置；Camera2 需自行换算 |
| HEIC/Ultra HDR | 同 JPEG（Exif） | 同上 |

折叠屏坑：折叠态变化后如果没刷新"传感器方向"，照片会**差 90°/180°**——这是折叠设备上最常见的相机 bug 之一（B 层经验）。

## 5.2 分辨率与窗口尺寸匹配

- 用 `ResolutionSelector`（宽高比策略 + 分辨率策略）按**窗口比例**选流，而不是写死 4:3/16:9；
- 预览分辨率不必等于拍照分辨率：预览按窗口尺寸选（省带宽），拍照按输出需求选；
- 分析流默认 640×480，多窗口/PiP 下可再降，避免抢带宽影响预览帧率。

## 5.3 折叠态切换时的会话策略

| 策略 | 适用 | 代价 |
|---|---|---|
| 保持会话，仅更新 `setTargetRotation`/视口 | 折叠态变化不影响流配置（尺寸/比例不变） | 可能有短暂方向错误帧 |
| 重建会话 | 流配置需要变（分辨率/比例/物理相机切换） | 首帧延迟、黑块风险（用占位图遮罩） |

B 层建议：优先"保持会话 + 更新参数"；必须重建时，把重建放在折叠动画结束后（`FoldingFeature` 稳定态），避免动画期间反复重建。

## 5.4 多窗口下的生命周期

- `bindToLifecycle` 仍以 `LifecycleOwner` 为准：多窗口下 Activity 可能保持 RESUMED，但窗口失焦——相机是否继续出流要按产品需求决定（预览可以继续，分析/录像要按可见性降级）；
- 监听 `onCameraAccessPrioritiesChanged` 后重试打开；`onDisconnected` 后不要立刻重开，等回调（A 层语义见 3.2）。

---

# 第 6 章 适配检查清单与常见坑

## 6.1 targetSdk 36/37 检查清单

- [ ] Activity 不再依赖 `screenOrientation`/`setRequestedOrientation`（大屏上会被忽略）；
- [ ] 移除对 `resizeableActivity=false`、`minAspectRatio`/`maxAspectRatio` 的依赖；
- [ ] 布局按**窗口尺寸**（WindowMetrics/WindowSizeClass）而非屏幕尺寸；
- [ ] 旋转重建后状态可恢复（拍摄参数、模式、预览状态）；
- [ ] 取景器在任意宽高比下都不拉伸（FIT/FILL 明确选择）；
- [ ] 折叠态变化后方向/视口正确（用 `FoldingFeature` + 方向映射）；
- [ ] 半折叠桌面模式布局可用（预览/控制分区、避让铰链）；
- [ ] 小折叠：折叠后（外屏/极窄窗口）UI 不溢出、核心拍摄路径可用；
- [ ] 小折叠：半折叠握持布局与方向正确，外屏策略明确（2.6.3）；
- [ ] 平板：横竖屏两套布局、两栏与键鼠/手写笔可用（3.5.5）；
- [ ] 平板：外接相机与桌面窗口化按 3.5 校验；
- [ ] 多窗口/PiP 下相机资源竞争有重试逻辑（`onCameraAccessPrioritiesChanged`/`onDisconnected`）；
- [ ] 后台相机有 `FOREGROUND_SERVICE_CAMERA` 与正确的 FGS 类型；
- [ ] 折叠/分屏/旋转的组合测试都在测试矩阵里。

## 6.2 测试矩阵（B 层建议）

| 维度 | 取值 |
|---|---|
| 设备形态 | 直板、大折叠（内折/外折）、**小折叠（翻盖）**、**平板（横/竖）** |
| 折叠状态 | 展开、折叠（外屏）、半折叠（桌面/握持） |
| 窗口模式 | 全屏、分屏（上下/左右）、自由窗口、桌面窗口化、PiP |
| 方向 | 0°/90°/180°/270°，以及旋转过程中的中间态 |
| 相机 | 前摄/后摄、逻辑多摄变焦、外接 USB 相机 |
| 功能 | 预览、拍照、录像、分析、扩展（夜景）、闪光灯 |

## 6.3 常见坑

| 现象 | 根因 | 修复 |
|---|---|---|
| 折叠后照片方向错 90° | 仍用静态 `SENSOR_ORIENTATION` | 用 `INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP` 按折叠态取值，或交给 CameraX 自动旋转 |
| 大屏上锁屏方向失效 | targetSdk 36+ 行为变更 | 移除方向假设，做自适应布局 |
| 预览拉伸 | 用屏幕尺寸算布局/未设 ScaleType | 用窗口尺寸 + FIT/FILL + ViewPort |
| 分屏另一侧相机打不开 | 相机被占用且未重试 | 监听 `onCameraAccessPrioritiesChanged`/`onDisconnected` 后重试 |
| 折叠动画期间画面抖动/黑块 | 会话反复重建 | 等稳定态再重建；重建前保留快照占位 |
| 人脸框错位 | 折叠/旋转后没更新坐标变换 | 每次布局/方向变化后重新取 `getSensorToViewTransform()` |
| 取景范围 ≠ 成片 | FILL 裁切且未提示 | 改用 FIT + ViewPort 共享视口，或按成片比例设计 UI |

---

# 第 7 章 速记

- **Android 16（targetSdk 36）**：sw ≥ 600dp 的显示屏上忽略方向/尺寸调整/宽高比限制，可用 `PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY` 临时停用；**17（targetSdk 37）不能停用**；例外：游戏、用户显式选择、< sw600dp；
- **折叠屏方向**：`SENSOR_ORIENTATION` 不够用，`INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP`（API 32，`NORMAL`/`FOLDED`）给出每个折叠态的传感器方向；应用侧观察折叠态用 WindowManager 的 `FoldingFeature`（`State.FLAT/HALF_OPENED`、`Orientation`、`isSeparating`、`bounds`、`OcclusionType`）；
- **取景**：`ViewPort` 共享视口 + `PreviewView.ScaleType`（FIT/FILL）/Compose `ContentScale`；实现模式 PERFORMANCE/COMPATIBLE 与 EXTERNAL/EMBEDDED 是同一权衡（直通 vs 可变换）；
- **资源竞争**：`onCameraAccessPrioritiesChanged`（API 29）是"该重试打开相机"的信号；`onDisconnected`/`ERROR_CAMERA_IN_USE` 要等而不是抢；
- **小折叠（翻盖）**：折叠后是"外屏 + 极窄窗口"，布局走 compact；外屏自拍（rear display mode）由设备状态控制（`DeviceState.PROPERTY_FEATURE_REAR_DISPLAY`，系统 API），第三方应用不要试图控制外屏；
- **平板（Pad）**：sw≥600dp 强制自适应同样适用于平板；**平板不参与 MPC**（MPC 仅手持设备），相机/编码能力一律用 characteristics 查；两栏/横竖屏/键鼠/外接相机是平板特有项；
- **尺寸**：窗口尺寸用 WindowMetrics/WindowSizeClass，不要用 `displayMetrics`。

---

## 附录 A：官方源索引

| 主题 | 链接 |
|---|---|
| Android 16 行为变更（大屏） | https://developer.android.google.cn/about/versions/16/behavior-changes-16 |
| Android 17 行为变更（大屏停用项移除） | https://developer.android.google.cn/about/versions/17/behavior-changes-17 |
| Camera2 `INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP` | https://developer.android.google.cn/reference/android/hardware/camera2/CameraCharacteristics#INFO_DEVICE_STATE_SENSOR_ORIENTATION_MAP |
| `DeviceStateSensorOrientationMap` | https://developer.android.google.cn/reference/android/hardware/camera2/params/DeviceStateSensorOrientationMap |
| Jetpack WindowManager | https://developer.android.google.cn/jetpack/androidx/releases/window |
| CameraX PreviewView / 预览 | https://developer.android.google.cn/media/camera/camerax/preview |
| CameraX SessionConfig | https://developer.android.google.cn/reference/androidx/camera/core/SessionConfig |
| `DeviceState`（系统 API，外屏/rear display 属性） | https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/hardware/devicestate/DeviceState.java |

## 附录 B：术语对照

| 术语 | 含义 |
|---|---|
| sw600dp | 最小宽度 ≥ 600dp 的显示屏（Android 16 大屏变更的生效条件） |
| 小折叠 / clamshell | 上下折的翻盖式折叠屏，折叠后可用外屏 |
| 外屏 / cover display | 小折叠折叠状态下对外可见的小屏 |
| rear display mode | 活动显示面朝向后摄同方向的外屏取景模式（`PROPERTY_FEATURE_REAR_DISPLAY`） |
| FoldingFeature | WindowManager 描述的折叠/铰链显示特性 |
| HALF_OPENED | 半折叠状态（桌面/握持模式常用） |
| WindowSizeClass | 窗口尺寸类别（compact/medium/expanded，1.5 增加 large/extra-large 断点） |
| ViewPort | CameraX 的共享取景视口（裁剪 + 缩放方式） |
| 相机访问优先级 | 多实例/多窗口下决定谁能打开相机的系统策略（回调 `onCameraAccessPrioritiesChanged`） |

## 修改记录

| 日期 | 说明 |
|---|---|
| 2026-12-05 | 首版：Android 16/17 大屏行为变更 + Camera2 折叠态方向映射 + WindowManager/CameraX 自适应 API |
| 2026-12-05 | 补充小折叠（翻盖式/外屏/rear display mode）与平板（窗口尺寸类别、两栏布局、外接相机、平板不参与 MPC）两节，并同步检查清单/测试矩阵/速记 |
| 2026-12-05 | 文档更名为《多形态与多窗口适配文档》（原名《大屏折叠屏适配文档》），内容不变；同步 README、接口文档第 6 章简称映射与题集附录引用 |
