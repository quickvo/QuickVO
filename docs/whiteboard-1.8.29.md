# 已作废：房间白板适配（1.8.29）

**以 [whiteboard-1.8.30.md](whiteboard-1.8.30.md) 为准。** 本文仅保留历史。

# QuickVO iOS 房间白板适配（1.8.29）

适用版本：`1.8.29`

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", from: "1.8.29")
```

本文说明 1.8.29 相对 1.8.28 的白板接入变化。画布工具、权限和插图仍以 [whiteboard.md](whiteboard.md) 为准。

**1.8.28 在 `createWhiteboard` 期间若收到空的房间板状态，会把本地 `room.whiteboardId` 清掉，创建者无法 `attach`。请升到 1.8.29。**

## 1. 宿主必须改

1. 升到 `1.8.29`。
2. 创建白板以 RTC `createWhiteboard` 成功返回为准，不要只等业务 HTTP create。
3. `createWhiteboard` 成功后直接读 `room.whiteboardId` 并 `attach`。创建者不要再调 `joinWhiteboard`。
4. 创建期间如果仍看到空的 `whiteboardStateChanged`，忽略。不要因此销毁白板。
5. 只有非空 id 变成空串，才按关板处理。
6. JWT 的 `room_id` 必须等于 RTC 板 id。
7. 需要在画布就绪前显示创建者时，读 `room.whiteboardOwner`。为空则继续等画布 `creatorUserId`。

其他人仍等非空 `whiteboardStateChanged`，再 `joinWhiteboard` 和 `attach`。

## 2. 创建

```swift
try await room.createWhiteboard(rtcRoomId)
guard room.whiteboardId == rtcRoomId else { return }
try await board.attach(
    to: room,
    nickname: name,
    sdkToken: whiteboardJWT,
    canWrite: true
)
```

`createWhiteboard` 成功返回后：

- `room.whiteboardId == rtcRoomId`
- 创建者会收到一次非空 `whiteboardStateChanged`
- `room.whiteboardOwner` 在本机创建成功后等于本机 `userId`；若随后 notify 带来 owner，以 notify 为准

业务 HTTP create 可以和 RTC 创建并列，但不能代替 SDK 本地 id。HTTP 200 时，如果 RTC 创建还没返回，`room.whiteboardId` 仍可能为空。

## 3. 空回调

| 时机 | 宿主怎么处理 |
|---|---|
| `createWhiteboard` 尚未返回 | 忽略空的 `whiteboardStateChanged` |
| `createWhiteboard` 已成功，本地 id 已是板 id | 忽略空回调。1.8.29 不会再把本地 id 清掉 |
| 板已经打开之后，id 从非空变成 `""` | 关板。关闭画布，或重新开板后再 `attach` |
| 房间结束 | 看 `didClose`，不要等白板空回调 |

不要因为创建中的空回调就销毁白板。

## 4. 创建者

```swift
let owner = room.whiteboardOwner
let canvasCreator = board.creatorUserId
```

| 属性 | 含义 |
|---|---|
| `room.whiteboardOwner` | 房间层创建者。没有板时为空。旧服务端不带该字段时也可能为空，表示未知 |
| `board.creatorUserId` | 画布层创建者。`whiteboardDidBecomeReady` 时可能还没到，继续等 `relayStateDidChange` |

不要把空的 `room.whiteboardOwner` 显示成“没有创建者”。

## 5. 怎么确认接到了 1.8.29

- 创建者调用 `createWhiteboard(rtcRoomId)` 成功后，`room.whiteboardId == rtcRoomId`
- 创建者可以立刻 `attach`，不必再 `joinWhiteboard`
- 创建成功后创建者收到非空 `whiteboardStateChanged`
- 真正关板后，其他人收到 `whiteboardStateChanged(room, "")`，且 `room.whiteboardOwner` 为空
- 其他人仍等非空回调后再 `joinWhiteboard`

`from: "1.8.28"` 会升到这一版。已经 exact 锁定 `1.8.28` 的工程要改到 `1.8.29`。
