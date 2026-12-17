# 白板接入（1.8.19-2）

一场会议只有一块白板。房间信令决定这块板在不在；画布是 `RTCWhiteboardView`。手指画在这个视图上，工具按钮由接入方自己做，调用视图上的方法。

画布页和协作地址都由接入方在 `join` 之前交给引擎。SDK 不内置页面域名，也不从信令地址推导。当前画布页是 `https://quick-draw-board.putplay.cc`。

## 1. 配置协作地址

和信令地址同一条路径。必须在这次 `join` 之前配好。`nil` 不会清掉已经配上的值。地址必须是带 host 的绝对 URL，scheme 只能是 `ws`、`wss`、`http`、`https`。

```swift
RTCEngine.create(
    appId,
    socketURL: signaling,
    whiteboardURL: collaboration,
    whiteboardPageURL: URL(string: "https://quick-draw-board.putplay.cc")
)

// 地址晚到时：
RTCEngine.engine.configure(whiteboardURL: collaboration, whiteboardPageURL: page)
```

`whiteboardURL` 传会议信令地址，例如 `wss://sdk.uatplay.cc/websocket`。画布只取协议和主机，自己连接 `wss://{host}/websocket/whiteboard`。不要先拼成白板路径。

`join` 把当时的两份地址抄进 `room.whiteboardURL` 和 `room.whiteboardPageURL`，这场会不再变。进房之后再 `configure`，要下一场 `join` 才生效。没配时房间仍能进入，对应字符串为空，这时 `attach` 会失败。

## 2. 房间里的一块板

板号由接入方生成，创建时传入。一个房间不能有第二块板。

```swift
if room.whiteboardId.isEmpty {
    try await room.createWhiteboard(id)
    // 成功返回时 room.whiteboardId 已经是这个 id。不要再 join。
} else {
    try await room.joinWhiteboard(room.whiteboardId)
}
```

| 方法 | 行为 |
| --- | --- |
| `createWhiteboard(id)` | 没有板时创建。同一个 id 再调一次直接成功。已经有另一块板时抛 `ConnectError.whiteboardAlreadyExists`，不发请求。 |
| `joinWhiteboard(id)` | `id` 必须等于 `room.whiteboardId`，否则抛 `ConnectError.whiteboardUnavailable`。 |
| `quitWhiteboard(id)` | 自己离开，板还在。没有板时直接成功。 |
| `destroyWhiteboard(id)` | 拆掉这块板。没有板时直接成功。 |

`whiteboardStateChanged(_:_:)` 只在板号真正变化时回调，可能不在主线程。空字符串表示板没了。退房拆资源不会走这个回调，看 `didClose`。

对 `ConnectError` 做穷举 `switch` 时，补上 `whiteboardAlreadyExists` 和 `whiteboardUnavailable`。

## 3. 打开画布

一个房间同时只有一个 `RTCWhiteboardView`。全屏时把这一个视图挪到新的控制器上，不要再 `attach`。

```swift
let board = RTCWhiteboardView()
board.delegate = self
container.addSubview(board)
// 约束铺满你留给画布的区域。工具条放在这个视图外面。

try await board.attach(to: room, nickname: name, sdkToken: token, canWrite: true, role: .writer)
```

`attach` 使用 `room.whiteboardId`、`room.whiteboardURL`、引擎里的 `appId` 和本端用户 id。昵称、SDK JWT、`role`、能不能画由接入方传入。

`role` 是中继角色：`.writer` 或 `.viewer`。观众不能画，`canWrite` 对观众无效。写手和观众互换调用 `setRole(_:canWrite:)`，它会重新进房。`setWriteEnabled` 只关本机下笔，不改变角色，也不能把观众变成写手。角色不从 token 推断；token 仍可传入，空字符串会被省略。

画布挂载完成后推送 `boardReady`，SDK 以此进入协作连接。没收到时才轮询 `isBoardReady`。

遮罩会盖到协作连接成功。`whiteboardDidBecomeReady` 之后才能切工具。加载失败时视图上有 Reload，也可以再调 `reload()`。`reload` 不会重新 `create` 或 `join`。

自己离开：`quitWhiteboard`，然后 `detach()`。别人拆板或房间结束时，视图会自己卸掉并回调 `whiteboardDidEnd`。

## 4. 自定义按钮

按钮只切换功能。线是用户在 `RTCWhiteboardView` 上画出来的，笔画不经过房间信令。

在 `whiteboardDidBecomeReady` 之后调用：

```swift
try await board.setTool(.pen)
try await board.setPen(color: "#1677ff", width: 4)

try await board.setTool(.line)
try await board.setDrawOptions(for: .line, fields: [
    "stroke": .string("#1677ff"),
    "strokeWidth": .number(4)
])

try await board.undo()
try await board.clear()          // 确认框自己做，这里不再弹
try await board.zoomIn()
try await board.insertImage(image)
```

| 按钮 | 调用 |
| --- | --- |
| 选择 / 平移 | `setTool(.select)` / `setTool(.move)` |
| 自由画笔 | `setTool(.pen)`，颜色和线宽用 `setPen(color:width:)` |
| 直线 | `setTool(.line)`，颜色和线宽用 `stroke` / `strokeWidth` |
| 箭头 | `setTool(.arrow)` |
| 矩形 / 菱形 / 圆 | `setTool(.rect)` / `.rhombus` / `.circle` |
| 文字 | `setTool(.text)` |
| 橡皮 | `setTool(.eraser)` |
| 撤销 / 重做 / 清空 | `undo()` / `redo()` / `clear()` |
| 是否还能撤销 | `canUndo()` / `canRedo()` / `canClear()`，需要时再拉，SDK 不轮询 |
| 缩放 | `zoomIn()` / `zoomOut()` / `setZoom(_:)` / `resetViewport()` |
| 相册图片 | 先选出 `UIImage`，再 `insertImage(_:)`。长边压到 1600，JPEG 0.8，压完超过 1.5MB 会抛 `RTCWhiteboardError.imageTooLarge` |

`setTool` 成功后，以及写权限变化时，会回调：

```swift
func whiteboard(_ board: RTCWhiteboardView, writeEnabled: Bool, tool: RTCWhiteboardTool)
```

只读时画布会自己改成 `.move`。按钮高亮以这次回调为准。`canWrite: false` 时绘制、撤销、清空会被画布拒绝，平移和查看仍然可用。

`setDrawOptions` 没写到的字段保持原样。常用字段：

| 工具 | 字段 |
| --- | --- |
| `pen` | `color`，`width` |
| `line` | `stroke`，`strokeWidth`，`opacity`，`strokeDashArrayStr` |
| `rect` / `rhombus` | `stroke`，`fill`，`strokeWidth`，`cornerRadius`，`opacity` |
| `circle` | `stroke`，`fill`，`strokeWidth`，`opacity` |
| `arrow` | `stroke`，`fill`，`strokeWidth`，`opacity` |
| `text` | `fill`，`fontSize`，`fontFamily`，`textAlign` |

## 5. 连接、token、成员

```swift
func whiteboard(_ board: RTCWhiteboardView, connectionDidChange connection: RTCWhiteboardConnection)
func whiteboard(_ board: RTCWhiteboardView, membersDidChange members: [RTCWhiteboardMember])
func whiteboardTokenWillExpire(_ board: RTCWhiteboardView)
func whiteboard(_ board: RTCWhiteboardView, tokenUpdateSucceeded: Bool, description: String?)
```

`RTCWhiteboardConnection.closedByServer` 表示服务端主动关掉协作连接（关闭码 4101–4105，例如 token 过期）。SDK 不会自动重连。换好 JWT 后调用 `updateToken(_:)`，用户确认后再 `reconnect()`。

`whiteboardTokenWillExpire` 没有剩余秒数。换成新的 SDK JWT 后调用 `updateToken(_:)`，结果看 `tokenUpdateSucceeded`。

`members` 不含本机，字段是 `userId` 和 `nickname`。

网页自带的工具条、绘制参数、左下角操作栏和右下角用户栏会在连接时关掉。协作重连成功后会再关一次。
