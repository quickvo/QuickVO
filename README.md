<div align="center">

# QuickVO iOS SDK 接入文档

**面向 iOS 的实时音视频（RTC）SDK，基于 WebRTC 构建，支持 SFU / P2P 混合组网。**

[![Platform](https://img.shields.io/badge/platform-iOS%2015.0%2B-blue.svg)](https://developer.apple.com/ios/)
[![Swift](https://img.shields.io/badge/Swift-5.9%2B-orange.svg)](https://swift.org)
[![Device](https://img.shields.io/badge/device-arm64%20only-red.svg)](#环境要求)
[![WebRTC](https://img.shields.io/badge/WebRTC-137.0.1-green.svg)](https://webrtc.org)

</div>

---

## 目录

**接入准备**
[简介](#简介) · [环境要求](#环境要求) · [安装](#安装) · [工程配置](#工程配置) · [快速开始](#快速开始)

**核心 API**
[核心概念](#核心概念) · [引擎 RTCEngine](#引擎-rtcengine) · [房间 RTCRoom](#房间-rtcroom) · [房间委托](#房间委托-rtcroomdelegate) · [参与者与轨道](#参与者与轨道) · [视频渲染](#视频渲染) · [本地音视频控制](#本地音视频控制) · [音频通路](#音频通路) · [采集配置](#采集配置)

**业务模块**
[发布与订阅](#发布与订阅) · [Simulcast 大小流](#simulcast-大小流) · [屏幕共享](#屏幕共享) · [房间管控](#房间管控) · [语音识别与翻译](#语音识别与翻译) · [白板](#白板) · [直播 CDN](#直播-cdn) · [网络与质量监控](#网络与质量监控) · [P2P](#p2p) · [美颜与自定义视频处理](#美颜与自定义视频处理) · [断线重连](#断线重连)

**运维与排查**
[诊断与崩溃上报](#诊断与崩溃上报) · [崩溃符号化](#崩溃符号化) · [错误码](#错误码) · [已知限制](#已知限制) · [API 拼写说明](#api-拼写说明) · [版本与迁移](#版本与迁移)

---

## 简介

QuickVO 在 WebRTC 之上封装了一套房间（Room）模型：创建 `RTCRoom`、加入房间、实现委托回调，即可集成 1v1 通话、多人会议、直播连麦等场景，无需直接接触底层 WebRTC 与信令细节。

SDK 内部采用 **SFU（服务端转发）+ P2P（点对点）混合组网**，按网络与场景自动选择链路，并内置断线重连、屏幕共享、美颜、实时语音识别与翻译、诊断上报等能力。

| 能力 | 说明 |
| --- | --- |
| 音视频通话 | 音频 / 视频轨道独立发布与订阅，前后摄像头切换，音频路由切换 |
| SFU + P2P 混合组网 | 服务端按条件下发 P2P 指令，SDK 自动切换，失败回落 SFU |
| 多场景 | 通信（1v1）、会议、直播、会控 |
| 自动断线重连 | 统一重连状态机，策略可通过 `RTCReconnectPolicy` 调优 |
| 屏幕共享 | ReplayKit Broadcast Extension + App Group 共享内存 |
| 美颜滤镜 | 采集插件。启动时安装后，`video.filter` 才走美颜；也可接管为自定义处理 |
| 语音识别与翻译 | 服务端 STT 与多语言翻译，支持 20 种语言 |
| 直播 CDN | 直播场景下返回国内 / 海外 / 全球播放地址 |
| Simulcast | 发布侧三层编码，订阅侧可切层 |
| 房间管控 | 禁言 / 禁视频 / 禁屏幕共享、管理员、白板协同 |
| 诊断与崩溃上报 | 日志分段落盘、崩溃捕获、上报通道可自定义 |

---

## 环境要求

| 项目 | 要求 | 说明 |
| --- | --- | --- |
| iOS | **15.0+** | `Package.swift` 声明 `.iOS(.v15)`，低于此版本 SPM 无法解析 |
| Swift | 5.9+ | `swift-tools-version: 5.9` |
| Xcode | 15.4+ | 当前发布版本由 Xcode 27.0 / Swift 6.4 构建 |
| 架构 | **仅真机 arm64** | `QuickVO.xcframework` 只有 `ios-arm64` 一个切片 |

> **模拟器不可用。** xcframework 不包含 `ios-arm64-simulator` 切片，接入后只能在真机上编译运行与调试。这是发布产物的既定形态，不是配置问题。

**产物形态：** `QuickVO.xcframework` 是**静态库**（`MACH_O_TYPE: staticlib`），SDK 代码在链接期进入你的 App 二进制，不会以独立动态库形式出现在 `Frameworks/` 中。这一点会影响崩溃符号化，详见[崩溃符号化](#崩溃符号化)。

---

## 安装

### Swift Package Manager

在 Xcode 中 **File → Add Package Dependencies**，填入：

```
https://github.com/quickvo/QuickVO.git
```

或在自己的 `Package.swift` 中声明：

```swift
dependencies: [
    .package(url: "https://github.com/quickvo/QuickVO.git", from: "1.8.0")
],
targets: [
    .target(name: "YourApp", dependencies: [
        .product(name: "QuickVO", package: "QuickVO")
    ])
]
```

`QuickVO` 这个 product 包含两个 target：二进制 target `QuickVO`（即 xcframework），以及空壳 target `QuickVOKit`。后者存在的唯一原因是 SPM 的 `binaryTarget` 不能声明依赖 —— 所有第三方依赖挂在 `QuickVOKit` 上，由它连带引入。你只需要 `import QuickVO`。

### 传递依赖

添加 SDK 会自动解析下列依赖，无需手动添加：

| 依赖 | 版本约束 | 用途 |
| --- | --- | --- |
| [WebRTC-iOS](https://github.com/quickvo/WebRTC-iOS) | 0.0.1+ | WebRTC 核心（137.0.1） |
| [Starscream](https://github.com/daltoniam/Starscream) | 4.0.8+ | WebSocket 信令 |
| [swift-protobuf](https://github.com/apple/swift-protobuf) | 1.32.0+ | 信令 Protobuf 编解码 |
| [SwiftNATDetector](https://github.com/quickvo/SwiftNATDetector) | 0.0.1+ | NAT 类型探测 |
| [GzipSwift](https://github.com/1024jp/GzipSwift) | 6.0.0+ | 数据压缩 |
| [QuickVOBeauty](https://github.com/quickvo/QuickVOBeauty) | 可选 | 美颜插件。不在 QuickVO 的 `Package.swift` 里，要美颜时由宿主单独接入 |
| [KSCrash](https://github.com/kstenerud/KSCrash) | 2.6.0+ | 崩溃捕获（`Recording` + `Filters`） |

`QVReplayKitExt`（屏幕共享帧共享内存契约）已静态链接进 xcframework，主 App 无需声明；**但屏幕共享扩展需要单独添加**，见[屏幕共享](#屏幕共享)。

> 如果你的 App 已经集成了 KSCrash，两份 KSCrash 会在链接期产生符号冲突，或在运行期争抢同一套信号处理器。接入前请先阅读[诊断与崩溃上报](#诊断与崩溃上报)。

---

## 工程配置

### Info.plist 权限声明

| 键 | 是否必须 | 原因 |
| --- | --- | --- |
| `NSCameraUsageDescription` | 使用视频时**必须** | SDK 通过 `AVCaptureSession` 采集摄像头 |
| `NSMicrophoneUsageDescription` | 使用音频时**必须** | SDK 使用 `AVAudioSession` 的 `.playAndRecord` 分类 |
| `NSBluetoothAlwaysUsageDescription` | 建议 | 音频路由启用了 `.allowBluetoothHFP` / `.allowBluetoothA2DP` |
| `NSLocalNetworkUsageDescription` | 建议 | WebRTC 本地候选收集在部分网络环境下会触发本地网络询问 |

### 后台模式

在 **Signing & Capabilities → Background Modes** 勾选：

- **Audio, AirPlay, and Picture in Picture** —— 通话切到后台后继续收发音频所必需。
- **Voice over IP** —— 如果你用 CallKit 接管来电界面。

摄像头在后台被系统禁止采集，这是 iOS 的行为，SDK 会在回到前台时自动恢复采集。

### 权限申请时机

**SDK 不会替你申请权限。** 首次访问硬件时系统会自行弹窗（摄像头在 `startCamera` 时，麦克风在音频会话激活时），也就是说不做任何处理的话，权限弹窗会出现在 `join` 过程中，用户还没看到通话界面就被打断。

建议在进入通话页之前自行申请。SDK 提供了一个麦克风检查工具，但它是诊断用途（会做一次录放测试），不是通用的权限申请入口：

```swift
// 诊断用：检查麦克风权限并做一次录放测试，失败抛 AudioError.permissionDenied
try await RoomAuidioTool().checkMicrophonePermission()
try await RoomAuidioTool().checkRecordAndPlay()
```

常规做法仍然是自己调用 `AVCaptureDevice.requestAccess(for: .video)` 与 `AVAudioApplication.requestRecordPermission()`。

---

## 快速开始

一次最小可用的音视频通话，五步。

```swift
import QuickVO

final class CallViewController: UIViewController {

    private var room: RTCRoom!
    private let remoteView = RoomVideoView(frame: .zero)

    override func viewDidLoad() {
        super.viewDidLoad()
        view.addSubview(remoteView)

        // 1. 创建引擎。进程级，整个 App 只需一次，通常放在 AppDelegate。
        RTCEngine.create("your_app_id",
                         socketURL: URL(string: "wss://your-signal-server/websocket")!)

        // 2. 创建房间并设置委托。按通话新建，通话结束即释放。
        room = RTCRoom(delegat: self)

        Task {
            // 3. 加入房间
            let option = RoomLocalOption(
                userId: "user_123",
                defaultStartCamera: true,
                subscribeType: .auto,
                publishType: .auto,
                scence: .communication
            )
            do {
                try await room.join(token, "room_456", option)
            } catch {
                print("加入失败：\(error)")
            }
        }
    }
}

// 4. 房间委托：只有这三个方法没有默认实现，必须写
extension CallViewController: RTCRoomDelegate {
    func didJoin(_ room: RTCRoom, _ participant: RTCParticipant) {
        participant.delegate = self          // 关键：不设委托就收不到轨道
    }
    func didLeave(_ room: RTCRoom, _ participant: RTCParticipant) { }
    func didClose(_ room: RTCRoom, _ code: Int?, _ desc: String?) { }
}

// 5. 参与者委托：拿到远端轨道并渲染
extension CallViewController: RTCParticipantDelegate {
    func addVideoTrack(_ participant: RTCParticipant, _ track: RoomVideoTrack) {
        track.render = remoteView
    }
}
```

退出：

```swift
await room.quit()
```

---

## 核心概念

```
┌─────────────────────────────────────────────────────────────────┐
│  RTCEngine（进程级单例）                                          │
│  · appId、信令地址、ICE 配置、网络监测、共享媒体管线                  │
│  · create() 一次，destroy() 一次                                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │  join 时取一份地址快照，整场会话不变
              ┌─────────────┴─────────────┐
              ▼                           ▼
      ┌───────────────┐           ┌───────────────┐
      │   RTCRoom     │           │   RTCRoom     │   按通话新建
      │  （一通电话）   │           │  （下一通）    │
      └───────┬───────┘           └───────────────┘
              │
      ┌───────┴────────────────────────────┐
      ▼                                    ▼
┌──────────────────┐            ┌────────────────────────┐
│ localPartipant   │            │ partipant[userId]      │
│ LocalRTCParticipant           │ RTCParticipant（远端）   │
│ · 麦克风/摄像头    │            │ · videoTracks          │
│ · 音频路由        │            │ · audioTracks          │
│ · 本地预览        │            │ · delegate ← 必须设置   │
└──────────────────┘            └───────────┬────────────┘
                                            │ addVideoTrack
                                            ▼
                                 ┌────────────────────┐
                                 │   RoomVideoTrack   │
                                 │   .render = view   │
                                 └────────────────────┘
```

三条容易踩的规则：

1. **信令地址属于引擎，不属于房间。** 房间在 `join` 时取一份快照，整场会话不变。
2. **不给 `RTCParticipant` 设 `delegate` 就永远收不到轨道。** 远端轨道只从 `addVideoTrack` / `addAuidoTrack` 出来。
3. **`RTCRoom` 是短命对象**，一通电话一个；`RTCEngine` 是长命对象，一个进程一个。

---

## 引擎 RTCEngine

### 创建与销毁

```swift
public static func create(_ appId: String,
                          socketURL: URL? = nil,
                          iceURL: [String]? = nil,
                          whiteboardURL: URL? = nil,
                          whiteboardPageURL: URL? = nil)

public func configure(socketURL: URL? = nil,
                      iceURL: [String]? = nil,
                      whiteboardURL: URL? = nil,
                      whiteboardPageURL: URL? = nil)

public static func destroy()
```

信令地址**没有内置默认值**。未配置就 `join` 会抛 `ConnectError.endpointNotConfigured`。

```swift
// 地址启动时已知
RTCEngine.create("your_app_id", socketURL: URL(string: "wss://...")!)

// 地址要从自己的服务器取，就先创建、后补上；configure 对之后所有房间生效
RTCEngine.create("your_app_id")
RTCEngine.engine.configure(socketURL: url)
```

`iceURL` 传入时**整体替换**内置 STUN 列表，不是追加。内置列表可读：`RTCEngine.defaultIceURL`。

`destroy()` 清空 appId、地址、ICE 配置，重置 `RTCRoomConfig`，停止网络监测。**它不会自动退出仍在进行的房间** —— 先 `await room.quit()`，再 `destroy()`。

### 其他公开成员

```swift
public static let engine: RTCEngine
public var appId: String { get }
public private(set) var socketURL: URL?
public private(set) var iceURL: [String]
public static let defaultIceURL: [String]
public private(set) var whiteboardURL: URL?
public private(set) var whiteboardPageURL: URL?
public private(set) var logEnvironment: RTCLogEnvironment   // .development | .production
public var uploadLog: Bool                                  // 默认 true，见「诊断与崩溃上报」
public var onLog: ((RTCLogEntry) -> Void)?                  // SDK 日志回调
public var netStatus: ((NetworkMotorStatus) -> Void)?
public var netType: ((NetworkMotorType) -> Void)?
public func setNoiseSuppression(_ enabled: Bool)
public static func setNoiseSuppression(_ enabled: Bool)
```

`onLog` 在一条专用串行队列上异步回调，不在写日志的线程上，可以安全地在回调里做重活。

```swift
RTCEngine.engine.onLog = { entry in
    MyLogger.log(level: entry.level, message: entry.message)
}
```

`RTCLogLevel`：`.verbose` `.debug` `.info` `.critical` `.warning` `.error` `.fault`。

> `logEnvironment: .development` 会把 **SDK 自身**的诊断日志发到开发环境的接收端，仅用于 beta 包。它和 `onLog` 无关，也不改变你 App 的日志行为。

---

## 房间 RTCRoom

```swift
public init(delegat: RTCRoomDelegate? = nil)      // 参数名是 delegat，无 e

public weak var delegate: RTCRoomDelegate?
public var roomId: String { get }
public var partipant: [String: RTCParticipant] { get }        // userId → 参与者
public var localPartipant: LocalRTCParticipant { get }
public var total: Int { get }
public var whiteboardId: String { get }
public var whiteboardURL: String { get }
public var whiteboardPageURL: String { get }
```

### 加入与退出

```swift
func join(_ token: String? = nil, _ roomId: String, _ option: RoomLocalOption) async throws
func join(_ roomId: String, _ option: RoomLocalOption) async throws
func quit(intent: QuitIntent = .terminal) async
func updateToken(_ roomId: String, _ token: String) async throws
```

`QuitIntent` 决定退出时是否释放系统媒体资源：

| 值 | 含义 | 用在哪 |
| --- | --- | --- |
| `.terminal` | 最后一个房间结束时释放摄像头与音频会话（默认） | 正常挂断 |
| `.handoff` | 保持采集管线热着 | 一通电话直接切到下一通，避免摄像头黑一下 |

### RoomLocalOption

加入房间的参数集合。注意初始化器的标签 **`scence`**（对应属性名是 `scene`）。

```swift
public init(
    userId: String,                                   // 必填，为空抛 ConnectError.noAuth
    userFontCamera: Bool = true,                      // 默认使用前置摄像头
    defaultStartCamera: Bool = true,                  // 加入即开启摄像头
    defaultAuioSpeakerOn: Bool = false,               // 加入即走扬声器
    subscribeType: StreamType = .auto,                // .auto | .manual
    publishType: StreamType = .auto,                  // .auto | .manual
    scence: RoomScene = .communication,               // 场景
    enalbleSimulcast: Bool = false,                   // 发布侧开启大小流
    serverSpeech: RoomSpeechOption = RoomSpeechOption(),
    prePublishAuthToken: String? = nil,               // 与下一项配对使用
    prePublishBaseURL: URL? = nil                     // 走 HTTP 预发布，加快首帧
)
```

`RoomScene`：`.communication`（1v1 通信）、`.meeting`（会议）、`.live`（直播）、`.conference`（会控）。

> `.live` 场景下，加入时的参与者列表会被过滤为仅发布者。

---

## 房间委托 RTCRoomDelegate

只有三个方法**没有**默认实现，必须实现；其余都在 `public extension` 里给了空实现，按需覆盖。

### 必须实现

```swift
func didJoin(_ room: RTCRoom, _ participant: RTCParticipant)
func didLeave(_ room: RTCRoom, _ participant: RTCParticipant)
func didClose(_ room: RTCRoom, _ code: Int?, _ desc: String?)
```

### 可选实现

| 回调 | 触发时机 |
| --- | --- |
| `roomError(_ error: Error)` | 非致命错误统一出口，如订阅失败、发布失败 |
| `tokenExpired()` / `tokenWillExpired()` | Token 过期 / 即将过期，后者应触发 `updateToken` |
| `roomStatus(_ status: RTCRoomConnect)` | 合并后的连接状态 |
| `roomDetailStatus(_ room:_ status:)` | 信令与媒体两路的分别状态 |
| `disConnectWithoutRoom(_ room: RTCRoom)` | 尚未入房就断开 |
| `didPublished(_ room:_ track:)` | 本地发布成功 |
| `receivePublished(_ room:_ sub:)` | 远端有新流可订阅（仅 `.manual` 订阅模式） |
| `didSubscribed(_ room:_ sub:)` | 订阅成功 |
| `audioSessionRouteChange(_ room:_ route:)` | 音频路由变化（插拔耳机、连蓝牙） |
| `audioPathDidChange(_ room:_ state:)` | 采集通路状态变化。开麦 UI 以 `phase == .capturing` 为准，见[音频通路](#音频通路) |
| `audioSessionInterrupt(_ room:_ type:)` | 音频被打断（来电等）。回调里不要关麦、改路由或 `setActive` |
| `updateAudioLevel(_ room:_ participant:)` | 房间级音量刷新，需先配置采样间隔 |
| `liveDidSetPlaybackUrls(_ room:_ urls:)` | 直播 CDN 地址下发 |
| `roomForbidSetDidChange(_ room:_ current:_ latestActions:)` | 房间级禁用集合变化 |
| `roomAdminDidChange(_ room:_ admin:)` | 管理员列表变化 |
| `whiteboardStateChanged(_ room:_ whiteboardId:)` | 白板状态变化 |
| `didJoinBootTime(_:)` / `didQuitBootTime(_:)` | 入房 / 退房耗时埋点 |

### 连接状态

```swift
public enum RTCRoomConnect: Equatable {
    case none, disConnect, connecting, connected
}
```

`roomStatus` 是信令与媒体两路状态的合并结果：两路都 `.connected` 才报 `.connected`，两路都断才报 `.disConnect`，其余一律 `.connecting`。要看清楚是哪一路出问题，用 `roomDetailStatus`。

---

## 参与者与轨道

### RTCParticipant

```swift
public weak var delegate: RTCParticipantDelegate?         // 不设就收不到轨道
public weak var debugDelegate: RTCParticipantDebugDelegate?
public var id: String
public var audioTracks: [RoomAudioTrack]
public var videoTracks: [RoomVideoTrack]
public internal(set) var audiollevel: Float               // 0...1
public var isSpeaking: Bool                               // audiollevel > 0.02
public var audioEnable / videoEnable / screenEnable: Bool
public var netMonitor: NetMonitorValue
public var volume: Double?                                // 远端播放音量 0...10，默认 5
public var joinTime: Int64
public var publishAuth / subscribeAuth: Bool
public var audioForbid / videoForbid / screenForbid: Bool // 设置即下发服务端指令
public func getTrack(type: RoomTrackType) -> RoomTrack?
public func getTrackType() -> [RoomTrackType]
```

遍历房间成员用 `room.partipant`（字典，key 是 userId，本端也在其中）。

### RTCParticipantDelegate

只有 `addVideoTrack` 必须实现。

```swift
func addVideoTrack(_ participant: RTCParticipant, _ track: RoomVideoTrack)     // 必须
func addAuidoTrack(_ participant: RTCParticipant, _ track: RoomAudioTrack)     // 可选
func action(_ participant: RTCParticipant, _ action: RTCParticipantAtion)
func speaking(_ participant: RTCParticipant, _ speaking: Bool)
func silence(_ participant: RTCParticipant)                                 // 可选，连续没声音
func network(_ participant: RTCParticipant, _ net: NetMonitorValue)
func forbid(_ participant: RTCParticipant, _ action: PaticipantForbidAction)
func speechString(_ participant: RTCParticipant, _ string: RoomSpeechData)
func permissionsChanged(_ participant: RTCParticipant)
```

远端音频由 SDK 内部播放，**不需要**你处理 `addAuidoTrack` 才能听到声音。这个回调用于拿到轨道句柄做音量控制或 PCM 取样。

`action` 回调携带对方开关麦克风、摄像头、屏幕共享的状态变化：

```swift
public enum RTCParticipantAtion {
    case audioEnable(Bool)
    case videoEnable(Bool)
    case screenShare(Bool)
}
```

### 轨道类型

```swift
public enum RoomTrackType: CaseIterable, Hashable, Sendable {
    case audio, camera, screen, sysAudio
}

public class RoomVideoTrack: RoomTrack {
    public var trackId: String
    public var isEnabled: Bool
    public var render: RoomVideoView?                     // 赋值即挂载
    public static func applyRenders(_ bindings: [(track: RoomVideoTrack?, view: RoomVideoView?)])
}

public class RoomAudioTrack: RoomTrack {
    public var trackId: String
    public var isEnabled: Bool
    public var volume: Double                             // 0...10，默认 5
    public var renderBuffer: ((AVAudioPCMBuffer) -> Void)?  // 取 PCM 做波形可视化
}
```

本端音频轨的 `renderBuffer` 拿到的是发送前的数据：已经过系统语音处理（回声消除 / 降噪），并混入了 SDK 的背景音播放。闭麦时没有回调——"没有回调"不等于"采集静音"。

---

## 视频渲染

SDK 只提供 UIKit / AppKit 视图，**不含 SwiftUI 封装**，在 SwiftUI 中使用需要自行套一层 `UIViewRepresentable`。

### 挂载与切换

```swift
// 单个挂载
track.render = roomVideoView

// 多个视图原子交换（画中画、大小窗互换）
RoomVideoTrack.applyRenders([
    (track: bigTrack,   view: bigView),
    (track: smallTrack, view: smallView)
])
```

重复给 `render` 赋同一个值是安全的，不会产生 remove + add 抖动 —— SwiftUI 的 body 反复重算场景下这一点很重要。挂载与摘除都在 `RoomVideoTrack` 内部的一条串行队列上完成，账本按「视图 + 底层轨 + 持有者」三元组记，陈旧的包装对象析构时不会误摘别人刚挂上的视图。

### RoomVideoView

```swift
open class RoomVideoView: RTCView {
    public enum VideoRenderMode { case MTL, sampleBuffer }
    public weak var delegate: RoomVideoDelegate?
    public var onFrameResumed: (() -> Void)?
    public var mirror: RTCVideoMirror              // .none | .mirror | .auto
    public var videoContentMode: UIView.ContentMode
    public var renderMode: VideoRenderMode
    public func rearmFirstFrame()
    public func render(_ frame: RTCVideoFrame)
}

public protocol RoomVideoDelegate: AnyObject {
    func videoView(didChangeVideoSize: RoomVideoView, size: CGSize)   // 分辨率变化，用于调整布局
    func renderFisrtFrame(view: RoomVideoView)                        // 首帧到达
}
```

### 本地预览

入房前后都可以：

```swift
await room.localPartipant.startPreview(roomVideoView)
```

如果需要在进入房间之前就做独立预览（比如「美颜调试页」），用 `LocalPreviewView`，它自带采集，不依赖房间：

```swift
public final class LocalPreviewView: UIView {
    public weak var delegate: LocalPreviewViewDelegate?
    func start()
    func stop()
    func switchCamera()
}
```

---

## 本地音视频控制

统一通过 `room.localPartipant`。

### 麦克风与摄像头

```swift
room.localPartipant.enableMicrophone(true)
room.localPartipant.microphoneIsEnable()            // -> Bool

room.localPartipant.enableCamera(true)
room.localPartipant.cameraIsEnable()                // -> Bool
room.localPartipant.switchCamera()                  // 不传参即前后互换
room.localPartipant.switchCamera(.back)             // RTCCameraPosion: .font | .back
room.localPartipant.camerPosion()                   // -> RTCCameraPosion
```

### 音频路由

音频路由相关 API 全部是 `async`。

```swift
// 简化用法
await room.localPartipant.enableSpeaker(true)       // 扬声器 / 听筒
await room.localPartipant.switchSpeaker()
await room.localPartipant.speakerIsEnable()         // -> Bool

// 完整用法：枚举可用输出并显式选择
let routes = await room.localPartipant.availableAudioRoutes    // [RTCAudioOutput]
let result = await room.localPartipant.setAudioRoute(.speaker) // Result<RTCAudioOutput, RTCAudioRouteError>
let current = await room.localPartipant.currentAudioRoute
```

```swift
public enum RTCAudioRoute: Sendable, Hashable {
    case speaker, receiver, bluetooth, headphones, carAudio, usb, airPlay
}

public enum RTCAudioRouteError {
    case routeUnavailable(RTCAudioRoute)
    case sessionFailed(Error)
    case settledElsewhere(RTCAudioOutput)      // 期间系统或用户切到了别处
}
```

路由的实际变化通过 `RTCRoomDelegate.audioSessionRouteChange` 通知 —— 用户插拔耳机、连断蓝牙都会走这里，不要只依赖自己调用 `setAudioRoute` 的返回值来维护 UI 状态。

需要知道"是谁切的"时，实现 `audioSessionRouteDidChange(_:_:)`（与 `audioSessionRouteChange` 二选一）。`RTCAudioRouteChange` 带 `output`（音频实际从哪出）、`source`、`desired`（投递时的 `desiredAudioRoute`）：

| `source` | 何时出现 |
| --- | --- |
| `.sdk` | SDK 自己的写入：`setAudioRoute` / `enableSpeaker`、入会路由、补设与重放。落在 SDK 刚写入的端口上（2 秒内）的系统通知也归为 `.sdk` |
| `.device` | 外设连上或断开。live 这一对已经能采集时，落地后 `desired` 跟随该 live 输出。`output` 仍是音频实际所在 |
| `.systemCallUI` | 仅 `.systemCallUI` 策略：CallKit 界面上的扬声器按钮。`desired` 已跟随更新 |
| `.system` | 其他：别的音频客户端、无法归因的 override（`.standard` 下系统把扬声器拉回蓝牙就是这一类） |

注意：写入过程中如果被系统拉回，`.system` 通知可能早于 `setAudioRoute` 返回。判断"没保住"请用 `source == .system` 且 `output` 是外设，而不是 `output != desired`。

**路由切换方式（`RoomAudioCaptureConfig.routeSwitching`，1.8.11-2 起）**

| 取值 | 行为 |
| --- | --- |
| `.seamless`（默认） | `.standard` 下整通通话会话固定为 `playAndRecord` / `voiceChat` / `.allowBluetoothHFP`，切换路由只移动端口（`setPreferredInput` / `overrideOutputAudioPort`），不 `setCategory`、不重启引擎、不重建音频图（除非硬件格式本身变了），切换无断音。`.systemCallUI` 下只有 CallKit 处于 `videoChat` 时写听筒才重启引擎 |
| `.legacy` | 1.8.11-1 行为：会话 mode 随路由切换（扬声器 `videoChat`、听筒 `voiceChat`），写内置端口后重启引擎。保留一个版本用于回退 |

在第一次 `join` 之前设置；通话中改动下一通生效。

**扬声器被拉回蓝牙时的补设（仅 `.standard`）**：SDK 把输出写到扬声器后 5 秒内（从写入落地算起），如果系统以 override / routeConfigurationChange 把输出拉回同一个已连接的蓝牙外设、且外设清单没变，SDK 会自动补设一次扬声器。只补一次；再次被拉回会如实上报 `.system`，不会循环抢路由。接入方不需要也不应该自己再做"5 秒内重试"。

**通话期间不要自己写 `AVAudioSession`**（`setCategory`、`setMode`、`overrideOutputAudioPort`、`setPreferredInput`、`setActive`），路由一律通过 SDK 的接口写。自写会让会话重新配置，正是断音和被拉回蓝牙的来源。

**采集通路（1.8.24 起，当前包 1.8.30）**：开麦是否真正在送活采集，看 `audioPathDidChange` 的 `phase`，不要只看 `microphone=on`。当前麦采不到时 SDK 自己回本机麦；本机麦也不可用时进入 `failed`。宿主不要再实现 `audioRouteUnusable`，也不要在回调里自行 `setAudioRoute`。**1.8.24 开麦后会崩。1.8.25 进房后对端可能无声。1.8.26 在路由选择器选已连接的蓝牙设备后，可能把路由写回扬声器。请升到 1.8.30。** 音频通路与 **1.8.27** 相同。完整接法见[音频通路](#音频通路)和 [docs/audio-path.md](docs/audio-path.md)。

### 回铃

主叫等待对方接听时，把铃声交给 SDK 播。铃声和远端语音走同一台通话引擎、同一个 `AVAudioSession`。进房不会把铃声停掉，所以不用自己再暂停。

自己用 `AVAudioPlayer` 播，进房会切到 `.playAndRecord` 并启动通话引擎，系统会打断这个播放器。进房成功后再暂停，对端人声还没到，中间就是静音。

```swift
await room.localPartipant.prepareAudioGraph(for: option)
try await room.localPartipant.startRingtone(ringtoneURL)          // 默认循环
try await room.join(token, roomId, option)                        // 铃声继续
// 信令确认对方接听，不要绑在 join 返回上
await room.localPartipant.stopRingtone()
```

`ringtoneURL` 是 `AVAudioFile` 能打开的本地文件（`wav`、`caf`、`m4a`、`mp3`）。打不开抛 `RingtoneError.unreadable`。

| 方法 | 作用 |
| --- | --- |
| `startRingtone(_:loop:)` | 本机播放。`loop` 默认 `true`。第二次调用替换上一次 |
| `setRingtoneVolume(_:)` | 只改铃声，`0...1`。不影响 `setRoomAudioVolume`，也不影响麦克风 |
| `stopRingtone()` | 停止。没有在播时直接返回 |

铃声只从扬声器/听筒出来，**不会混进上行**，对方听不见。这和 `playAudio` 不是一条路：`playAudio` 把文件混进麦克风，是给房间里的人听的伴奏。

CallKit（`.systemCallUI`）在 `didActivate` 之前引擎不会启动，铃声先记下，激活后才出声。系统来电铃仍由 CallKit 播。这条接口是会话交给 SDK 之后、对端人声还没到的等待音。

```swift
await room.localPartipant.setAudioSessionPolicy(.systemCallUI)
await room.localPartipant.prepareAudioGraph(for: option)
try await room.localPartipant.startRingtone(ringtoneURL)
// CXProviderDelegate.provider(_:didActivate:)
await room.localPartipant.audioSessionDidActivate(true)
try await room.join(token, roomId, option)
```

`quit` 会停掉铃声。最后一通 `.terminal` 在等服务器应答前就会停。handoff 留着通话引擎，但上一通的铃声不会带进下一通。取消呼叫时如果还没 `quit`，调用 `stopRingtone()`。

音频图重建、路由重启、中断恢复之后，SDK 从文件开头再排一次。这次空隙和通话引擎的重启是同一次，中间不要再插一个自己的播放器。

不要在「第一帧远端音频」上停。轨道一接上就会拉数据，里面经常是舒适噪声，时间点接近进房，不是接听。

验收：`prepareAudioGraph` 之后有 `[av] ring_start`，出声时有 `[av] ring_restore`。进房复用预热图时没有为铃声停掉引擎。`stopRingtone` 或 `quit` 打出 `[av] ring_stop`。对方听不见这段铃声。

### 多任务摄像头（iOS 16+ 分屏 / 台前调度）

```swift
room.localPartipant.isMultitaskingCameraAccessSupported   // -> Bool
room.localPartipant.isMultitaskingCameraAccessEnabled = true
```

---

## 音频通路

从 **1.8.24** 起，开麦是否真正在送活采集，看 `RTCRoomDelegate.audioPathDidChange` 的 `AudioPathState`，不要只看 `microphone=on`。当前包是 **1.8.30**。停在 1.8.24 的工程开麦后会崩。停在 1.8.25 的工程，进房后对端可能无声。停在 1.8.26 的工程，路由选择器选已连接的蓝牙设备后，可能被写回扬声器。音频通路与 **1.8.27** 相同。

```swift
func audioPathDidChange(_ room: RTCRoom, _ state: AudioPathState) {
    micButtonOn = state.micIntent
    micLive = state.phase == .capturing
    routeLabel = state.liveRoute
    captureMicLabel = state.captureMicName
    if state.phase == .failed {
        showMicFailed(state.reason)
    }
}
```

| phase | 含义 |
| --- | --- |
| `idle` | 不在通话 |
| `listening` | 在会里，输入关，播放可继续 |
| `capturing` | 当前麦租约有效，本端正在送活采集 |
| `recovering` | 在等格式、重建或换麦 |
| `interrupted` | 系统占着音频 |
| `failed` | 没权限、CallKit 不能改口、或本机麦不可用 |

宿主必须改：

1. 实现 `audioPathDidChange`，同时展示 `liveRoute` 和 `captureMicName`。
2. 删除 `audioRouteUnusable` 以及回调里的自救 `setAudioRoute`。
3. CallKit 继续转发 `audioSessionDidActivate`。
4. 中断回调里不关麦、不改路由、不 `setActive`。
5. 用户手选继续走 `setAudioRoute` / `enableSpeaker`。
6. `failed` 时改掉开麦成功 UI。
7. 通话中不要调用 `RoomAuidioTool.checkRecordAndPlay`。

`setAudioRoute`、`enableSpeaker`、`availableAudioRoutes`、`currentAudioRoute`、`desiredAudioRoute`、`enableMicrophone` 仍可用。完整接法见 [docs/audio-path.md](docs/audio-path.md)。

---

## 采集配置

全局单例 `RTCRoomConfig.config`，`RTCEngine.destroy()` 时重置为默认值。

```swift
public final class RTCRoomConfig {
    public static let config: RTCRoomConfig
    public var video: RoomVideoCaptureConfig
    public var audio: RoomAudioCaptureConfig
    public var reconnectPolicy: RTCReconnectPolicy
    public var rtcStatsDataChannelPreferenceSeconds: TimeInterval    // 默认 1.0
    public var audioJitterBufferMaxPackets: Int                      // 默认 -1，见下文
}
```

### 视频采集

| 字段 | 类型 | 默认值 | 通话中可改 |
| --- | --- | --- | --- |
| `width` / `height` | `Int` | 1280 / 720 | 可以，会重启摄像头 |
| `fps` | `Int` | 30 | 可以，会重启摄像头 |
| `mirror` | `Bool` | `false` | 可以 |
| `degradation` | `RoomVideodegradation` | `.framerate` | 可以 |
| `filter` | `Bool` | `true` | 可以，见[美颜](#美颜与自定义视频处理) |
| `crop` | `RoomVideoCropping` | 居中不裁剪 | 可以 |

```swift
public enum RoomVideodegradation: Int, CaseIterable {
    case disabled       // 不降级
    case framerate      // 优先降帧率（默认）
    case resolution     // 优先降分辨率
    case balanced       // 两者平衡
}

public struct RoomVideoCropping {
    public var aspectRatio: Float?      // nil = 不裁剪
    public var cropXRatio: Float        // 0...1，默认 0.5（居中）
    public var cropYRatio: Float        // 0...1，默认 0.5
}
```

修改分辨率或帧率会**重启摄像头**，这是预期行为，画面会短暂中断。

### 音频采集

| 字段 | 默认值 |
| --- | --- |
| `echoCancellation` | `true` |
| `noiseSuppression` | `true` |
| `autoGainControl` | `false` |
| `audioLevelMonitor` | `nil`（不启用房间级音量回调） |
| `silenceDuration` | `3`（连续没声音这么多秒后回调一次 `silence`；`nil` 关闭） |
| `routeSwitching` | `.seamless`（见[音频路由](#音频路由)） |

**降噪（`noiseSuppression`）可在通话中切换**：赋值会按当前 Bool 重建共享采集 source，并用同一个 `trackId` 换到已有 sender 上（不 `addTransceiver`、不重新协商）。对端可能先短暂听不到再恢复。也可调用 `RTCEngine.setNoiseSuppression(_:)`，与写这个 Bool 等价。只影响本端上行（别人听你），并且不关闭系统 Voice Processing——关掉也不是原声麦。未建轨时只记配置，下次建轨生效。

`echoCancellation` 与 `autoGainControl` 仍在音频轨创建时绑定，通话中改动要等下次建轨（例如下次入会）才生效。要生效就在第一次 `join` 之前设置。

### 音频抖动缓冲

`audioJitterBufferMaxPackets` 是收下来的音频在 NetEq 里最多能攒多少包。数值越大，抗抖动越强，延迟也更有机会抬高；数值越小，延迟更低，弱网时更容易卡。这是缓冲上限，不是固定延迟。

| 取值 | 行为 |
| --- | --- |
| `-1`（默认） | 写入 `200`，即当前 WebRTC 库自己的初始容量 |
| `20...1000` | 原样写入。弱网可以先试 `500` |
| 小于 `20` 且不是 `-1` | 按 `20` 写入 |
| 大于 `1000` | 按 `1000` 写入 |

在进房前设置。同一 `RTCEngine` 里，之后每次新建的连接都用这个值，直到再改，或调用 `RTCEngine.destroy()`。离会、未入会时关掉预览，都不会把它清回 `-1`。`destroy()` 会写回 `-1`。

```swift
RTCRoomConfig.config.audioJitterBufferMaxPackets = 500
```

只在新建 PeerConnection 时生效：进房、进房重试、SFU 全量重建、新建 P2P。已经连上的那条连接做 ICE 重启时，仍用它创建时的值，不会因为中途改了这个属性而失败。确认是否写上，看日志 `[webrtc] audio_jitter_buffer_max_packets=`。默认路径应看到 `200`。

从 **1.8.18-13** 起提供，稳定版 **1.8.18** 包含这一接口。见[版本与迁移](#版本与迁移)。

**1.8.18-13** 到 **1.8.22**，默认 `-1` 会被写进连接，WebRTC 137 再把它夹成 `20` 包，弱网时更容易卡顿、电音。从 **1.8.23** 起，`-1` 实际写入 `200`。不要再依赖把 `-1` 原样写进 `RTCConfiguration`。

### 房间级音量回调

`updateAudioLevel` 默认不触发，需要先设置采样间隔：

```swift
RTCRoomConfig.config.audio.audioLevelMonitor = 2    // 每 2 个统计周期回调一次
```

底层统计周期是 500 ms，所以设为 `N` 时大致每 `N × 500 ms` 回调一次，且只包含正在说话的参与者。

---

## 发布与订阅

`subscribeType` 与 `publishType` 在 `RoomLocalOption` 里各自独立，都是 `.auto` 或 `.manual`。

### 自动模式（默认）

```
join ──▶ SDK 自动发布本地音视频 ──▶ didPublished
     └─▶ SDK 自动订阅房间内已有流 ──▶ didSubscribed ──▶ addVideoTrack
```

远端后续发布新流时也会自动订阅，`receivePublished` **不会**触发。

### 手动模式

```
join ──▶（不自动发布）
     │     你调用 publishStream() ──▶ didPublished
     │
     └─▶ 远端发布 ──▶ receivePublished(sub) ──▶ 你调用 subscribe(sub)
                                              ──▶ didSubscribed ──▶ addVideoTrack
```

```swift
public func publishStream() async throws
public func subscribe(_ userData: [RoomUserSubData]) async throws
public func unSubscribe(_ userData: [RoomUserSubData]) async throws
```

```swift
public struct RoomUserSubData {
    public var id: String
    public var track: [RoomTrackType]
    public var simucast: SimulcastType?       // 拼写是 simucast
    public init(id: String = "", track: [RoomTrackType] = [], simucast: SimulcastType? = nil)
}
```

典型手动订阅：

```swift
func receivePublished(_ room: RTCRoom, _ sub: [RoomUserSubData]) {
    Task {
        // 只订阅音频，省流量
        let audioOnly = sub.map { RoomUserSubData(id: $0.id, track: [.audio]) }
        try? await room.subscribe(audioOnly)
    }
}
```

> 手动模式下有一个例外：如果 SDK 已经记录了对某用户某轨道的订阅意图（比如你之前订阅过、对方重新发布），它会直接续订而不再走 `receivePublished`。

订阅失败不会让 `subscribe` 抛错，而是通过 `roomError` 送出 `ConnectError.subscribeStreamFailure` 或 `trackNotPublished`。

---

## Simulcast 大小流

### 发布侧

```swift
RoomLocalOption(userId: "...", enalbleSimulcast: true)
```

开启后摄像头轨道以三层编码发布，缩放系数 4 / 2 / 1。**屏幕共享轨道不参与 Simulcast。**

### 订阅侧切层

```swift
public enum SimulcastType: Sendable { case high, medium, low }

// 初次订阅就指定层
try await room.subscribe([RoomUserSubData(id: "user_a", track: [.camera], simucast: .low)])

// 已订阅后切层，不重新协商
try await room.simulcast([RoomUserSubData(id: "user_a", track: [.camera], simucast: .high)])

// 排查用：打印当前 mid 与层信息
let info = room.simulcastDiag([RoomUserSubData(id: "user_a", track: [.camera])])
```

不指定时默认取 `.high`。

`simulcast(_:)` 要求轨道**已经订阅成功**（内部需要 mid）。在 1v1 P2P 会话中或订阅尚未落地时调用会抛 `ConnectError.simulcastNoSFUTrack`。

---

## 屏幕共享

屏幕共享走系统的 ReplayKit Broadcast Upload Extension，帧通过 App Group 共享内存传给主 App。接入涉及**两个 target 的改动**。

```
┌────────────────────┐   Darwin 通知 reply.start/stop/end/receive  ┌──────────────────────┐
│  主 App            │◀───────────────────────────────────────────▶│ Broadcast Extension  │
│  QuickVO SDK       │                                             │  QVReplayKit         │
│                    │   共享内存环 qv_screen_frame_ring.v1.bin      │  SampleHandler       │
│  轮询帧 → 发布      │◀────────────────────────────────────────────│  写帧                 │
└────────────────────┘         App Group 容器                       └──────────────────────┘
```

### 第一步：配置 App Group

在**主 App** 和**扩展**两个 target 的 Signing & Capabilities 里都添加 **App Groups**，使用**同一个**标识符，例如 `group.com.your.app`。

主 App 侧配错会在调用时立刻抛 `ConnectError.screenShareGroupUnavailable`。扩展侧配错则不会有任何报错 —— Darwin 通知不依赖 App Group 照常握手成功，但帧传不过来，表现为**对端一直黑屏**。这是最常见的接入故障。

### 第二步：创建扩展 target

**File → New → Target → Broadcast Upload Extension**。扩展的 Bundle ID 必须以主 App 的 Bundle ID 为前缀。

给扩展 target 单独添加依赖（**扩展不能链接 `QuickVO`**，WebRTC 的体积会超出扩展内存与体积限制）：

```
https://github.com/quickvo/QVReplayKitExt.git
```

选择 product **`QVReplayKit`**。

### 第三步：实现 SampleHandler

```swift
import ReplayKit
import QVReplayKit

class SampleHandler: RPBroadcastSampleHandler, ReplaykitExtDelegate {

    override func broadcastStarted(withSetupInfo setupInfo: [String: NSObject]?) {
        ReplaykitExt.instance.setup("group.com.your.app", self)
    }

    override func processSampleBuffer(_ sampleBuffer: CMSampleBuffer,
                                      with sampleBufferType: RPSampleBufferType) {
        ReplaykitExt.instance.processSampleBuffer(sampleBuffer, with: sampleBufferType)
    }

    override func broadcastFinished() {
        ReplaykitExt.instance.broadcastFinished()
    }

    // 主 App 要求结束时回调到这里
    func broadcastEnd(_ error: Error) {
        finishBroadcastWithError(error)
    }
}
```

### 第四步：主 App 发起

```swift
try await room.startScreenShare("group.com.your.app")
```

这一步只做准备工作：校验 App Group 可达、注册 Darwin 观察者、建立帧接收管线。**它不会拉起系统录屏。** 还需要你自己弹出系统选择器：

```swift
let picker = RPSystemBroadcastPickerView(frame: .init(x: 0, y: 0, width: 60, height: 60))
picker.preferredExtension = "com.your.app.broadcast"   // 扩展的 Bundle ID
picker.showsMicrophoneButton = false
view.addSubview(picker)
```

### 停止

**没有公开的 `stopScreenShare`。** 停止由以下任一途径发生：

- 用户在系统 UI 里停止录屏（扩展发出 `reply.stop`）
- `await room.quit()`
- 服务端下发禁止屏幕共享

### 错误

| 错误 | 原因 |
| --- | --- |
| `startScreenShareWithoutGroupId` | 传了空字符串 |
| `screenShareGroupUnavailable(String)` | App Group 容器不可达，主 App 侧未正确配置 |
| `screenForbid` | 服务端禁止了屏幕共享 |
| `noAuth` | 尚未入房 |

重复调用 `startScreenShare` 不会抛错，直接静默返回。

### 扩展内的日志（可选）

扩展进程崩溃或异常时默认只有控制台日志，不进诊断报告。要把扩展日志纳入主 App 的诊断报告，需要把 SDK 的诊断源码编进扩展 target，并在 `broadcastStarted` 里调用：

```swift
QVExtensionLogging.start(appGroup: "group.com.your.app")
```

扩展侧的日志段容量是 256 KB、最多保留 3 段，主 App 在录屏结束时把封存的段搬回自己的容器。**扩展内不安装崩溃捕获** —— 那会变成两个处理器争抢同一个 App Group 容器。

这一步是可选的，跳过不影响屏幕共享功能本身。具体要编入哪些源文件请向 SDK 团队索取清单。

---

## 房间管控

### 房间级禁用

```swift
public enum PaticipantForbidAction {
    case audioForbid(Bool)
    case videoForbid(Bool)
    case screenForbid(Bool)
}

try await room.forbidWith([.audioForbid(true), .screenForbid(true)])
```

> `forbidWith` 把同一组动作**下发给房间内所有参与者**，不是只对某一个人。

### 单人禁用

对某个参与者操作，直接设置属性。这些 setter 是**服务端指令**，不是本地静音：

```swift
participant.audioForbid = true
participant.videoForbid = true
participant.screenForbid = true
```

服务端确认后通过 `RTCParticipantDelegate.forbid(_:_:)` 回来。被禁的如果是本端，SDK 会自动停止对应的本地采集。

### 状态回调

```swift
func roomForbidSetDidChange(_ room: RTCRoom,
                            _ current: Set<RoomForbid>,           // .audio | .video | .screen
                            _ latestActions: [RoomForbidLatestAction])
func roomAdminDidChange(_ room: RTCRoom, _ admin: [String])       // 管理员 userId 列表
```

```swift
public struct RoomForbidLatestAction: Sendable {
    public let action: RoomForbid
    public let forbid: Bool
}
```

房间级禁用生效时，**不在管理员列表里的用户**会被 SDK 自动停止对应的本地采集。

**管理员的增删没有客户端 API**，列表完全由服务端下发。

---

## 语音识别与翻译

识别开关和语言设置是**两个独立的 API**。

```swift
// 开 / 关本端语音识别
try await room.setLocalSpeechRecognition(true)

// 设置语言与翻译目标
try await room.updateSpeech(RoomSpeechOption(
    lang: RoomSpeechLanguage.zh.rawValue,
    targetLang: RoomSpeechLanguage.en.rawValue,
    translate: true
))
```

> `RoomSpeechOption.open` 已废弃且**被忽略**。它保留只是为了让旧代码继续编译。识别开关只能通过 `setLocalSpeechRecognition(_:)` 改 —— 因为很多调用方习惯用硬编码的 `open: true` 构造这个结构体，如果转发这个字段，一次单纯的语言切换就会顺带把识别打开。

### 支持的语言

`RoomSpeechLanguage`（20 种，`rawValue` 即语言代码）：

`zh` 中文 · `en` 英语 · `yue` 粤语 · `ja` 日语 · `ko` 韩语 · `fr` 法语 · `de` 德语 · `es` 西班牙语 · `it` 意大利语 · `ru` 俄语 · `pt` 葡萄牙语 · `hi` 印地语 · `ar` 阿拉伯语 · `th` 泰语 · `vi` 越南语 · `nl` 荷兰语 · `sv` 瑞典语 · `fi` 芬兰语 · `pl` 波兰语 · `tr` 土耳其语

`RoomSpeechLanguage.displayName` 给出本地化名称，`RoomSpeechLanguages.all` 给出完整列表，可直接用于语言选择 UI。

### 接收结果

```swift
func speechString(_ participant: RTCParticipant, _ string: RoomSpeechData)

public struct RoomSpeechData {
    public var string: String       // 识别原文
    public var time: Int64
    public var translate: String?   // 译文，未开启翻译时为 nil
}
```

---

## 白板

一场会议只有一块白板。房间属性记录这块板在不在，`RTCWhiteboardView` 是画布。工具按钮由接入方自己做，调用视图上的方法；手指仍画在这个视图上。完整说明见 [白板接入](docs/whiteboard.md)。

协作地址和画布页都和信令地址一样，在 `join` 之前交给引擎。SDK 不从信令 host 推导，也不内置页面域名。

```swift
RTCEngine.create(appId, socketURL: signaling, whiteboardURL: collaboration, whiteboardPageURL: page)
// 或 RTCEngine.engine.configure(whiteboardURL: collaboration, whiteboardPageURL: page)

// 业务创建或加入成功后，等到 room.whiteboardId 非空再 attach
guard !room.whiteboardId.isEmpty else { return }

let board = RTCWhiteboardView()
board.delegate = self
try await board.attach(to: room, nickname: name, sdkToken: token, canWrite: true, role: .writer)
try await board.setTool(.pen)
try await board.setPen(color: "#1677ff", width: 4)
```

| 方法 / 属性 | 行为 |
| --- | --- |
| `room.whiteboardId` | 当前板 id。只跟 `join`、`syncRoomInfo` 和 `onWhiteboardStateChange`。没有板时为空 |
| `room.whiteboardURL` | 进房时抄下的协作地址。未配置、未入房或会话结束时为空 |
| `room.whiteboardPageURL` | 进房时抄下的画布页。未配置时 `attach` 失败 |
| `room.whiteboardOwner` | 房间层创建者。没有板时为空。旧服务端不带该字段时也可能为空，表示未知 |

`whiteboardURL` 传会议信令地址，例如 `wss://host/websocket`。画布只取协议和主机，自己连接 `wss://{host}/websocket/whiteboard`。编辑权限用 `setWriteEnabled`，`true` 可写，`false` 只看。`setRole` 仍可用，内部转到写权限。就绪以 `whiteboardDidBecomeReady` 为准。画布就绪后默认白底并打开点状网格；宿主仍可再改背景或关掉网格。`attach` 在房间 owner 是本机时，会带上 `creatorUserId`。完整说明见 [docs/whiteboard.md](docs/whiteboard.md) 和 [docs/whiteboard-1.8.30.md](docs/whiteboard-1.8.30.md)。

`whiteboardStateChanged` 只在板号变化时回调，可能不在主线程。空字符串表示板没了。一个房间只放一个 `RTCWhiteboardView`，全屏时挪走这一个视图。`whiteboardDidBecomeReady` 之后才能 `setTool`。直线的颜色用 `setDrawOptions(for: .line, fields:)` 的 `stroke` / `strokeWidth`，不要用 `setPen`。`insertImage(_:)` 会压成 JPEG，长边 1600、超过 1.5MB 会拒绝。要保留 PNG、SVG 或已编码内容，用 `insertImage(dataURL:)`。服务端关闭协作连接（4101–4105）不会自动重连。token 过期（4104 / 4105）先 `updateToken`，再 `reconnect()`。

---

## 直播 CDN

`scence: .live` 的房间，服务端会下发 CDN 播放地址：

```swift
func liveDidSetPlaybackUrls(_ room: RTCRoom, _ urls: RoomLivePlaybackUrls)

public struct RoomLivePlaybackUrls: Sendable {
    public var urls: [RoomLiveUrlData]

    public struct RoomLiveUrlData: Sendable { /* location / billing / urls */ }

    public enum RoomLiveLocation: Int, CaseIterable, Sendable {
        case chinaMainland, global, overseas
    }
    public enum RoomLiveBilling: Int, CaseIterable, Sendable {
        case flow, time
    }
}
```

地址集合按区域（国内 / 全球 / 海外）与计费方式（流量 / 时长）分组，每组内含 flv、m3u8、rtmp、rtmps 等多种协议地址。

> **当前限制：这个功能目前对接入方不可用。** `RoomLiveUrlData` 的三个字段（`location`、`billing`、`urls`）都没有标记 `public`，在发布出去的 `.swiftinterface` 里它是一个**空结构体**：
>
> ```swift
> public struct RoomLiveUrlData : Swift.Sendable {
> }
> ```
>
> 也就是说 `liveDidSetPlaybackUrls` 会正常回调，你也能拿到数组和它的长度，但数组里每一项都读不出任何内容。需要直播播放地址的话请联系 SDK 团队，此项待修复。

---

## 网络与质量监控

### 参与者维度

```swift
func network(_ participant: RTCParticipant, _ net: NetMonitorValue)
```

`up`、`donw`、延迟或 RTT 发生变化时触发。也可以随时读 `participant.netMonitor`。

```swift
public struct NetMonitorValue {
    public var up: RTCStatisLevel          // 上行质量
    public var donw: RTCStatisLevel        // 下行质量（拼写为 donw）
    public var netUp: Float?               // 上行码率
    public var netDown: Float?
    public var lost: Double                // 上行丢包率
    public var downlost: Double            // 下行丢包率
    public var RoundTripTime: Float?
    public var uplinkDelayMs: Float?
    public var downlinkDelayMs: Float?
    public var frameHeight: Int?
    public var frameWith: Int?             // 拼写为 frameWith
    public var fps: Int?
    public var bitrate: Double?
    public var codecA: String?             // 音频编码
    public var codecV: String?             // 视频编码
    public var mid: String?
}

public enum RTCStatisLevel: Int {
    case none, veryBad, bad, generally, good, veryGood
}
```

底层统计周期 500 ms。

### 说话状态与音量

```swift
participant.audiollevel      // Float，0...1
participant.isSpeaking       // audiollevel > 0.02
participant.volume           // 远端播放音量 0...10，默认 5，可写
```

`speaking(_:_:)` 在说话状态翻转时回调。`silence(_:)` 用来发现声音异常：麦开着且允许发布时，电平连续低于说话阈值达到 `silenceDuration`（默认 3 秒）回调一次。闭麦、禁麦或没有发布权限不是测量值，进行中的计时会被清掉，不会回调。再次检测到说话后，下一轮才重新计时。设成 `nil` 关闭。通信场景没有 publish 标志也允许发布，麦开着仍会监听。P2P 不上报本端这条静音。房间级的 `updateAudioLevel` 需要先设置 `RTCRoomConfig.config.audio.audioLevelMonitor`，见[采集配置](#采集配置)。

### 设备网络

```swift
RTCEngine.engine.netStatus = { status in }   // .reachable | .unReachable
RTCEngine.engine.netType   = { type in }     // .wifi | .cellular | .other
```

也提供 Combine 形式的 `statusSubject` / `typeSubject`。

---

## P2P

P2P 由**服务端下发指令驱动**，客户端不主动发起。服务端判定两端适合直连时下发 `P2PAvailablePeer`，SDK 建立直连并把该路流从 SFU 切走；连接失败或服务端下发断开时自动回落 SFU。

服务端可以设置「仅 WiFi 使用 P2P」，此时切到蜂窝网络会关闭所有 P2P 连接。

### 强制回落 SFU

```swift
try await room.unsubscribeP2P("user_a")
```

断开与该用户的 P2P 摄像头连接，改从 SFU 拉流。

### 统计与调试

```swift
participant.p2pConnectType     // PeerConnectionType: .none | .p2p_ing | .p2p
participant.cameraP2P          // 摄像头是否走 P2P
participant.sceenP2P           // 屏幕共享是否走 P2P（拼写为 sceen）
participant.getP2PRStatis()    // [NetMonitorValue] 接收侧
participant.getP2PSStatis()    // [NetMonitorValue] 发送侧
participant.dcRemoteStats      // [String: DCRemoteStats] 对端上报的质量分
participant.candidateProtocol  // 本地 ICE 候选协议
```

```swift
public protocol RTCParticipantDebugDelegate: AnyObject {
    func p2pChange(_ participant: RTCParticipant)   // P2P 连接状态变化
    func debugInfo(_ participant: RTCParticipant)   // 统计刷新，约每 500 ms
}
```

`debugInfo` 只在设置了 `debugDelegate` 时才计算并回调。它频率高、开销不小，**只在调试面板打开时设置，用完置 nil**。

---

## 美颜与自定义视频处理

三种模式，按需选一种。

### 一、安装美颜插件

`RTCRoomConfig.config.video.filter` 默认为 `true`。QuickVO 自己不链美颜引擎。没装插件时，这个开关是直通。

启动时安装一次。美颜包这样接：

```swift
await QuickVOBeauty.install(licenseKey: licenseKey, appID: appID)
```

它内部调用 `RTCCapturePlugin.install`。自己实现 `RTCCaptureFramePlugin` 的宿主也可以直接安装。后一次 `install` 替换上一次，传 `nil` 卸掉。`RTCRoomBeauty.isPluginLinked` 表示当前有没有插件。

App Store 导出会剥掉主二进制的导出表，所以从 **1.8.21-2** 起不再用 `dlsym` 找美颜入口。

### 二、完全关闭

```swift
RTCRoomConfig.config.video.filter = false
```

采集帧直通，不经 GL 处理，功耗最低。

### 三、接管处理

实现 `RoomVideoCaptureDelegate` 并挂到本地参与者上：

```swift
room.localPartipant.videoCaptureDelegate = self

public protocol RoomVideoCaptureDelegate: AnyObject {
    func processMode() -> RoomVideoRrocessMode
    func getCaputureBuffer(buffer: CVPixelBuffer, rotation: RoomVideoRotation)
    func setCaputureBuffer() -> (buffer: CVPixelBuffer, rotation: RoomVideoRotation)?
}

public enum RoomVideoRrocessMode {
    case readOnly     // 只观察，SDK 仍然执行内置处理
    case readWrite    // 你返回处理后的帧，SDK 跳过内置处理
}
```

`.readOnly` 下 SDK 调 `getCaputureBuffer` 把原始帧给你看一眼，然后照常走内置管线。`.readWrite` 下 SDK 调 `setCaputureBuffer` 取你的帧，返回非 `nil` 就完全跳过内置处理。

入房前的独立预览用 `LocalPreviewViewDelegate.getCaputureBuffer(buffer:rotation:)`，那是另一条通路。

---

## 断线重连

SDK 内置统一重连状态机，**重连期间不需要你做任何事** —— 不需要重新订阅，不需要重新挂载渲染视图。重建连接后 SDK 会自行重新发布、重新订阅，并在 P2P 轨道重新附着时再次回调 `addVideoTrack`。

重连过程通过状态回调体现：

```
媒体断开 ──▶ roomDetailStatus(server: .connected, rtc: .disConnect)
         ──▶ roomStatus(.connecting)
     恢复 ──▶ roomStatus(.connected)
   彻底失败 ──▶ didClose(...)
```

### 调优

`RTCReconnectPolicy` 在 `join` 时被快照，**必须在 `join` 之前设置**，通话中改动不生效。

```swift
RTCRoomConfig.config.reconnectPolicy.gracePeriodSeconds = 5
```

| 参数 | 默认 | 单位 | 含义 |
| --- | --- | --- | --- |
| `gracePeriodSeconds` | 3.0 | 秒 | 断开后先静默等待，避免抖动误判 |
| `quickRecoverTimeoutSeconds` | 5.0 | 秒 | 快速恢复尝试的超时 |
| `rebuildTimeoutSeconds` | 5.0 | 秒 | 单次重建的超时 |
| `relayTimeoutSeconds` | 40.0 | 秒 | 中继链路超时 |
| `maxRebuildAttempts` | 1 | 次 | 重建次数上限 |
| `rebuildDeadlineSeconds` | 40.0 | 秒 | 重建总期限 |
| `socketReadyTimeoutSeconds` | 5.0 | 秒 | 信令就绪超时 |
| `socketConnectTimeoutSeconds` | 10.0 | 秒 | 信令连接超时 |
| `socketPongTimeoutMisses` | 3 | 次 | 心跳连续丢失多少次判定断开（约 30 秒） |
| `socketReconnectBackoffSeconds` | `[0, 1, 2, 4, 8]` | 秒 | 信令重连退避序列 |
| `socketReconnectTimeoutSeconds` | 41.0 | 秒 | 信令重连总超时 |
| `subscribeRetryMaxAttempts` | 3 | 次 | 订阅重试次数 |
| `subscribeRetryBackoffSeconds` | `[1, 2, 4]` | 秒 | 订阅重试退避 |
| `episodeMaxSeconds` | 40.0 | 秒 | 单次重连事件总时长上限 |
| `relayFirstOnNetworkChange` | `false` | — | 网络切换时是否优先直接走中继 |

`suspensionGapSeconds` 已废弃且被忽略。

---

## 诊断与崩溃上报

SDK 内置日志落盘、崩溃捕获与上报通道。**这一节涉及数据出境，接入前请完整阅读。**

### 默认行为

| 子系统 | 默认 | 说明 |
| --- | --- | --- |
| 日志落盘 | **默认开启** | 首次写日志时自动启动，无需调用任何 API |
| 崩溃捕获 | **默认关闭**，需显式 opt-in | 会替换进程级信号与异常处理器 |
| 报告上传 | **默认开启** | `RTCEngine.create` 时会投递积压报告 |
| 常规日志段上传 | **默认关闭** | 只有出错 / 崩溃的段才上传 |

也就是说：**不做任何配置的情况下，SDK 会在出现错误或崩溃时把日志段上传到 QuickVO 的服务器。** 关闭方式：

```swift
RTCEngine.engine.uploadLog = false
```

### 启用崩溃捕获

```swift
QVDiagnostics.install()              // 使用 .default
QVDiagnostics.install(.all)          // 额外包含僵尸对象检测
QVDiagnostics.install([.crashes, .metrics])
```

尽早调用，通常在 `application(_:didFinishLaunchingWithOptions:)`。返回 `Bool` 表示是否安装成功；重复调用会被忽略（KSCrash 不支持不重启就重新配置）。

```swift
public struct QVDiagnosticsOptions: OptionSet, Sendable {
    public static let crashes: QVDiagnosticsOptions       // 信号 / Mach 异常 / OC / C++ 异常
    public static let termination: QVDiagnosticsOptions   // 无崩溃报告的终止：内存杀、过热、强杀
    public static let watchdog: QVDiagnosticsOptions      // 主线程卡死，唯一会常驻线程的选项
    public static let metrics: QVDiagnosticsOptions       // 设备与系统状态
    public static let zombies: QVDiagnosticsOptions       // 僵尸对象，会 swizzle dealloc

    public static let `default`: QVDiagnosticsOptions     // crashes + termination + watchdog + metrics
    public static let all: QVDiagnosticsOptions           // default + zombies
}

QVDiagnostics.isInstalled            // 只读
```

> **崩溃捕获是显式 opt-in 而日志不是**，原因是崩溃捕获要替换进程级的信号与异常处理器 —— 一个 SDK 不该在宿主没要求的情况下悄悄拿走这些。

### 与其他崩溃收集器共存

**如果你的 App 已经集成 Firebase Crashlytics、Sentry、Bugsnag 等，不要调用 `QVDiagnostics.install()`。** 两套崩溃收集器会争抢同一组信号与 Mach 异常处理器，谁后安装谁生效，先安装的那套会丢报告，具体表现取决于安装顺序，不可靠。

不启用崩溃捕获，日志落盘与终止原因分类**照常工作** —— 它们靠的是崩溃前写下的状态和下次启动时的推断，不依赖信号处理器。

### 自定义上报通道

默认上报到 QuickVO 的接收端（`logEnvironment` 决定是开发环境还是生产环境）。要改投自己的服务，实现 `QVReportUploader`：

```swift
public protocol QVReportUploader: AnyObject {
    func upload(_ request: QVUploadRequest, completion: @escaping (QVUploadOutcome) -> Void)
}

public struct QVUploadRequest {
    public let artifactID: String
    public let kind: QVReportKind
    public let artifactURL: URL              // 已压缩的报告文件，请流式读取
    public let attributes: [String: String]
}

public enum QVUploadOutcome {
    case delivered              // 成功，本地删除
    case retriable(String)      // 可重试，按退避排队
    case permanent(String)      // 永久失败，不再重试
}

QVDiagnostics.setReportUploader(myUploader)   // 传 nil 恢复默认
```

**只有投递是可注入的，调度不可注入** —— 队列、退避、保留策略与配额留在 SDK 内，因为磁盘是 SDK 在占。

`artifactURL` 指向的文件可能有几 MB，请流式上传，不要整体读进内存。

### 手动触发报告

```swift
// 封存当前日志段并排队，不强制立即联网
QVDiagnostics.captureReport(note: "user reported audio issue")

// 立即上传全部积压，忽略退避与 uploadLog 开关，带进度
QVDiagnostics.uploadReportsNow(note: "user feedback") { progress in
    // 主队列回调
} completion: { result in
    // 主队列回调
    // result.delivered / .failed / .deferred / .alreadyInFlight
}

// 按 SDK 自己的节奏投递
QVDiagnostics.deliverPendingReports()

// 让没有错误的常规日志段也上传（默认关闭）
QVDiagnostics.setUploadsRoutineSegments(true)
```

> 不要把 `captureReport` 接到每通电话结束的地方。一台设备一天打十通电话就产生十份报告，而正常情况下大约每 9 MB 日志才产生一份。它应该挂在「用户反馈」这类明确的用户动作上。

### 磁盘占用

| 项目 | 主 App | 屏幕共享扩展 |
| --- | --- | --- |
| 存储位置 | `Library/QVDiagnostics/` | `<App Group 容器>/QVDiagnostics/` |
| 单段容量 | 10 MB（其中 1 MB 预留给崩溃现场） | 256 KB |
| 软配额 | 64 MB，超出开始淘汰 | 最多 3 段 |
| 硬上限 | 96 MB，达到即暂停写入 | — |
| 常规报告保留 | 14 天 | — |

存储刻意不放在 `Caches/` 下，因为 iOS 会在磁盘紧张时清空 Caches，而那正是最需要日志的时候。

**一个例外：崩溃、卡死、OOM 三类报告不计入 64 / 96 MB 配额，且投递成功前不会删除。** 也就是说如果设备长期无法上传（例如你关掉了 `uploadLog` 又没实现自定义通道），这部分占用没有上界。

### 隐私与合规

上传内容包含：

- **压缩后的日志段** —— SDK 日志行（时间、级别、源文件与行号、消息）、会话 UUID、设备型号、App 版本与构建号、系统版本、主二进制 UUID、内存与热状态采样，以及崩溃现场（堆栈、线程状态、二进制镜像列表）
- **HTTP 查询参数** —— `app_id`、`user_id`（房间用户 ID）、`ins_id`（报告 ID）、`type`、`desc`（不超过 200 字符的摘要）、`origin=ios`

日志行内的用户标识、Token、密码、Cookie、签名、API Key 等敏感字段在写入时就已做脱敏（哈希指纹而非明文）。但**上传的查询参数里 `user_id` 是完整值**。

填写 App Store 隐私清单时，至少需要披露：设备标识符（硬件型号）、App 与系统版本、诊断日志、崩溃数据，以及数据被发送至 QuickVO 服务器（若注入了自定义通道则是你自己的服务器）。

---

## 崩溃符号化

**SDK 帧的符号化依赖你自己 App 的 dSYM，请务必留存每一个发布版本的 dSYM。**

`QuickVO.xcframework` 是静态库，产物是一个 `ar` 归档。静态归档不经过链接，因此它既没有 `LC_UUID`，也不会生成 dSYM ——`dwarfdump --uuid` 对它返回空。SDK 代码是被链接进**你的 App 二进制**的，所以运行时标识这段代码的 UUID 是你 App 的 UUID，能够解析它的也只有你 App 的 dSYM。

`build-manifest.json` 里没有 UUID 字段，原因就是不存在可填的 UUID。它用版本号加 commit 标识构建，供你把一份崩溃报告对上当时链接的是哪个 SDK 版本。

两点需要预期：

- **SDK 帧只能还原到函数名，没有文件与行号。** 静态库出厂前已被 strip，不携带 DWARF，所以你的 dSYM 里没有 SDK 的行号信息。这是设计结果而非符号化失败，符号化工具不应把它报成错误。
- **你自己代码的帧照常有文件与行号**，因为那部分调试信息由你的构建产生。

如果启用了诊断上报，报告会携带崩溃时已加载的二进制镜像及其 UUID（含 App 主镜像），按该 UUID 匹配 dSYM 即可，不要用版本号或构建号去匹配——同一版本号可能对应多次构建。

---

## 错误码

所有错误都实现 `RoomError`（`LocalizedError` + `CustomStringConvertible`），可直接读 `localizedDescription`。

```swift
public enum ConnectError: RoomError {
    case connectError(Int32, String? = nil)      // 服务端业务错误码
    case connectFailure(Int32)                   // 信令连接失败
    case connectTimeOut(String? = nil)           // 超时，关联值是接口名
    case disConnected                            // 请求期间连接已断开
    case publishStreamFailure([RoomTrackType])
    case subscribeStreamFailure([RoomUserSubData])
    case unSubscribeStreamFailure([RoomUserSubData])
    case trackNotPublished([RoomUserSubData])    // 订阅了对方还没发布的轨道
    case startScreenShareWithoutGroupId
    case screenShareGroupUnavailable(String)     // App Group 容器不可达
    case screenForbid
    case noAuth                                  // 无权限：userId 为空 / 未入房 / 无发布订阅权
    case joined                                  // 重复加入
    case notInRoom
    case roomReleased                            // RTCRoom 已释放后仍被调用
    case simulcastNoSFUTrack                     // 切层时找不到已订阅的 SFU 轨道
    case endpointNotConfigured                   // 未配置信令地址
}
```

### 抛出 vs 回调

区分清楚这两条通路，否则会漏掉错误：

- **`join` 前的校验错误**（`noAuth`、`endpointNotConfigured`、`joined`）在联网之前**同步抛出**，`try await room.join(...)` 能直接捕获。
- **发布 / 订阅类错误**（`publishStreamFailure`、`subscribeStreamFailure`、`trackNotPublished`）通常**不会**让发起的那个调用抛错，而是走 `RTCRoomDelegate.roomError(_:)`。只 `try` 不实现 `roomError`，这些错误会静静消失。

---

## 已知限制

| 限制 | 影响 | 状态 |
| --- | --- | --- |
| xcframework 只有 `ios-arm64` 切片 | **无法在模拟器上编译运行** | 既定形态 |
| 无 SwiftUI 封装 | 需自行包 `UIViewRepresentable` | — |
| 无公开的 `stopScreenShare` | 只能由用户停止录屏或退房触发 | — |
| 无自定义消息通道 | DataChannel 全部内部使用，不能发业务消息 | — |
| `RoomLiveUrlData` 在对外接口里是空结构体 | **直播 CDN 地址功能对接入方不可用** | 待修复 |
| 管理员增删无客户端 API | 只能服务端操作 | — |
| 音频 AEC / NS / AGC 绑定在音频轨创建时 | 通话中改动不生效 | — |
| 美颜不在 QuickVO 里 | 要另接美颜包，启动时 `QuickVOBeauty.install`；没装插件时 `filter` 直通 | — |

---

## API 拼写说明

下列拼写错误已固化在公开 API 中，改动会破坏所有接入方，因此保留。**它们不是文档笔误，请照抄。**

| 实际拼写 | 本应是 |
| --- | --- |
| `partipant` / `localPartipant` | `participant` |
| `RTCRoom(delegat:)` | `delegate:` |
| `scence:`（初始化标签） | `scene:` |
| `enalbleSimulcast` | `enableSimulcast` |
| `simucast` | `simulcast` |
| `defaultAuioSpeakerOn` | `defaultAudioSpeakerOn` |
| `addAuidoTrack` / `RoomAuidoTrack` / `RoomAuidioTool` | `Audio` |
| `camerPosion` / `RTCCameraPosion` | `cameraPosition` |
| `RTCCameraPosion.font` | `.front` |
| `audiollevel` | `audioLevel` |
| `NetMonitorValue.donw` | `down` |
| `NetMonitorValue.frameWith` | `frameWidth` |
| `sceenP2P` | `screenP2P` |
| `RoomVideoRrocessMode` | `RoomVideoProcessMode` |
| `getCaputureBuffer` / `setCaputureBuffer` | `Capture` |
| `PaticipantForbidAction` | `Participant` |
| `renderFisrtFrame` | `renderFirstFrame` |
| `RTCParticipantAtion` | `Action` |

---

## 版本与迁移

**1.8.30：** 当前稳定版。删除 `createWhiteboard` / `joinWhiteboard` / `quitWhiteboard` / `destroyWhiteboard`，也不再发送 `toggleWhiteboard`。房间板 id 只跟 `join`、`syncRoomInfo` 和 `onWhiteboardStateChange`。业务创建成功后，服务端保证随后写入 `room.whiteboardId`。业务 `leave(destroy: true)` 成功后，服务端保证清空板 id，并通知包括操作者在内的全员。`attach` 只在 `room.whiteboardOwner` 是本机时带上 `creatorUserId`。同时删除 `ConnectError.whiteboardAlreadyExists` 和 `ConnectError.whiteboardUnavailable`。画布工具、插图和权限与 **1.8.29** 相同。音频通路与 **1.8.27** 相同。`from: "1.8.29"` 会升到这一版。已经 exact 锁定 `1.8.29` 的工程要改到 `1.8.30`。旧的四个白板 RTC 调用无法编译。
- 验收：业务创建成功后，等到非空 `room.whiteboardId` 再 `attach`。业务销毁成功后，包括操作者在内的全员收到空回调。完整接法见 [docs/whiteboard-1.8.30.md](docs/whiteboard-1.8.30.md)。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", from: "1.8.30")
```

**1.8.29：** 修复 `createWhiteboard` 期间空的房间板状态把本地 `room.whiteboardId` 清掉的问题。创建成功返回后，创建者可以立刻 `attach`。创建窗口内的空回调不是关板。新增只读属性 `room.whiteboardOwner`。`attach` 优先按房间 owner 决定是否传 `creatorUserId`。画布工具、插图和权限与 **1.8.28** 相同。音频通路与 **1.8.27** 相同。这一包仍提供四个白板 RTC 方法，请改用 **1.8.30**。
- 验收：创建者 `createWhiteboard` 成功后 `room.whiteboardId` 保持为传入 id，并能立刻 `attach`。创建期间即使出现空状态，本地 id 也不被清掉。真正关板后其他人收到空回调。完整接法见 [docs/whiteboard-1.8.29.md](docs/whiteboard-1.8.29.md)。

**1.8.28：** 本场由本机 `createWhiteboard` 创建的板，`attach` 会把本机 `userId` 作为 `creatorUserId` 交给画布。创建者默认可编辑，后加入的人默认只看。新增 `insertImage(dataURL:)` 和 `replaceImage(dataURL:)`，可插入或替换 PNG、SVG。选中图形改颜色时，`display.allowsFill` 为 true 应 `patchSelection` 的 `fill`，`stroke` 是边框。白板 JWT 的 `room_id` 必须等于板 id。`destroyCollaboration()` 之后不要 `reconnect()`，需要重新 `attach` 或 `reload()`。音频通路与 **1.8.27** 相同。这一包在创建白板期间若收到空的房间板状态，可能清掉本地板 id，请改用 **1.8.29**。
- 验收：创建者 `attach` 后 `creatorUserId` 等于本机 userId，并且可以画。后加入的人默认只看。`insertImage(dataURL:)` 能插入 PNG。选中可填充图形后改颜色，图形内部颜色变化。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", from: "1.8.28")
```

**1.8.27：** 通话中只要 live 输出和麦克风已经能采集，SDK 就保住这一对，不再为了回到旧的 `desiredRoute` 改口、钉本机麦或停引擎。路由选择器选已连接的蓝牙 HFP 设备后，live 停在该设备，`desiredAudioRoute` 也跟随它。宿主不必再靠 `acceptSystemRoutePickerSelection()` 才能保住选择结果。只有 live 这一对采不到时才恢复。同一硬件格式只重建一次音频图。退房时会在断开前再报一次会话累计流量。宿主接法与 **1.8.26** 相同。
- 验收：路由选择器选已连接手表后，输出停在手表，对端能继续听到本端。日志出现 `[av] path_decision action=keep`，随后 `[av] audio_path phase=capturing`。`desiredAudioRoute` 与 live 一致。

**1.8.26：** 修复 1.8.25 进房后对端无声。开麦后如果采集还没出首帧，SDK 先用占位静音保住已发布的音频 mid，首帧到达后再在同一条 sender 上改送活采集，不再重新发布。socket 发布等到进房结果落地。语音房不再预开用不到的视频接收槽。订阅遇到 `Duplicate a=mid` 会先在同一条连接上重试。`.standard` 下路由选择器选扬声器后，输出停在扬声器。白板画布就绪后默认白底和点状网格。宿主接法与 **1.8.25** 相同。这一包在路由选择器选已连接的蓝牙设备后，可能把路由写回扬声器，请改用 **1.8.27**。
- 验收：对端能听到本端。开麦后日志出现 `[av] audio_path phase=capturing`。采集未出首帧时可以先看到 `[pub] placeholder type=audio`，随后 `[pub] placeholder_to_live`。路由选择器选扬声器后不会立刻回到听筒。

**1.8.25：** 修复 1.8.24 开麦后在 `audio.device.que` 上的崩溃。采集回调不再对同一条串行队列做 `sync`。宿主接法与 **1.8.24** 相同。这一包进房后对端可能无声，路由选择器选扬声器也可能被写回听筒，请改用 **1.8.27**。
- 验收：开麦后进程不崩，日志出现 `[av] audio_path phase=capturing`。`audio.device.que` 上没有 `EXC_BREAKPOINT`。

**1.8.24：** 音频采集和路由改由 SDK 统一管理。宿主实现 `audioPathDidChange`，用 `AudioPathState.phase` 画麦；`microphone=on` 只表示意图。开麦后当前麦采不到时，SDK 自己回到本机麦。`failed` 才是开麦失败。删除 `audioRouteUnusable` 和回调里的自救 `setAudioRoute`。中断回调里不要关麦、改路由或 `setActive`。通话中不要调用 `RoomAuidioTool.checkRecordAndPlay`。完整接法见[音频通路](#音频通路)和 [docs/audio-path.md](docs/audio-path.md)。抖动缓冲、流量上报和白板与 **1.8.23** 相同。这一包开麦后会在采集回调里崩溃，请改用 **1.8.27**。

**1.8.23：** 修复默认音频抖动缓冲。`RTCRoomConfig.config.audioJitterBufferMaxPackets` 仍默认 `-1`，但从这一包起实际写入 `200`，不再把 `-1` 交给 WebRTC。`1.8.18-13` 到 `1.8.22` 会把 `-1` 夹成 `20` 包，弱网会议容易卡顿、电音。接收端 NetEq 的快速加速也改为关闭，积压后按普通加速追延迟。宿主仍可在进房前设 `20...1000`，弱网可继续显式用 `500`。默认路径日志应看到 `[webrtc] audio_jitter_buffer_max_packets=200`。用法见[音频抖动缓冲](#音频抖动缓冲)。房间流量上报的心跳字段、单位和周期不变，客户端改用会话累计账本，避免重建连接后少报。白板宿主 API 与 **1.8.22** 相同，完整说明见 [docs/whiteboard.md](docs/whiteboard.md)。

**1.8.21-2：** 预发布。内容与 **1.8.21-1** 相同，另把美颜从 `dlsym` 改成直接调用。App Store 导出会剥掉主二进制导出表，`dlsym` 找不到入口，所以这一包由宿主调用 `RTCCapturePlugin.install`。`QuickVOBeauty.install` 会做这件事。没装插件时 `video.filter` 仍是直通。采集路由和白板与 **1.8.21-1** 一样。`from: "1.8.20"` 不会升到这一包。已经 exact 锁定 `1.8.21-1` 的工程要改到 `1.8.21-2`。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", exact: "1.8.21-2")
```

**1.8.21-1：** 预发布。在 **1.8.20** 的采集路由修复之上，重新带上 **1.8.19-2** 的白板画布。已连接的蓝牙麦先试；采不到或持续数字零时，回到能录音的内置麦。白板仍是一场一块板，`RTCWhiteboardView` 加载画布，进房参数带 `role`，就绪等 `boardReady`。`from: "1.8.20"` 不会升到这一包。请 **exact 锁定 `1.8.21-1`**。用法见[白板](#白板)和 [docs/whiteboard.md](docs/whiteboard.md)。美颜仍走 `dlsym`，App Store 导出后会失效；要测美颜请用 **1.8.21-2**。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", exact: "1.8.21-1")
```

**1.8.20：** 基于 1.8.18 的采集路由修复，不含 1.8.19 白板画布。已连接的蓝牙麦先试；如果采不到，通话会在扬声器和听筒之间换，并用内置麦继续试，直到产出缓冲。没落地的路由写入不算用户选择。蓝牙麦持续数字零不算采集成功，会回到当时路由上的内置麦并重新开始播放。`from: "1.8.0"` 会升到这一版。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", from: "1.8.20")
```

**1.8.19-2：** 预发布。进房参数增加 `role`（`.writer` / `.viewer`）。观众不能画，换角色用 `setRole`，会重新连接；`setWriteEnabled` 只关本机下笔。`whiteboardURL` 传会议信令地址，画布自己取协议和主机。就绪优先等画布的 `boardReady`。请 **exact 锁定 `1.8.19-2`**。`from: "1.8.19-1"` 不会升到这一包。这一包不含 1.8.20 的采集路由修复。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", exact: "1.8.19-2")
```

**1.8.19-1：** 预发布。白板画布进入 SDK：`RTCWhiteboardView`，自定义按钮通过 `setTool` / `setPen` / `setDrawOptions` / `undo` / `clear` / `insertImage` 唤起。协作地址和画布页用 `RTCEngine.create` / `configure(whiteboardURL:whiteboardPageURL:)`，在 `join` 时抄进房间，不再从信令 host 推导，SDK 也不内置页面域名。一个房间只能有一块板：重复创建同一个 id 直接成功，创建另一个 id 抛 `ConnectError.whiteboardAlreadyExists`；`joinWhiteboard` 的 id 必须等于当前板号。穷举 `ConnectError` 时补上 `whiteboardAlreadyExists` 和 `whiteboardUnavailable`。`from: "1.8.18"` 不会升到这一包。请 **exact 锁定 `1.8.19-1`**。用法见[白板](#白板)和 [docs/whiteboard.md](docs/whiteboard.md)。这一包不含 1.8.20 的采集路由修复。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", exact: "1.8.19-1")
```

**1.8.18：** 此前稳定版，与预发布 **1.8.18-15** 同内容。已经 exact 锁定 `1.8.18-15` 的工程改到 `1.8.18`，行为不变。`1.8.18-14` 及更早的后缀包不是这一稳定版的全部内容。现在 `from: "1.8.0"` 会升到 **1.8.20**。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", from: "1.8.18")
```

**1.8.18-1 到 1.8.18-15 是预发布线。** 按语义化版本，`1.8.18` 高于这些带后缀的版本。

**1.8.18-15：** 静音进房后第一次开麦，以及麦已经开着时的 `track_inactive`，都会换一条新的麦克风发送端，房间通知里的 track name 换成这条新轨。已经订上这条麦的订阅方用通知里的新名字重拉，mid 仍是自己的接收 m-line。之后的关麦、再开麦留在这一条上，不再换名。麦还关着时的 `track_inactive` 仍只补静音，不换名。请 **exact 锁定 `1.8.18-15`**。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", exact: "1.8.18-15")
```

**1.8.18-14：** 信令断开后不再因为媒体还连着就把重连无限挂起。从最后一次信令入站起，前 30 秒按 0、1、2、4、8 秒退避重拨；满 30 秒仍无入站则每 2 秒一拨，第一拨复用当前 socket 对象，之后新建对象，握手头 `sg` 保持这次进房的第一个值。满 40 秒仍未恢复，无论 ICE 是否还 up，都 `quitRoom`，然后 `roomError(.disConnected)`、`roomStatus(.disConnect)`、`didClose(.disconnected)`。这 40 秒的重试过程中，媒体仍 up 时 `roomStatus` 保持 `.connected`。请 **exact 锁定 `1.8.18-14`**。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", exact: "1.8.18-14")
```

**1.8.18-13：** 可以设置音频抖动缓冲的最大包数。进房前写 `RTCRoomConfig.config.audioJitterBufferMaxPackets = 500`。`-1` 是默认。`20...1000` 原样生效，更小抬到 20，更大收到 1000。离会不会清掉这个值；`RTCEngine.destroy()` 恢复 `-1`。新建连接时生效，已有连接的 ICE 重启仍用创建时的值。日志是 `[webrtc] audio_jitter_buffer_max_packets=`。这一包到 **1.8.22** 曾把默认 `-1` 写进连接，WebRTC 137 会夹成 `20` 包；**1.8.23** 起把 `-1` 写成 `200`。用法见[音频抖动缓冲](#音频抖动缓冲)。请 **exact 锁定 `1.8.18-13`**。

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", exact: "1.8.18-13")
```

**1.8.15-1 是预发布，不是稳定版。** `from: "1.8.14"` 会升到当前稳定版 **1.8.18**，不会停在 `1.8.15-1`。要这一包请 **exact 锁定 `1.8.15-1`**。

**1.8.15-1：** `onPublish` 比 `onJoin` 先到、名册里还没有这个人、也没有退出标记时，用这条发布里的 `User` 建一个成员，插入名册，回调一次 `didJoin`，再订阅轨道。人已经在名册里时只订阅，不再回调 `didJoin`。之后的 `onJoin`、批量加入和快照把人合进同一个对象，不再回调第二次 `didJoin`。人已经退出、名册里没有他时，不重建成员，这条发布的轨道留在退出标记上；下一次进房或快照收进这个人时再订阅这些轨道并清掉标记。本端自己的 `onPublish` 不建成员。离开房间和开始下一次加入时清掉标记。

**1.8.14** 是当时的稳定版。现在 `from: "1.8.12"` 会升到 **1.8.18**。应用内接听仍用 `.standard`。WebRTC-iOS 依赖仍是 `from: "0.0.2"`。这个 tag 又原地替换了一次（远端轨道对象在收包为 0 与重拉时保持不变、只由服务端事件移除；之前一次是订阅协商在断线后补完、死会话推送触发重建）：已经解析过上一包 1.8.14 的工程要清掉 Swift Package 缓存再解析。这一包在会议切通话之上。路由上暂时没有麦克风时，音频通话和视频通话都照常进房，采集等输入出现后再按原意图打开。最后一间结束时先清掉扬声器覆盖。

**1.8.14：** 远端的 `RoomVideoTrack` / `RoomAudioTrack` 每个成员每种类型只有一个对象，直到服务端事件（关轨、退出、离开、取消发布、发布权限被收回）或宿主自己 `unSubscribe` 才会收到 `removeVideoTrack` / `removeAudioTrack`。收包为 0 时画面停在最后一帧，不会被移除。看门狗重拉换到新 mid（日志 `receiver_adopt`、`track_adopt`）、2127 刷新、共享接收器修复、SFU 重建 / 重启 / 版本变更、P2P 与 SFU 互切，都把新接收器接进同一个对象，不再回调 remove + add。视图已有画面时，新接收器先挂一个隐藏探针，等它解出第一帧再接管视图（`feed_pending` → `feed_swap reason=first_frame`），之前一直显示旧画面。内部移除只把对象暂存（`track_park`），对象仍在 `getTrack(type:)`、`videoTracks`、`audioTracks` 里。看门狗重拉次数用完后只上报一次 `subscribeStreamFailure`（`reason=.forwardingDropped`，日志 `[watchdog] stalled ... track=kept sfuSub=kept`），不再退订也不再移除轨道，之后每 `slowHealIntervalMs`（默认 60 秒）慢速重拉一次。连续 `budgetResetHealthyMs`（默认 60 秒）收包增长后，重拉次数恢复。屏幕共享对端帧率为 0（静态画面）不算断流。本地没有这个 mid 的 inbound 统计按 0 包计。同一个对象的 `trackId` 会随接收器切换而变化，宿主应按对象而不是 `trackId` 识别轨道。

**1.8.14：** 订阅只在 `renegotiate` 回 200 之后才算成功。answer 已经生成、`renegotiate` 因 socket 断开没有回包时，SDK 保留这份 answer（日志 `[sub] answer_pending reason=disconnected`），socket 恢复后先把它原样补发（`answer_resend begin` / `answer_resend done`），再做别的协商。补发前这批轨道的音频和视频都不挂载（`render_hold ... reason=answer_pending`），也不回调 `didSubscribed`。补发被拒或超时就重建 SFU 连接（`answer_resend failed ... fallback=rebuild`）。同一时刻只有一条 SFU 协商在路上：发布、订阅、退订、关麦退发布、ICE restart 和 TURN 重协商依次进行。`onTrackInactive` 的 `session` 为空且 `tracks` 为空，是服务端告诉本端会话已作废，现在每条本地会话重建一次（日志 `track_inactive ... decision=rebuild`）。这条推送若能归到本端已放弃、服务端可能仍在处理的旧请求上（`staleKill=true`），这次重建不占重建名额（`rebuild_slot refund`），总时限不变。`renegotiate` 被拒、`pullTrack` 超时（`[sub] failed reason=renegotiate_failed` / `pull_timeout`）、`publish` 超时或 2016 `repeated_local_track_error` 都会重建连接。其它发布失败先回滚本地 offer（`[pub] rollback`）再按原流程处理。2016 只有 `desc` 恰好是 `Empty rtc tracks!` 时才按纯接收端的 ICE restart 处理。`publish` 超时不再重发。等待上限改为订阅 45 秒、发布 30 秒、退订 25 秒，都长于服务端自己的处理上限。对方因 `not_found_track` 要求重发、但没带 `trackName` 时，按类型重发本机当前在发的那一路。会话已经换掉时，失败的 `pubNotify` 不再用旧会话重发（`notify_drop reason=session_replaced`）。

**1.8.14：** 会议切到通话时，离开那一间的 `stopRecording` / `stopPlayout` 不再改共享设备的意图。后继在 `quit(.handoff)` 之前调用一次 `reserveNextCall()`，`await` 退出后再 `prepareAudioGraph` 和 `join`。关麦会议留下的关麦位不再挡住后继 `enableMicrophone(true)`。离开会议拆设备期间的 `setCaptureEnabled(false)` 会被跳过（日志 `capture_enabled skip reason=handoff`）。会议连接关闭时 ADM 回调作废，引擎会停一下（`terminate session`），这不是关麦。后继 `prepareAudioGraph` 建连后出现 `graph_rebuild reason=adm`，按离开前的播放和麦的开关重新启动。后继自己的关麦在退出刷完音频队列之后仍然生效。外放加手表导致 `inputs` 为空时，进房日志是 `audio_defer reason=no_input`，不报 `microphone_unavailable`。输入出现后按开麦意图打开采集。钉麦失败不再把 `overrideOutputAudioPort(.speaker)` 写回去。最后一间结束日志是 `session_deactivate override=none`。`.standard` 加无缝切换仍是 `.voiceChat`，外放不要改 `.videoChat`。

**1.8.14：** `.standard` 下用户在控制中心或应用内路由选择器把声音切到听筒（或别的口），SDK 把它记成 `desiredAudioRoute`（日志 `adopt_route source=system`），不再写回扬声器。这时 `audioSessionRouteDidChange` 的 `source` 仍是 `.system`，但 `desired == output`。自动补回扬声器只发生在 SDK 自己动会话（改类别、激活、钉麦、建图、引擎启动）后 2 秒内（日志 `speaker_restore`）。设备接入或断开不会被自动采纳，仍由宿主决定。新增 `RTCRoomDelegate.audioRouteUnusable(_:_:)`：外设写入没落上（`.notLanded`）、蓝牙输出没有麦克风（`.noInput`）、采集重建后仍无声（`.silentCapture`）时上报，日志 `route_unusable`。同一外设同一原因在声音离开它之前只报一次。SDK 不替宿主挑下一路，宿主从输出栈里移除 `issue.output`，再 `setAudioRoute` 下一项（没有可用外设时音频通话用听筒，视频通话用扬声器）。按外设身份移除，不要盲目弹栈：`oldDeviceUnavailable` 和这个事件可能都会来。

**1.8.14：** 从蓝牙耳机切到手机扬声器时，如果耳机掉进只有播放、没有麦克风的 A2DP，SDK 会再写一次扬声器（日志 `set_route_speaker_retry reason=output_only`）。第二次仍不是扬声器，就把这副耳机拉回它自己的 HFP（日志 `set_route_restore_hfp`），然后才返回失败。通话不会停在 A2DP 上。成功时出口是扬声器；失败时 `settledElsewhere` 的活路由是带麦克风的 HFP。

**1.8.14：** iOS 屏幕共享在送进编码器之前处理方向。竖屏（方向 1、3）只旋转。方向 6 转 270°、方向 8 转 90°，帧本身标 0°，不再左右翻转。上一包在转正之后又做了一次水平镜像，远端看到的是左右相反。方向 2、4、5、7 仍是先翻转再把旋转标在帧上。翻转器在进程内编译内嵌着色器。编译或翻转失败时不再丢帧，改为发出未翻转的画面并带上立起它的旋转。成功日志是 `mirror_flip_ready`，横屏方向日志是 `ori=6 mirror=false rtc=0 flip=270`，另一方向是 `ori=8 mirror=false rtc=0 flip=90`。失败是 `mirror_flip_unavailable publishing_unflipped` 或 `mirror_flip_failed publishing_unflipped`。摄像头的「视频镜像」仍只作用于本机自拍预览，不作用到屏幕共享。

**1.8.13-1 到 1.8.13-8 是预发布线。** 按语义化版本，`1.8.13` 高于这些带后缀的版本。`1.8.13-8` 及更早的后缀包不是这一稳定版的全部内容。

**1.8.13：** 包含 1.8.13-1 到 1.8.13-8 的全部行为，并修了演讲者大图在订阅收尾时闪一下。摄像头已经挂在 `RoomVideoView` 上并且在出画时，后面的订阅不会清掉这一帧，也不会对同一块 view 再挂一次。第一次订上这路摄像头时，画面等到 answer 落地后才交给 App。重连放弃后 SDK 不本地 `close`，宿主收到一次 `roomError`（`room disConnected`），需要自己 `quit()`，对方才会离开。本机回铃是 `startRingtone` / `setRingtoneVolume` / `stopRingtone`。连着只有 HFP 的手表时，扬声器会钉内置麦。各条的细节见下面的预发布说明。

**1.8.13-8：** 重连放弃时不再本地 `close`。宿主收到一次 `roomError`，错误是 `room disConnected`。房间和套接字还在，请在这个回调里调用 `quit()`，对方才会收到离开。日志是 `[reconnect] room_error error=disConnected`。两种情况会到这里：40 秒重连到期（`gave_up reason=episodeTimeout`），以及进房后 ICE 从未连上且重建名额用完（`reason=never_connected_exhausted`）。恢复过程中接口抛出的同一个错误不会再推进 `roomError`。已经连通过之后、重连还没放弃时，名额用完仍不关房。

**1.8.13-7 是上一包预发布。** 那一包在首次握手失败后会本地 `didClose`，对方不会退出。要由宿主 `quit()` 通知对方，请改锁 `1.8.13-8`。

**1.8.13-7：** 进房之后 ICE 从未连上，并且这次重建名额已经用完时，房间按掉线结束。宿主收到 `roomStatus(.disConnect)` 和 `didClose`（`reason` 为 `.disconnected`）。日志是 `[reconnect] ice_failed action=close reason=never_connected_exhausted`。已经连通过一次之后的断线仍走原来的重连阶梯，名额用完不会因此立刻关房。

**1.8.13-6 是上一包预发布。** 要放下扬声器再钉麦的修复请改锁 `1.8.13-6`。1.8.13-7 起的握手失败处理见上面。

**1.8.13-6：** 扬声器 override 还在、又连着只有 HFP 的手表时，先放下 override，把内置麦钉进 `currentRoute.inputs`，再把输出写回扬声器。`setPreferredInput` 抛错时日志带 `domain`、`code`、`message`。钉麦失败在本地以 `microphone unavailable` 结束，不进入开麦等待，也不报 `publish Stream Failure`。

**1.8.13-5 是上一包预发布。** 要放下扬声器再钉麦的修复请改锁 `1.8.13-6`。

**1.8.13-5：** 扬声器已经是输出口、但 `currentRoute.inputs` 为空时，会把内置麦设为 preferred input，不再把「输出已是扬声器」当成路由完成。没有输入端口时只建播放链，回铃可以响；输入出现后再建成双工图。开麦进房要先拿到第一块 PCM，才发 socket join。输入挂不上时在本地失败，不再发出 `tracks=[]` 的 join。

**1.8.13-4 是上一包预发布。** 要内置麦和空 join 的修复请改锁 `1.8.13-5`。

**1.8.13-4：** 会话已经是 `playAndRecord` + `voiceChat` 时，预热不再 `setCategory`，避免把扬声器打回听筒再写回来。引擎启动把扬声器打掉时，补一次 override，不重启引擎；铃声等现场回到扬声器再排。handoff 拆掉的那一通只停自己的铃声。被 `terminal_hold` 拦住的播放在下一通 `attach` 时补上。

**1.8.13-3 是上一包预发布。** 已有回铃接口。要 1.8.13-4 的路由和 handoff 修复请改锁 `1.8.13-4`。

**1.8.13-3：** 新增本机回铃 `localPartipant.startRingtone(_:loop:)`、`setRingtoneVolume(_:)`、`stopRingtone()`。铃声在通话引擎的播放链上循环，不进上行。`prepareAudioGraph` 之后调用，`join` 不会把它停掉；对方接听的信令里再 `stopRingtone()`。CallKit 等 `audioSessionDidActivate(true)` 之后才出声。`quit` 会停。详见[回铃](#回铃)。

**1.8.13-2：** 闭麦、禁麦或没有发布权限不再触发 `silence`，进行中的计时也会清掉。只有麦开着且允许发布时，连续 3 秒没声音才回调一次。同一次安静不重复回调。日志仍是 `[av] silence`。
- 验收：闭麦满 3 秒没有 `silence`。开麦且允许发布后，连续 3 秒低于说话阈值收到一次，继续没声音不重复；再次说话后再安静满 3 秒会再收到一次。

**1.8.13-1：** `isSpeaking` 连续为 false 达到 `RoomAudioCaptureConfig.silenceDuration`（默认 3 秒）后，回调一次 `RTCParticipantDelegate.silence`。再次说话后才会再回调。设成 `nil` 关闭。这一包把闭麦和没有发布权限也算进计时，请改锁 `1.8.13-3`。

此前稳定版 **1.8.12**，与预发布 **1.8.12-23** 同内容，只把版本号改成 `1.8.12`。`from: "1.8.10"` 和 `from: "1.8.11"` 都会升到这一版。应用内接听仍用 `.standard`。WebRTC-iOS 依赖是 `from: "0.0.2"`。

**1.8.12-1 到 1.8.12-23 是预发布线。** 按语义化版本，`1.8.12` 高于这些带后缀的版本。已经 exact 锁定 `1.8.12-23` 的工程改到 `1.8.12`，行为不变。`1.8.12-22` 及更早的后缀包不是这一稳定版的全部内容。

**1.8.12**（即 1.8.12-23）：关麦入会后的静音帧走 WebRTC-iOS **0.0.2**。这一包解决静音定时器里把空缓存按 960 字节下移、`memmove` 长度下溢的崩溃。SDK 侧仍由 `deliverMutedSilenceFrame` 送 20 ms 静音，不新增公开符号。
- 验收：关麦入会，静音定时器触发后进程不崩。日志有 `[av] muted_silence deliver`。

此前稳定版 **1.8.11**（在 1.8.10 上修复 CallKit 扬声器上行噪音）。

**1.8.12-23：** 关麦入会后的静音帧改走 WebRTC-iOS **0.0.2**。这一包解决静音定时器里把空缓存按 960 字节下移、`memmove` 长度下溢的崩溃。SDK 侧仍由 `deliverMutedSilenceFrame` 送 20 ms 静音，不新增公开符号。预发布请 **exact 锁定 `1.8.12-23`**。依赖声明是 `WebRTC-iOS` `from: "0.0.2"`。
- 验收：关麦入会，静音定时器触发后进程不崩。日志有 `[av] muted_silence deliver`。

**1.8.12-22：** 已经订上的远端音频再次 `onPublish` 时，SDK 按看门狗的原位重拉再订这一路。静音帧、DTX、label 不变也会订。不退订，不先摘掉接收轨；拉完 receiver 还是原来那个就继续播。日志是 `[sub] publish_refresh`，接着 `[sub] held_repull via=publish`。P2P 音频不走这条。不新增公开符号。预发布请 **exact 锁定 `1.8.12-22`**。
- 验收：对方再次发布音频后出现 `publish_refresh` 和 `held_repull via=publish`，随后有 `heal_repull_complete`（`sameReceiver=true`）或新的 `playback_gain`。没有 `unsubscribe`。

**1.8.11-1 到 1.8.11-10 是另一条预发布线，不是 1.8.11 的内容。** 已经 exact 锁定 `1.8.11-10` 的工程不要改成 `1.8.11`。按语义化版本，`1.8.11` 高于 `1.8.11-10`，那样会换到这份稳定包，预发布线上的接口不在其中。要那条预发布线请继续 **exact 锁定 `1.8.11-10`**。

**1.8.12-5 是 1.8.12 的预发布，不是 1.8.11 的内容。** `from: "1.8.11"` 不会解析到它，`1.8.12-4` 也不会自动升上来。闭麦入会后再开麦，静音轨要留在原来的发送端，请 **exact 锁定 `1.8.12-5`**。`1.8.12-4` 是上一包，只有退订后再订时把接收 m-line 答回 `recvonly`。

**1.8.12-5：** 闭麦入会发出的静音轨本来就是 0 包。会话检查把它报成失效时，不再对它 `restartPush`；同一份报告里的摄像头和屏幕仍会重启。日志是 `[pub] restart_skip type=audio reason=muted_advertise`。麦开着时的音频重启换到同一条 m-line、同一个 trackId 上，不再 `removeTrack` 之后另加一条 transceiver。开麦先记下麦意图并启动采集，再把轨设为 enabled，这样 `startRecording` 不会在 `host_mute` 上跳过。发送端若是在静音期间被换掉的，开麦会在第一帧 PCM 之后重新发布，编码打开；原来那条发送端仍只 `setAudioSendActive`，不会再打 `[pub] begin`。不新增公开符号。这一包同时包含 1.8.12-4 的接收方向、1.8.12-3 的 mid 独占、1.8.12-2 的联席 `callAction` 和 1.8.12-1 的全景收流修复。
- 验收：闭麦入会后、开麦之前，服务端把静音轨报成失效时有 `restart_skip`，没有 `[pub] restart types=[audio]`。随后 `enableMicrophone(true)`，原来的发送端只打 `audio_rtp active=true`，没有新的 `[pub] begin`，`bytes_sent` 上升。麦开着时如果音频被重启，这条音频没有 `removeTrack`，`[pub] wait type=audio reason=first_buffer` 之后包数上升。

**1.8.12-4：** 退订把接收 m-line 收成 `inactive` 之后，下一次订阅在 `createAnswer` 之前，把这次要复用、当前仍是 `inactive` 的接收 transceiver 设回 `recvonly`。本端正在发送的 transceiver 不改。`answer` 或 `renegotiate` 没完成时，方向恢复成 `inactive`。日志是 `[sub] receiver_reactivate`。不新增公开符号。`simulcast` 仍按客户端传入的值送出，`.low` 仍是 `"q"`。发布端没有这一层时由 SFU 转发实际在发的层，这一包不含该 SFU 行为。这一包同时包含 1.8.12-3 的 mid 独占、1.8.12-2 的联席 `callAction` 和 1.8.12-1 的全景收流修复。
- 验收：退订摄像头后再订，复用的 mid 有 `receiver_reactivate`，随后 `receiver_packets` 的 `to` 大于 0，已经挂上的视图出首帧。本端发送的 transceiver 不在这条日志里。

**1.8.12-3：** 一条 SFU mid、一条原生接收轨只留给注册表里的那一个 `(userId, type)`。第二个订阅者在 `attach` 时不会把这条 mid 写进自己的记录；已经写上的重复持有者会被 `removeVideoTrack`，再按 `(userId, type)` 重拉，请求里不带旧 mid。看门狗把一路从旧 mid 换到新 mid 时，仍记着旧 mid 的其他人同样被清掉并重拉。同一条 mid 连续两次仍被写成重复持有后停止，日志是 `[sub] receiver_claim_giveup`。释放日志是 `[sub] receiver_claim_release`，拒绝第二个写入是 `[sub] receiver_claim_reject`。不新增公开符号。这一包同时包含 1.8.12-2 的联席 `callAction` 修复和 1.8.12-1 的全景收流修复。
- 验收：摄像头重拉从 mid=5 换到新 mid 后，仍记着 mid=5 的屏幕有 `receiver_claim_release reason=displaced`，随后 `removeVideoTrack`，再按屏幕类型重拉且请求不带 `5`。同一条 mid 上的第二个摄像头有 `receiver_claim_reject` 或 `receiver_claim_release reason=duplicate`。

**1.8.12-2：** 设联席主持人时，角色通知里没有 `callAction` 不再把对方写成 `videoEnable(false)`。`onMeetSpecialRolesChange` 的 `users` 只更新权限。字段缺失时不调用 `actionChangeWith`，已有的音频、视频、屏幕位保持不变。日志是 `[room] call_action skip reason=absent`。包里显式带了 `callAction=0` 时仍按关闭处理。再次入房的合并如果也缺这个字段，保留本地已有掩码。不新增公开符号。这一包同时包含 1.8.12-1 的全景收流修复。
- 验收：把正在开摄像头的人设为联席后，没有 `action(.videoEnable(false))`，`participant.videoEnable` 仍为设联席之前的值。日志是 `[room] call_action skip reason=absent`。显式 `callAction=0` 仍回调 `videoEnable(false)`。

**1.8.12-1：** 全景宫格在只订、只退摄像头之后，仍在订阅的屏幕继续对着当前这条接收轨。`receiver.track` 每次读取都是新包装，身份用原生轨（`isEqual`），不再用 `trackId` 字符串。字符串相同但原生轨已经换掉时，先 `removeVideoTrack` 再 `addVideoTrack`，原来的 view 迁到新轨上。同一次整段 SDP 之后，每条仍在订阅的视频打 `[sub] receiver_check`（`sameNative`、`mid`、`trackId`），约 1 秒后打 `[sub] receiver_packets` 或 `[sub] receiver_stall`。屏幕进入转发看门狗：发布端仍在推而本机包不涨时，重拉这一路，不先退订。重复订阅被滤掉时日志是 `[sub] filter reason=duplicate`，带 user 和 type。这次收流修复不新增公开符号。相对稳定版 1.8.11，这一包同时带上 1.8.11-1～1.8.11-10 已有的公开增量（`RTCAudioRouteSwitching`、`publishMicrophoneMuted`、`prepareAudioGraph`、`requestKeyFrame`、`keyFrameIntervalFrames`、`RoomSubscribeFailureReason.forwardingDropped`）。
- 验收：屏幕已在画时再订摄像头，有 `receiver_check type=screen sameNative=true`，随后 `receiver_packets` 的 `to` 大于 `from`。原生轨换了则有 `receiver_replace`，然后 `removeVideoTrack` 和 `addVideoTrack`。只退离开页面的摄像头时，屏幕 mid 不在 `unsubscribe` 里，也没有 `receiver_stall`。

**1.8.11：** CallKit（`.systemCallUI`）从听筒切到内置扬声器后，对端听到的是人声。会话保持 `.voiceChat` 时，采集图声道保持 1，不再按扬声器硬件的 2 声道拆图。
- 不改 category / mode，也不把 mode 写成 `.videoChat`。
- 验收：切扬声器后没有 `graph_rebuild ... mode=voiceChat channels=2`。mode 仍是 `voiceChat`。对端是人声。CallKit 视频在 mode 仍是 `voiceChat` 时同样不再出现 `channels=2`。

此前稳定版 1.8.10（与 1.8.10-7 同内容）。1.8.9 线仍停在 **1.8.9-9**（与 1.8.10-3 同内容）。

下面是预发布线 **1.8.11-10** 及更早后缀版本的说明，不属于稳定版 1.8.11。

**1.8.11-10：** 画面闪的时候，日志能对上是哪一块视图、谁把首帧标记清掉的。同一块 view 已经在画时再次赋值仍不 `rearm`（与 1.8.11-9 相同）。
- 每次清空首帧标记打 `[render] rearm id=… metal=… reason=attach|api mirror=… same=… trackId=…`，并带最多 12 帧调用栈。`reason=api` 是业务调用了 `rearmFirstFrame()`。`reason=attach mirror=true same=true` 是双路径下同一块 view 又被赋给 `track.render`，这次没有 `[render] attach`。
- `[render] size_sync` 和 `[render] first_frame` 带同一个 `metal=`。新建渲染器打一次 `[render] renderer.init metal=…`。
- 验收：成对的 `size_sync` + `first_frame` 前面，同一个 `metal=` 有一条 `rearm`。没有 `rearm` 而 `renderer.init` 在增加，是视图被新建。

**1.8.11-9：** 同一块 `RoomVideoView` 已经在画时，再次赋给 `track.render` 不再清画面。宽高没变就不再 `size_sync`，也不再 `setFirst`。
- 已经挂在同一条轨上的 view 被再次赋值时，直接返回，不调用 `rearmFirstFrame()`。换上另一块 view 时仍会重新 arm，下一帧可以再报一次首帧。
- 盖住画面、等下一次 `renderFisrtFrame` 再显示的调用方，在盖住时自己调用 `RoomVideoView.rearmFirstFrame()`。
- 验收：预览停在固定尺寸上时，每路 view 只有一条 `[render] size_sync` 和一条 `[render] first_frame`。之后不再成簇出现，小窗不再按这个节奏闪。

**1.8.11-8：** 观众第一次建连失败会换一条新的 SFU 连接。信令心跳一律发 `heartbeat`。订阅的 `renegotiate` 在远端 offer 已经 `setRemote` 之后返回 2020，或客户端自己超时，会拆掉这条没送出 answer 的连接再订阅。单路退订改回 `inactive`，共享连接保持。
- 进房后、ICE 还没 `connected` 时也发 `heartbeat`。`net.joined` 仍只在 ICE 接通后置上。`heartbeatEx` 不再发送；旧回包仍按回声丢掉。
- 首次 checking 以 `failed`（state 4）结束时，日志是 `[reconnect] ice_failed action=replace_pc reason=never_connected`，随后重建并重新订阅。已经连通过一次之后的断线仍走原来的重连阶梯。
- `renegotiate` 超时日志是 `[sub] failed reason=renegotiate_timeout`。`pullTrack` 自己超时、远端描述还没设上时，仍按轨重试。看门狗对单轨的重拉失败不因此拆整房连接。
- 单路退订把这一路收成 `inactive`，端口和编码保留，`trackId` 不变。失败时恢复方向和 `isEnabled`。离会的 `stopAll` 仍 `stop` 全部接收端。重新订阅仍会打开 `isEnabled`；当时没有别的远端音轨在播时，仍会 `playout_cycle`。
- 这次退订从 `setLocal` 到结束后约 1 秒内，ICE `disconnected`（5）和 `checking`（1）只打 `[sub] unsubscribe_ice ignore`，房间保持已连接。若这段里状态掉下去，或协商结束时本来就不是 connected，再等 15 秒；到点仍未连上才重连。`failed`（4）立刻重连。
- 只收不发的 ICE 重启如果拿到空的 `remoteSdp`，只有 ICE 已经是 connected 或 completed 才算成功。否则日志是 `renegotiate=false ok=false`。
- 验收：观众进房后心跳事件名是 `heartbeat`。answer 超时后有 `renegotiate_timeout` 和一次 SFU 重建，而不是同一条连接上的 `codes=[0,…] reason=transport` 空等。单路退订日志是 `[sub] unsubscribe_inactive`，随后 `[sub] unsubscribe_complete`，没有 `cause=ice_failed`。

**1.8.11-7：** 同一人离开再进时，订阅交回的是新的音视频轨，播放器会重新开。离开时的退订会 `stop` 对应的接收 transceiver，这次 offer 把该 m-line 收成端口 0，不再把同一条已 `remove` 的轨以 `isEnabled = false` 交回来。新的远端音轨 attach 时，如果当时没有别的远端音轨在播，会先结束退订后那次空的 `start_playout`，再打一次 `start_playout`。已经有别的远端音轨在播时不重开播放器。
- 退订失败仍回滚本地 offer，房间不因此整房重连。已经 `stop` 的接收 transceiver 不会恢复成原来的方向。
- 验收：离开日志有 `[sub] unsubscribe_release`，随后 `[sub] unsubscribe_complete`。再进后 `[av] playout_cycle reason=remote_attach`，然后 `[av] start_playout`，并且 `attachSFUAudio` / `didSubscribed(audio)` 用的 `trackId` 与离开前不同。

**1.8.11-6：** 开麦进房在 `join` 返回时音轨已经发布。`defaultStartMicrophone == true` 时不复用输入关闭的预热图，进房自己打开输入，等到第一块 PCM 再把 `.audio` 放进这次 offer。`runJoin` 不等摄像头。返回后的 `enableCamera(true)` 立刻占住发布队列，还没发出 `pullTrack` 的订阅让给它。同一次订阅在 `pullTrack` 之前把后到的轨并进这一次协商。
- 开麦且第一块 PCM 一直不来：现有的一次 `produce_watchdog` 重建之后仍没有缓冲，`join` 失败，音轨不进房间。日志是 `[pub] failed type=audio reason=no_first_buffer`。
- `defaultStartCamera == false` 且摄像头没在采集时，`join` 的返回不等摄像头。`enableCamera(true)` 返回前摄像头发布已经入队，第一帧的等待发生在这个任务里。已经发出 `pullTrack` 的那一轮订阅会先结束。
- 关麦的 `publishMicrophoneMuted` 不变：进房就有无声轨，开麦只翻转已有发送闸门。`.audio` 在 offer 完成前不记入发布集。`didPublished` 仍在 offer 完成时回调。
- 验收：开麦进房有 `[av] audio_prepare skip reason=mic_on`（若曾预热）或没有 `audio_prepare reuse`，然后 `[pub] wait type=audio reason=first_buffer`，`[pub] complete` 含 audio，随后 `join` 才返回。没有 `[pub] deferred reason=nothing_to_publish`。返回后 `enableCamera` 先于订阅出现 `[pub] begin` types 含 camera。订阅合并日志是 `[sub] merge`。

**1.8.11-5：** 关麦进房可以发布一条静音音轨；预加入页可以先把音频图建好，麦克风黄点不亮；摄像头发布的第一帧是关键帧。
- `RoomLocalOption.publishMicrophoneMuted`（默认 `false`）。`defaultStartMicrophone: false` 且这个字段为 `true`、本端有发布权、没有禁麦时，进房发布集包含 `.audio`，`isEnabled = false`，编码 `isActive = false`，硬件输入关闭。别人用 `receivePublished` 订阅，不要等 `audioEnable`。开麦把已发布的轨翻开并开始采集，不 `late_republish`、不发新 offer。麦已经开着再调 `enableMicrophone(true)` 是空操作。`publishMicrophoneMuted` 在麦意图为开时忽略。
- `localPartipant.prepareAudioGraph(for:)` 在 `join` 之前调用，传入同一次 `join` 要用的 option。只建会话和双工图，输入保持关闭。和进房选项一致时，进房不再重建这张图。这不是热采集：开麦仍会打开输入，黄点在那一刻亮。
- `RoomVideoCaptureConfig.keyFrameIntervalFrames` 默认 `0`（第一帧之后不额外插关键帧）。`localPartipant.requestKeyFrame()` 让每个正在编码的层下一帧出关键帧。simulcast 每一层各自的第一帧都是关键帧。
- 关麦现在会关掉硬件输入（黄点灭），音轨仍留在发布集里，不退订。
- 验收：关麦进房后 `[av] audio_rtp active=false`，`[av] io_input enabled=false`，`[pub] complete` 含 audio，没有 `[av] produced`。预热完成是 `[av] audio_prepare ready=true input=false`。开摄像头后 `[av] keyframe codec=… first=true`。
- 媒体服务须接受「已发布、音频位关、零 RTP」的音轨，不能因此打 2017。新订阅者要立刻看到画面，仍由服务端发 PLI。

**1.8.11-4：** 对端仍在发流、本机收不到包时，在原订阅上重拉。看门狗不再退订，也不再因此回调 `removeVideoTrack`，宫格上的轨保持绑定。重拉若换成了另一条收流轨，才会先移除再添加。三次重拉仍然没有包时，`roomError` 收到 `subscribeStreamFailure`，其中 `failures[].reason` 为 `.forwardingDropped`（对 `RoomSubscribeFailureReason` 做穷举 `switch` 需要补这个分支），然后才移除轨对象。`wantSub` 保留，应用可以再 `subscribe`。这不是对方关摄像头。验收：`heal_repull` 之后没有 `unsubscribe` / `removeVideoTrack`；`heal_repull_complete` 带 `sameReceiver=true`。次数用尽时先有 `reason=forwarding_dropped`，再有 `removeVideoTrack`。

**1.8.11-3：** 只听成员退订离会者轨道时，SFU 连接保持。退订把对应 m-line 收成 `inactive`（端口和编码保留，不 `stop`）。answer 无法应用时回滚本地 offer 并恢复原先方向，房间不因此整房重连。验收：退订失败日志是 `unsubscribe_rollback`，没有 `cause=ice_failed`，其他成员的订阅还在。

**1.8.11-2：** 丝滑路由切换与采集自愈。
- 新增 `RTCAudioRouteSwitching` 与 `RoomAudioCaptureConfig.routeSwitching`，默认 `.seamless`：`.standard` 下切换扬声器 / 听筒 / 蓝牙不再改会话 mode、不重启引擎，切换无断音。**行为变化**：`.standard` 下扬声器也使用 `voiceChat`（之前是 `videoChat` + `defaultToSpeaker`）。回退：入会前设 `RTCRoomConfig.config.audio.routeSwitching = .legacy`，即 1.8.11-1 行为，保留一个版本。
- `.standard` 下扬声器写入后 5 秒内被拉回同一蓝牙外设，自动补设一次；SDK 写入引起的系统通知归为 `.sdk`。
- `.systemCallUI` 下路由写入后不再重启引擎（CallKit 处于 `videoChat` 时写听筒除外）。
- 采集自愈：启动后无回调、开麦期间数字全零 5 秒，各重建一次音频图（限频）。
- 诊断日志：`engine_diag`、`engine_config_change`、`capture_probe`、`audio_gap`、`set_route_timing`、`route_write_restart`；`[stats] summary` 增加 `audio_in_level`、`bytes_sent`、`packets_sent`、`in_port`、`out_port`。`rtcStats` / `heartbeat` 回包不再以 fault 级别记 `unhandled_event`。
- 验收看日志：切换路由时出现 `route_write_restart decision=skip` 且没有 `engine_stop` / `build_graph`，`set_route_timing` 的 `set_category=0`，`audio_gap` 不出现或低于数百毫秒。
- 公开接口只新增上述两项，其他不变。

**1.8.11-1：** 1.8.10 的下一线起点，行为不变。

**1.8.10：** 1.8.10-7 的稳定发布，行为不变。

**1.8.10-7：** `.systemCallUI` 不再跟着免提改 mode。系统按钮只更新 `desired`，不 `setCategory`、不把扬声器 override 写回去、不为这次切换重建音频图。应用内 `setAudioRoute` 只改端口。进房仍继承 CallKit 当前路由。`.standard` 不变：外放 `videoChat`+`defaultToSpeaker`，听筒 `voiceChat`。验收：锁屏听筒/扬声器能来回切；接通后没有 SDK 为免提打出的 `setCategory` / `set_route`；`build_graph` 只有一次。

**1.8.10-6：** 锁屏视频接通后远端滋滋滋。1.8.10-4 为 CallKit 免提把 `.systemCallUI` 整通锁在 `voiceChat`，进房又按视频默认写 speaker，变成 1.8.9-6 禁过的 `voiceChat` + 扬声器。这一档外放仍用 `videoChat`（不要 `defaultToSpeaker`），听筒/外设用 `voiceChat`；进房继承 CallKit 当前路由，不再用 `defaultAuioSpeakerOn` 覆盖听筒。关免提后不要把会话从 `videoChat` 改回 `voiceChat`。验收：外放 `session_config mode=videoChat defaultToSpeaker=false`；听筒 `mode=voiceChat`；锁屏关免提后 `join_route inherit`，没有 SDK `set_route speaker`。

**1.8.10-5：** CallKit 锁屏视频接通后远端滋滋滋、听不清。系统免提关掉走的是 `reason=3`（`.categoryChange`）而不是 `reason=4`（`.override`），1.8.10-4 没采纳，意图停在扬声器，接通后又拨回 speaker。`.systemCallUI` 下内置听筒/扬声器在 reason 3/4/8 都采纳为用户选择（SDK 自己正在写的除外），采纳后不写路由、不重建音频图；进房继承锁屏上已选路由。`source == .systemCallUI` 时不要再 `setAudioRoute(desired)` 写回去。验收：关免提后出现 `adopt_route source=system_override route=receiver`，`desired` 跟着变成 receiver，接通后没有 SDK `set_route speaker`，没有听筒/扬声器来回切。

**1.8.10-4：** CallKit 系统通话界面免提按钮失效。新增 `RTCAudioSessionPolicy.systemCallUI`：会话全程 `playAndRecord + voiceChat`、不带 `defaultToSpeaker`，扬声器/听筒只走 `overrideOutputAudioPort`；系统免提的 `.override` 被采纳为意图，不写回。CallKit 接管前 SDK 不 `setActive`、不建音频图；请在 `didActivate` / `didDeactivate` 转发 `audioSessionDidActivate(_:)`，超时未到再调 `forceAudioSessionActivation()`。路由回调新增 `audioSessionRouteDidChange`（带来源 `.sdk` / `.systemCallUI` / `.device` / `.system`）。`.standard` 收尾不会关掉另一通已登记的 CallKit 会话；`quit(intent: .handoff)` 不会 `setActive(false)`。验收：整通电话没有 `session_config mode=videoChat` / `defaultToSpeaker=true`；点系统免提后出现 `adopt_route source=system_override`，没有 SDK 主动 `set_route`。

**1.8.9-9：** 把 1.8.10-1～1.8.10-3 合进 1.8.9-8：远端播放默认 unity、接通保持输出、闭麦只闸 `isEnabled`（不开麦重协商）、视频通话 `setAudioRoute(.builtInReceiver)` 能站住。验收与 1.8.10-3 相同。停在 1.8.9-8 的接入方升这一档，不要用 `from: "1.8.9-8"`（会解析到 1.8.10-3）。

**1.8.10-3：** 视频通话听筒切不过去、开闭麦慢。`enableMicrophone` 只闸 `isEnabled`，采集和已发布 mid 保留，开麦不再 `unpublish` + `publish` + 对端 `pullTrack` 重协商；听端 `close_track_kept` 后若远端音频轨还在就不 `subTrackReq`。会话模式跟路由意图走：扬声器用 `videoChat`+`defaultToSpeaker`，听筒用 `voiceChat` 且开摄像头不再隐含外放。`setAudioRoute(.builtInReceiver)` 在视频通话里能站住；入会 `defaultAuioSpeakerOn` 只写第一次路由。外设（HFP/有线/CarPlay）优先：显式听筒不抢正在用的配件。`microphoneIsEnable` / `cameraIsEnable` 立刻读刚写入的意图。验收：闭麦没有 `unpublish_audio`；开麦没有 `subTrackReq renegotiate=true`；听筒后没有 `session_config mode=videoChat`。1.8.10-2 的接通有声与 1.8.10-1 音量合同不变。

**1.8.10-2：** 视频 1v1 接通无声。房内图一旦建起来就保持 `isOutputEnabled`，`shouldPlay` 只闸 PCM，接通不再为开播放 `stop/start` 引擎；路由未变不刷图；回前台只对齐采集/播放，不走 `restartAudio`。验收：接通后没有 `engine_restart reason=playout_reenabled`，有远端声。音量合同与 1.8.10-1 相同。

**1.8.10-1：** 远端播放默认从 WebRTC gain `5`（5 倍，不是 50%）改为 **unity `1.0`**。`setRoomAudioVolume` / `RTCParticipant.volume` 按 **0…1** 解释（`1` = 原声；`(1, 2]` 显式微抬；`> 2` 含旧代码里的 `5` 丢弃并落到 1.0）。房间音量粘在后续挂轨上。接入方必须删掉 `setRoomAudioVolume(5)`。1:1 会比以前明显轻，用系统音量，不要把默认增益加回去。详见 [1.8.10-1 音量迁移](docs/MIGRATION-1.8.10-1.md)。验收日志：`[av] playback_gain applied gain=1.0`；若仍有 `playback_gain_legacy value=5` 说明还在传旧值。

**1.8.9-8：** 订阅与预览闭环。`subscribe` 成功后补发已有轨；换轨先 `removeVideoTrack`/`removeAudioTrack` 再 `add`。`subscribeStreamFailure` / `subscribeRetrying` / `trackNotPublished` 按轨带 `failures`（`code` / `attempts` / `lastRetry` / `reason`），只走 `roomError`；批量按单轨判定。重连后由 SDK 补订（`wantSub ∩ published − sfuSub`），接入方可删 `resubscribeEverything`。pull 成功后按 mid 从 transceiver 挂轨，缓冲到期不再留下「已订阅但黑屏」。`join` drain 后发 `didLoadParticipants`；同一 userId 再 joined 合并对象，不二次 `didJoin`。`startPreview` 未入会也可、不推流，返回 `Bool`（最多等 3s），以 `captureStateChanged(isCapturing:)` 为准。验收日志：`[sub] reconcile_attached`、`[capture] state_changed`、`[join] participants_loaded`。

**1.8.9-7：** 会议里只听的成员（本地没有可发布的轨）在远端关麦后仍能听完全程。远端 `close_track microphone` 只更新名册，不再退订、停播放或把 SFU 连接打成断开；同一条连接上再开麦会重新 `start_playout`。本地发布集为空时，ICE 重启不再发 `publish`（服务端会回 2016 `Empty rtc tracks!`），改为订阅侧重协商。验收：关麦后没有 `unsubscribe` / `engine_stop reason=idle` / `cause=ice_failed`；重连日志是 `ice_restart subscribe_only`，没有 `event=publish code=2016`。

**1.8.9-6：** 会议外放双向无声。扬声器或开摄像头时会话用 `videoChat`，不再固定 `voiceChat` 再把输出改到扬声器。声道为 0 时不把播放当成功；播放关掉再打开时重启音频引擎，避免输出回调丢了却不再装上。验收日志应出现 `session_config category=playAndRecord mode=videoChat`，以及 `start_playout channels=` 大于 0。

**1.8.9-5：** 会中换轨按 `trackId` 匹配 live sender（1.8.9-4 用 `isEqual` 对不上 WebRTC wrapper，日志 `senders=0`，对端听不到开关）。验收日志应出现 `senders>=1`。请不要使用 1.8.9-3 / 1.8.9-4。

**1.8.9-4：** 去掉 1.8.9-3 入会崩溃的 APM 注入。会中改 `RTCRoomConfig.config.audio.noiseSuppression`（或 `RTCEngine.setNoiseSuppression`）会重建共享音频 source 并换到现有 sender 上，`trackId` 不变；对端可能有短暂无声。`echoCancellation` / `autoGainControl` 仍是下次建轨生效。

**1.8.0 的变化：** 相对 1.7.9 公开接口是纯增量的，60 个新声明、零删除、零签名变更，全部属于新增的诊断与崩溃上报子系统。另有一个新的错误枚举 case `ConnectError.screenShareGroupUnavailable(String)` —— 如果你对 `ConnectError` 做了没有 `default` 的穷举 `switch`，需要补一个分支。

- **[1.8.10-1 音量](docs/MIGRATION-1.8.10-1.md)** —— `setRoomAudioVolume` / `volume` 改为 0…1（`1` = 原声）。旧代码里的 `5` 会被丢弃。
- **[升级指南](docs/MIGRATION-1.8.0.md)** —— 按起点版本分两条路。**从 1.7.4 及以后升级没有破坏性变更**；从 1.7.3 或更早升级则有 4 处编译期破坏（`RTCConfig` 删除、信令地址改由 `RTCEngine` 持有等），那些变更实际随 1.7.4 发布。

每次发布随包提供 `build-manifest.json`，记录版本、构建号、commit、构建时间、工具链版本与链接形态，用于把线上问题对回具体构建。

```json
{ "module": "QuickVO", "version": "1.8.0", "commit": "d8a3bab…", "treeClean": true, … }
```

> 1.7.x 期间 `MARKETING_VERSION` 一直停在 `1.0`，那段时间发出的每一份 manifest 都写着一个从未发布过的版本号。1.8.0 起该字段与发行仓的 git tag 保持一致。

架构分析、DataChannel 流程等设计文档保留在 SDK 源码仓库，未随发布包分发，需要时向 SDK 团队索取。

---

## License

Copyright © QuickVO. All rights reserved.
