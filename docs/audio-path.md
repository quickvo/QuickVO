# QuickVO iOS 音频通路接入

适用版本：`1.8.29`

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", from: "1.8.29")
```

本文替换旧的路由自救、中断自救和 `audioRouteUnusable` 接法。从 **1.8.24** 起只按这一份合同接入。**1.8.24 开麦后会崩。1.8.25 进房后对端可能无声。1.8.26 在路由选择器选已连接的蓝牙设备后，可能把路由写回扬声器。请升到 1.8.29。** 宿主接法不变。音频通路与 **1.8.27** 相同。

---

## 1. 结论

SDK 进程内只有音频通路控制器写 session、写路由、开关采集、决定恢复。  
`setAudioRoute`、`enableSpeaker`、进房路由和中断恢复都只是它的门面。  
麦意图开着时，当前麦不能采，SDK 自己回到本机麦。宿主不再靠 `setAudioRoute` 救路由。  
`phase == .capturing` 只在干麦租约有效时成立。有回调但数字零、冻结或中途停采，不算活采集。  
设备侧无回调、数字零和首帧超时只上报，不再自行重建。

---

## 2. 宿主必须改

1. 实现 `audioPathDidChange(_:_:)`，用 `AudioPathState` 画麦状态和当前采集设备。
2. 删除 `audioRouteUnusable` 实现，以及回调里的自救 `setAudioRoute`。
3. 同时展示 `liveRoute` 和 `captureMicName`。
4. CallKit 继续转发 `audioSessionDidActivate`。
5. 中断回调里不关麦、不改路由、不 `setActive`。
6. 用户手选继续走 `setAudioRoute` / `enableSpeaker`。
7. `failed` 时改掉开麦成功 UI。
8. 通话中不要调用 `RoomAuidioTool.checkRecordAndPlay`。
9. 通话期间不要自己写 `AVAudioSession`。

`microphone=on` 只表示意图。只有 `phase == .capturing` 表示本端正在送出活采集。  
关麦后是 `listening`，不是失败。

---

## 3. 状态

| phase | 含义 | 宿主怎么画 |
| --- | --- | --- |
| `idle` | 不在通话 | 收起通话音频态 |
| `listening` | 在会里，输入关，播放可继续 | 麦关着，不是故障 |
| `capturing` | 当前麦租约有效 | 开麦成功，正在送活采集 |
| `recovering` | 在等格式、重建或换麦 | 开麦中，先不要画成功 |
| `interrupted` | 系统占着音频 | 系统占用，等恢复 |
| `failed` | 没权限、CallKit 不能改口、或本机麦不可用 | 开麦失败 |

| reason | 含义 |
| --- | --- |
| `none` | 无额外原因 |
| `waitingFormat` | 在等输入格式 |
| `waitingHFP` | 蓝牙麦还没上来 |
| `rebuilding` | 正在重建采集 |
| `fallingBack` | 正在回本机麦 |
| `permissionDenied` | 没有麦克风权限 |
| `callKitLocked` | CallKit 占着路由，SDK 改不了口 |
| `builtInMicUnavailable` | 本机麦不可用 |
| `sessionInactive` | session 还没激活 |
| `interrupted` | 系统中断 |

低电平只诊断，不自动切路由。用户没说话不是故障。

---

## 4. 请宿主怎么接

```swift
func audioPathDidChange(_ room: RTCRoom, _ state: AudioPathState) {
    // 主线程回调。用 state.phase 画麦，不要只看 microphone=on。
    micButtonOn = state.micIntent
    micLive = state.phase == .capturing
    routeLabel = state.liveRoute
    captureMicLabel = state.captureMicName
    if state.phase == .failed {
        showMicFailed(state.reason)
    }
}
```

用户手选：

```swift
_ = await room.localPartipant.setAudioRoute(output)
_ = await room.localPartipant.enableSpeaker(true)
```

CallKit：

```swift
await room.localPartipant.audioSessionDidActivate(true)   // didActivate
await room.localPartipant.audioSessionDidActivate(false)  // didDeactivate
```

中断：

```swift
func audioSessionInterrupt(_ room: RTCRoom, _ type: AVAudioSession.InterruptionType) {
    // 不要关麦，不要改路由，不要 setActive。
}
```

---

## 5. 仍可调用的旧名字

`setAudioRoute`、`enableSpeaker`、`availableAudioRoutes`、`currentAudioRoute`、`desiredAudioRoute`、`enableMicrophone` 仍可用。它们只是新控制器的门面。  
`desiredAudioRoute` 在路由落地后等于当前可采集的 live 输出。宿主不必为了保住选择器结果去调 `acceptSystemRoutePickerSelection()`。
`audioSessionRouteDidChange` 仍会上报路由变化；麦和采集设备以 `audioPathDidChange` 为准。

---

## 6. 不要再做

- 实现 `audioRouteUnusable`，或在回调里自行 `setAudioRoute` 救路由
- 用 `microphone=on` 或 `call_action` 当采集成功
- 中断回调里关麦、改路由、`setActive`、`restartAudio` 叠一层
- 通话中调用 `RoomAuidioTool.checkRecordAndPlay`
- 通话期间自己 `setCategory` / `setActive` / `overrideOutputAudioPort` / `setPreferredInput`

---

## 7. 怎么确认接到了 1.8.29

- 开麦后日志出现 `[av] audio_path phase=capturing`
- 开麦后进程不崩，`audio.device.que` 上没有 `EXC_BREAKPOINT`
- 对端能听到本端。采集还没出首帧时，日志可以先出现 `[pub] placeholder type=audio`，随后 `[pub] placeholder_to_live`
- 关麦后是 `phase=listening`，不是失败
- 蓝牙麦采不到时出现 `phase=recovering`，随后回到本机麦并再次 `capturing`
- 本机麦也不可用时是 `phase=failed reason=builtInMicUnavailable`
- `.standard` 下路由选择器选扬声器后，输出停在扬声器，不会立刻回到听筒
- 路由选择器选已连接且能采集的蓝牙设备后，live 停在该设备，`desiredAudioRoute` 也是该设备。日志出现 `[av] path_decision action=keep`
- 宿主工程里已无 `audioRouteUnusable`
