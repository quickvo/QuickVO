# RTC 美颜接入（1.8.19）

本版本把通话美颜从运行时符号查找，改成宿主一次安装、之后只改 QuickVO 开关。

正式版 **1.8.19** 与预发布 **1.8.19-5** 同内容。它基于 1.8.18，不包含白板画布改动，也不包含音频采集改动。上架请 exact 锁定 `1.8.19`。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", exact: "1.8.19")
```

## 1. 依赖

通话宿主同时依赖：

- QuickVO `1.8.19`
- `QuickVOBeauty`（QuickVO 美颜附属包）
- 美颜包中已去掉 QuickVO 挂钩的版本，需提供 `LiveFrameProcessor`

只做 RTC、不要美颜：只依赖 QuickVO。不要加 `QuickVOBeauty`。

只做独立美颜、不要通话：只依赖 `LanvizeBeautyKit`，继续调用 `LanvizeBeauty.bootstrap`。不要加 QuickVO，也不要加 `QuickVOBeauty`。

`LanvizeBeautyKit` 不再依赖 QuickVO。不要再链接 `LanvizeGLBeautyC`，也不要再调用 `QVBeauty.bindQuickVO()`。

## 2. 启动

在创建房间、打开相机之前调用一次：

```swift
import QuickVO
import QuickVOBeauty

let authorized = await QuickVOBeauty.install(
    licenseKey: licenseKey,
    appID: appID
)
```

`install` 内部会完成美颜鉴权，并向 QuickVO 安装采集插件。重复调用是安全的。

返回值是美颜鉴权结果。鉴权失败时插件仍会安装，但处理链路会把原帧交回，画面保持直通。

## 3. 开关

安装完成后，宿主只改现有开关：

```swift
RTCRoomConfig.config.video.filter = true
RTCRoomConfig.config.video.filter = false
```

`filter` 默认是 `true`。未调用 `install` 时，这个开关是空操作，采集帧原样送出。

美颜、贴纸、滤镜、虚拟背景的参数，继续走现有美颜面板或 `LanvizeBeautyHost`。这些调用不经过 QuickVO。

## 4. 宿主不再需要做的事

- 不要调用 `QVBeauty.bindQuickVO()`
- 不要依赖 `LanvizeGLBeautyC`
- 不要为美颜符号改 Strip Style、导出名单或链接参数
- 不要实现 `RoomVideoCaptureDelegate` 来接美颜
- 不要再根据 `RTCRoomBeauty.isPluginLinked` 判断 C 符号是否存在。如需判断，使用 `RTCCapturePlugin.isInstalled` 或 `QuickVOBeauty.isInstalled`

`RTCRoomBeauty.isPluginLinked` 仍保留，含义改为“采集插件已安装”。

## 5. 覆盖范围

安装完成后，下面这些路径都会走美颜：

- 进房后的发布画面
- `startPreview` 的会中预览
- `LocalPreviewView` 预览

屏幕共享不走美颜。

宿主如果把 `RoomVideoCaptureDelegate.processMode()` 设为 `readWrite`，QuickVO 会直接发布宿主交回的帧，不再进入采集插件。

## 6. 从旧版迁移

旧版通话宿主通常是：

```swift
await LanvizeBeauty.bootstrap(licenseKey: key, appID: appID)
RTCRoomConfig.config.video.filter = true
```

新版改为：

```swift
await QuickVOBeauty.install(licenseKey: key, appID: appID)
RTCRoomConfig.config.video.filter = true
```

面板和参数写入保持不变。

HiBro 若原来调用 `LanvizeBeautyHost.startCertificate`，改为 `QuickVOBeauty.install`。`startCertificate` 现在只做美颜鉴权，不再安装通话插件。已经锁定 `1.8.19-5` 的工程改到 `1.8.19`。

## 7. 验收

请用导出包验收，不要只看 Xcode 直接运行。

1. 只集成 QuickVO：能进房，画面直通
2. 调用 `QuickVOBeauty.install` 后打开 `video.filter`：预览和发布都有美颜
3. 关闭 `video.filter`：画面回到直通
4. 独立美颜 App 只集成 `LanvizeBeautyKit`：编辑器、相机、导出可用
5. 导出包主程序里没有 `qv_beauty_v1_process` 也可以
