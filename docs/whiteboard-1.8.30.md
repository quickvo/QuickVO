# QuickVO iOS 房间白板适配（1.8.30）

适用版本：`1.8.30`

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", from: "1.8.30")
```

本文说明 1.8.30 相对 1.8.29 的白板接入变化。画布工具、权限和插图仍以 [whiteboard.md](whiteboard.md) 为准。

**1.8.30 删除了 `createWhiteboard` / `joinWhiteboard` / `quitWhiteboard` / `destroyWhiteboard`，也不再发送 `toggleWhiteboard`。房间板 id 只跟服务端。请升到 1.8.30，并改掉这四个调用。**

## 1. 宿主必须改

1. 升到 `1.8.30`。
2. 删掉对四个白板 RTC 方法的调用。旧调用无法编译。
3. 创建白板以业务 HTTP create 成功、并且 `room.whiteboardId` 变为非空为准。
4. 销毁白板以业务 `leave(destroy: true)` 成功、并且 `room.whiteboardId` 变为空串为准。
5. 本机离开画布只走业务 leave 和画布离开，不要再调 RTC quit。
6. JWT 的 `room_id` 必须等于 RTC 板 id。
7. 需要在画布就绪前显示创建者时，读 `room.whiteboardOwner`。为空则继续等画布 `creatorUserId`。

其他人仍等非空 `whiteboardStateChanged`，再 `attach`。

## 2. 创建

```swift
// 业务 HTTP create 成功后，等到房间板 id
guard !room.whiteboardId.isEmpty else { return }
try await board.attach(
    to: room,
    nickname: name,
    sdkToken: whiteboardJWT,
    canWrite: true
)
```

业务 create 成功后：

- 服务端写入房间 `whiteboardId`，并回调非空 `whiteboardStateChanged`
- `room.whiteboardOwner` 在服务端给出创建者时等于创建者 `userId`
- 创建者等到非空 id 后直接 `attach`

HTTP 200 时如果 notify 还没到，`room.whiteboardId` 仍可能暂时为空。这时继续等，不要 `attach`。

## 3. 销毁

```swift
let result = try await board.destroyCollaboration()
guard result.success else { return }
// 业务 leave(destroy: true) 成功后，等到 room.whiteboardId 为空
```

业务销毁成功后，包括操作者在内的全员都会收到 `whiteboardStateChanged(room, "")`。

## 4. 空回调

| 时机 | 宿主怎么处理 |
|---|---|
| 业务 create 已成功，房间板 id 仍为空 | 继续等。这是 notify 尚未到达，不是关板 |
| 板已经打开之后，id 从非空变成 `""` | 关板。关闭画布，或重新开板后再 `attach` |
| 房间结束 | 看 `didClose`，不要等白板空回调 |

## 5. 创建者

```swift
let owner = room.whiteboardOwner
let canvasCreator = board.creatorUserId
```

| 属性 | 含义 |
|---|---|
| `room.whiteboardOwner` | 房间层创建者。没有板时为空。旧服务端不带该字段时也可能为空，表示未知 |
| `board.creatorUserId` | 画布层创建者。`whiteboardDidBecomeReady` 时可能还没到，继续等 `relayStateDidChange` |

不要把空的 `room.whiteboardOwner` 显示成“没有创建者”。`attach` 只在房间 owner 是本机时带上 `creatorUserId`。

## 6. 怎么确认接到了 1.8.30

- 工程里已无 `createWhiteboard` / `joinWhiteboard` / `quitWhiteboard` / `destroyWhiteboard`
- 业务 create 成功后，创建者等到非空 `room.whiteboardId` 再 `attach`
- 业务 `leave(destroy: true)` 成功后，包括操作者在内的全员收到空回调
- 真正关板后 `room.whiteboardOwner` 为空
- 其他人仍等非空回调后再 `attach`

`from: "1.8.29"` 会升到这一版。已经 exact 锁定 `1.8.29` 的工程要改到 `1.8.30`。
