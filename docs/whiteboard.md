# QuickVO iOS 白板接入

适用版本：`1.8.29`

```swift
.package(url: "https://github.com/quickvo/QuickVO.git", from: "1.8.29")
```

白板分两层。会议信令负责房间里有没有板；`RTCWhiteboardView` 负责画布。笔画、光标、跟手过程都在白板页里完成，宿主不用转发。

宿主和画布之间统一用布尔值表示编辑权限：`true` 可编辑，`false` 只看。不要再向画布传 `role`。

## 1. 接入前配置

`join` 之前配好地址。SDK 不内置白板域名，也不会从会议 `socketURL` 推导白板地址。改别人权限时，HTTP 地址由 SDK 从本场已经配好的 `whiteboardURL` 取主机名，把 `wss` 换成 `https`，不用再配一套。

```swift
RTCEngine.create(
    appId, // 必须是该信令环境已开通白板的应用
    socketURL: URL(string: "wss://sdk.uatplay.cc/websocket"),
    whiteboardURL: URL(string: "wss://sdk.uatplay.cc/websocket"),
    whiteboardPageURL: URL(string: "https://quick-draw-board.uatplay.cc")
)
```

示例里的地址换成你们当前环境动态拿到的白板地址。页面地址以该环境实际下发的为准。

| 配置 | 含义 |
|---|---|
| `socketURL` | 会议信令 |
| `whiteboardURL` | 传给白板页的 `ws`。页面只取协议和主机，实际连接 `wss://{host}/websocket/whiteboard` |
| `whiteboardPageURL` | 白板页地址 |

`appId` 未开通白板时，连接会被关闭，码为 `4101`。`join` 之后再 `configure`，要等下一场 `join` 才生效。

## 2. 房间白板

一场会议一块板。`room.whiteboardId` 为空表示当前没有板。

```swift
// 创建者
try await room.createWhiteboard(boardId)
// 不要再调 joinWhiteboard

// 其他人：等到 whiteboardStateChanged 给出非空 id
try await room.joinWhiteboard(room.whiteboardId)

try await room.quitWhiteboard(room.whiteboardId)     // 只离开，不销毁
try await room.destroyWhiteboard(room.whiteboardId)  // 销毁房间层这块板
```

| 回调 / 属性 | 含义 |
|---|---|
| `room.whiteboardId` | 当前板 id，没有板时为 `""` |
| `room.whiteboardOwner` | 房间层创建者。没有板时为空。旧服务端不带该字段时也可能为空，表示未知 |
| `whiteboardStateChanged(room, whiteboardId)` | 开板或关板时回调。空串表示板被关掉。创建窗口内的空状态不是关板 |
| 房间结束 | 看 `didClose`。画布会收到 `whiteboardDidEnd` |

创建者在 `createWhiteboard` 成功后就可以 `attach`。其他人必须先 `joinWhiteboard`，且 id 必须等于 `room.whiteboardId`。创建接法见 [whiteboard-1.8.29.md](whiteboard-1.8.29.md)。

`destroyWhiteboard` 成功后，本机 `room.whiteboardId` 会变成 `""`，并回调 `whiteboardStateChanged(room, "")`。销毁后不必再调 `quitWhiteboard`。主持人用同一个会议号重新开板时，即使 id 和上次相同，也会再次回调非空 id。其他人要重新 `joinWhiteboard` 再 `attach`。

白板 JWT 里的 `room_id` 必须等于这块板的 id，也必须等于进房时传给画布的板 id。板 id 和会议号不同时，发票用板 id，不用会议号。

会议里关板要让全员都退出时，创建者按这个顺序：

```swift
let result = try await board.destroyCollaboration()
guard result.success else { return }
try await room.destroyWhiteboard(room.whiteboardId)
```

先销毁中继上的板，其他人会收到 `whiteboardDidDestroy` 和关闭码 `4108`。再销毁房间信令上的板，其他人会收到 `whiteboardStateChanged(room, "")`。不要先调 `room.destroyWhiteboard`，否则本机画布会被拆掉，画布销毁就调不成了。

只让本机离开画布、别人继续用这块板时，不要走上面的销毁流程。见第 10 节 `leaveCollaboration()`。

## 3. 打开画布

同一房间只保留一块 `RTCWhiteboardView`。全屏时移动这块视图，不要再创建第二块。

```swift
let board = RTCWhiteboardView()
board.delegate = self
view.addSubview(board)

try await board.attach(
    to: room,
    nickname: "Alice",
    sdkToken: whiteboardJWT,
    canWrite: true
)
```

`sdkToken` 必须是白板 JWT，不能为空，也不能拿会议 token 代替。空 token 时 `attach` 立即失败。JWT 需包含 `app_id`、`room_id`、`user_id`，其中 `room_id` 等于板 id。

`attach` 仍接受 `role` 参数，用来兼容旧调用。SDK 不会把 `role` 传给白板页。`canWrite` 只决定收到中继状态前的初始编辑权限。`attach` 在 `room.whiteboardOwner` 是本机，或 owner 未知且本机场次创建过这块板时，会带上 `creatorUserId`。创建者默认可编辑，之后加入的人默认只看。后进房的人即使传 `canWrite: true`，连上后仍只能观看，直到自己调 `setWriteEnabled(true)`，或被业务后台授权。

`boardState` 到达前，`board.canWrite` 是 `false`，`board.role` 是 `.viewer`，界面先按只读显示。

`attach` 成功后回调 `whiteboardDidBecomeReady`。这时画布已连上，但白板创建者和本机编辑权限可能还没到，继续等 `relayStateDidChange` 和 `writeEnabled`。SDK 默认隐藏白板页自带的六项 UI，宿主用自己的按钮操作画布。

```swift
try await board.setHostChromeVisible(false)
try await board.setHostChromeVisible(
    RTCWhiteboardChrome(
        primaryToolbar: false,
        drawParamsChrome: false,
        canvasOperationBar: false,
        userStatusBar: false,
        selectionFloatBar: false,
        followChrome: false
    )
)
let chrome = try await board.hostChromeVisible()
```

六项分别是：一级工具栏、绘制参数、左下角操作条、用户栏、选区浮动条、跟随横幅。

会中预览用缩略图，不要再挂第二块画布：

```swift
let image = try await board.snapshot()
```

离开画布调用 `board.detach()`。房间结束或板被关掉时，回调 `whiteboardDidEnd`。

## 4. 编辑权限

| `writeEnabled` | 效果 |
|---|---|
| `true` | 可画。光标和跟手过程只在可编辑成员之间同步，由页面绘制 |
| `false` | 不可写。只接收已落笔结果 |

编辑权限由中继决定。不要再靠重新进房或重连切换可写 / 只读。切换权限不需要重新 `init` + `connect`。

```swift
let mine = try await board.setWriteEnabled(false)
let results = try await board.setRoles([
    RTCWhiteboardRoleChange(userId: "user-b", role: .writer)
])
let canWrite = try await board.writeEnabled()
```

`setWriteEnabled` 只改本机。它走白板页方法，经已连接的中继改编辑权限，不需要 HTTP。返回 `RTCWhiteboardWriteUpdate`，里面有 `success`、`writeEnabled`、`desc`。`success == false` 时权限不变。必须已经连上中继。同一时间只允许一次改权限。接口本身不校验谁能开启编辑：任何在线成员都能给自己开启，创建者也能关闭自己的编辑权限。入口给谁，由业务界面决定。

`setRole` 仍可用，内部转到 `setWriteEnabled`：`.writer` 对应 `true`，`.viewer` 对应 `false`。新代码请直接用 `setWriteEnabled`。

`setRoles` 用来改别人、批量改，或给还没进房的人预设权限。只改自己时，SDK 会转给 `setWriteEnabled`。改别人时走网关 HTTP，成功后立刻返回，不等画布事件。返回值里每项有 `userId`、`role`、`onBoard`。网关仍用 `w` / `v`：`.writer` 可写，`.viewer` 只看。`onBoard == false` 也算成功，表示对方当前不在白板上，下次连上后按新权限生效。

网关 HTTP 不校验调用者身份。只读成员也可以把别人改成可写，也可以把创建者改成只读。改权限入口给谁，由业务界面决定。可写人数没有上限。改别人时 SDK 使用当前白板 `sdkToken`。HTTP 200 且响应体 `code == 200` 才算成功。

本机能否绘制看 `writeEnabled()` / `board.canWrite`。画布已经由白板页按中继确认的编辑权限锁住，宿主不要再按 `role` 锁一遍画布。

```swift
func whiteboard(_ board: RTCWhiteboardView, writeEnabled: Bool, tool: RTCWhiteboardTool)
func whiteboard(_ board: RTCWhiteboardView, relayStateDidChange state: RTCWhiteboardRelayState)
```

`relayState.members` 带 `writeEnabled`。旧字段 `role` 仍会按同样含义填上，方便过渡。`members()` 仍是在线名单，不含编辑权限。别人进房时不会重推 `boardState`，成员进出看 `membersDidChange`。新人默认只看。要让自己可写，调 `setWriteEnabled(true)`；要让别人可写，调 `setRoles` 或由业务后台授权。

只读时除平移外会被切回平移，并禁止绘制、删除、撤销、重做、清空和改对象。

从 `1.8.22` 升级到 `1.8.23` 时，白板宿主 API 不变。SDK 发给白板页的请求 `id` 改为字符串 `qv-ios-N`，宿主不用改调用。从 `1.8.23` 升级到 `1.8.24` 时，白板宿主 API 不变。

从 `1.8.21` 升级时：

- 编辑权限改成布尔值 `writeEnabled`。`relayState.members` 读 `writeEnabled`，不要再依赖 `role`
- `setWriteEnabled` 改为经中继改本机编辑权限，返回 `RTCWhiteboardWriteUpdate`。它不再只是本机落笔开关
- `setRole` 仍可用，内部转到 `setWriteEnabled`
- `attach` 不再向白板页传 `role`
- 新增 `leaveCollaboration()`、`resumeCollaboration()`、`board.leftCollaboration`
- 画布背景可设为透明。`RTCWhiteboardView` 和内部 WebView 已改为透明底

## 5. 工具

```swift
try await board.setTool(.pen)
let tool = try await board.currentTool()
let remembered = try await board.rememberedTool()
try await board.setTemporaryTool(.select)
try await board.rollbackTool()
```

可用工具：`select`、`move`、`rect`、`rhombus`、`circle`、`arrow`、`line`、`pen`、`text`、`eraser`。

插图不是工具。不要把插图当成 `setTool` 的参数。

## 6. 绘制参数

```swift
let options = try await board.drawOptions()
try await board.setPen(color: "#ff0000", width: 4)
try await board.setDrawOptions(for: .rect, fields: [
    "stroke": .string("#111111"),
    "fill": .string("#ffffff"),
    "strokeWidth": .number(2),
    "opacity": .number(1)
])
```

只传要改的字段。

| 工具 | 字段 |
|---|---|
| 矩形 / 菱形 / 圆 | `stroke`、`fill`、`strokeWidth`、`opacity`、`strokeDashArrayStr`、`cornerRadius` |
| 线 | `stroke`、`strokeWidth`、`opacity`、`strokeDashArrayStr` |
| 笔 | `color`、`width`、`decimate`、`liveFps` |
| 箭头 | `fill`、`stroke`、`strokeWidth`、`opacity`、`headLengthRatio`、`headMaxPx`、`shaftHalfPx`、`headFlareRatio` |
| 文字 | `fontFamily`、`fontSize`、`fill`、`backgroundColor`、`fontWeight`、`fontStyle`、`underline`、`linethrough`、`textAlign` |
| 图片插入样式 | `setImageOptions`：`borderStroke`、`borderStrokeWidth`、`previewStroke`、`previewFill` |

`strokeDashArrayStr` 为空是实线，`"8 4"` 是虚线。`textAlign` 为 `left` / `center` / `right`。`fontStyle` 为 `normal` / `italic`。文字 `backgroundColor` 传空串表示无底色。

橡皮只切工具。当前版本没有橡皮粗细，也没有笔透明度。

## 7. 选区、翻转、换图、删除

选中变化、拖动、缩放、旋转后，页面会推选区，不要轮询。

```swift
func whiteboard(_ board: RTCWhiteboardView, selectionDidChange snapshot: RTCWhiteboardSelection)

let snapshot = try await board.selectionSnapshot()
try await board.patchSelection(["flipX": .bool(true)])
try await board.patchSelection(["flipY": .bool(true)])
try await board.patchSelection([
    "fontSize": .number(24),
    "fill": .string("#111111")
])
```

`fill` 是内部颜色，`stroke` 是边框。选中图形后改颜色，若 `display.allowsFill` 为 `true`，应改 `fill`。

- `kind == .none`：隐藏属性面板和浮动按钮
- 单选一张图片：可换图，也可开关外框
- 翻转对多选也可做
- 多选时 `display` 为空，多选信息在 `multi`
- 改几何用 `display` 的场景坐标
- 把按钮叠在选区旁边，用 `viewportBounds` 和 `canvasClientRect`
- 外框按钮高亮读 `display.imageFrame`。非图片时为 `false`

```swift
try await board.replaceImage(image) // 仅当前单选且对象是图片，会压成 JPEG
try await board.replaceImage(dataURL: pngOrSvgDataURL) // 保留 PNG / SVG
try await board.patchSelection(["imageFrame": .bool(true)])
try await board.patchSelection(["imageFrame": .bool(!(snapshot.display?.imageFrame ?? false))])
try await board.deleteSelection()   // 单选、多选都可以删
try await board.copySelection()
try await board.pasteSelection()
```

换图会保留位置、宽高、旋转、翻转、透明度、描边和外框。未选中、多选、选中的不是图片、上一次换图还没完成、或解码期间图片被删时失败。

`deleteSelection` 成功返回 `true`。没有选区、只读或对象不可删时返回 `false`。删除会进入撤销栈，并同步到房间。

也可不自绘浮动条：把 `selectionFloatBar` 留为 `true`，页面自带翻转、层级和删除；单选图片时还有替换和外框。

## 8. 插图、撤销、缩放

```swift
try await board.insertImage(image) // 压成 JPEG，长边 1600，超过 1.5MB 拒绝
try await board.insertImage(dataURL: pngOrSvgDataURL) // 保留 PNG / SVG
try board.openImagePickerAndInsert()
try await board.undo()
try await board.redo()
try await board.clear()
try await board.zoomIn()
try await board.zoomOut()
try await board.resetViewport()
try await board.setZoom(1.25)
let zoom = try await board.zoom()

let canUndo = try await board.canUndo()
let canRedo = try await board.canRedo()
let canClear = try await board.canClear()
```

`insertImage` 把图片插到当前视口中心。`insertImage(_:)` 会压成 JPEG。要保留 PNG、SVG 或已经编码好的内容，用 `insertImage(dataURL:)`，参数必须是 `data:image/...`。`openImagePickerAndInsert` 弹出系统选图并插入视口中心，必须在按钮点击的同步调用里直接调，不要丢进稍后才执行的异步任务，否则 iOS WebView 可能弹不出选图。跨域或宿主自己选图时，继续用 `insertImage`。

`clear()` 不弹确认框，清之前先看 `canClear()`。

```swift
func whiteboard(_ board: RTCWhiteboardView, zoomDidChange zoom: Double)
func whiteboard(_ board: RTCWhiteboardView, undoRedoDidChange state: RTCWhiteboardUndoRedo)
```

## 9. 画布外观

```swift
try await board.setBackgroundColor("#ffffff")
try await board.setBackgroundColor("transparent") // 透明，也可传 ""
try await board.setBackgroundColor("rgba(255, 255, 255, 0.5)")
try await board.setGridVisible(true)
try await board.setSelectionColor("#4c8dff")
try await board.setSelectionBorderColor("#4c8dff")
try await board.setImageSmoothingEnabled(true)
try await board.setTargetFindTolerance(8)
try await board.setRetinaScalingEnabled(true)
try await board.setPreserveObjectStacking(true)
```

对应都有 getter。文字底色 `backgroundColor` 和画布背景色不是同一个设置。

`setCanvasBackgroundColor` 在 SDK 里对应 `setBackgroundColor`。传 `transparent` 或空串后，白板页去掉自身底色，透出宿主页面。半透明颜色也会透出宿主页面。`RTCWhiteboardView` 在每次重新加载画布页后，会先把背景设为 `#ffffff`，并打开点状网格。宿主仍可在 `whiteboardDidBecomeReady` 之后改背景或关掉网格。SDK 已把 `RTCWhiteboardView` 和内部 WebView 设为透明，宿主把这块视图叠在自己的背景上即可。加载中的遮罩仍是不透明白色，避免闪一下。

## 10. 连接状态、离开协作和销毁

| 界面 | SDK 状态 |
|---|---|
| 已连接 | `.ready` |
| 连接中 / 不稳定 | `.connecting`，或 `.disconnected(reconnecting: true, attempt:)` |
| 已断开 | `.disconnected(reconnecting: false, attempt:)`，或 `.closedByServer` |
| 本机已离开协作 | `.idle`，且 `board.leftCollaboration == true` |

也可主动读取：

```swift
let state = try await board.serviceState()
```

服务端主动关闭时不会自动重连：

| code | 含义 | 处理 |
|---|---|---|
| 4101 | 白板未开通，或 appId 未开通白板 | 检查 appId 和环境 |
| 4102 / 4103 | 进房参数异常 | 检查板 id、userId、appId、ws |
| 4104 | token 过期 | 换票后 `updateToken`，再 `reconnect()` |
| 4105 | token 无效 | 同上 |
| 4108 | 白板已被创建者销毁 | 不要 `reconnect()`。关闭画布，或重新开板后再 `attach` |

普通断线由页面自动重连，宿主不要重复调 `reconnect()`。加载失败可调 `board.reload()`。`4108` 之后不要自动重载，再连会开出一块新白板。

任何成员都可以只让本机离开协作，别人和白板本身不受影响：

```swift
try await board.leaveCollaboration()
try await board.resumeCollaboration() // 重新进房，不重载 HTML
try await board.reload()              // 重载页面后再连
```

`leaveCollaboration()` 之后：

- 本机与中继断开，停止自动重连
- 成员、创建者、跟随、最新编辑被清空
- 本地画布内容保留。之后的编辑只在本地生效，不会同步给其他人
- `board.leftCollaboration` 变为 `true`，连接状态变为 `.idle`
- 不会调用 `room.quitWhiteboard`，也不会销毁这块板

未进房时调用没有副作用。离开后不要调 `reconnect()`，应调 `resumeCollaboration()` 或 `reload()`。`leaveCollaboration()` 也不等于 `detach()`：画布还在，只是不再协作。

只有白板创建者能销毁中继上的板：

```swift
let result = try await board.destroyCollaboration()
func whiteboardDidDestroy(_ board: RTCWhiteboardView)
```

非创建者调用时 `success == false`，连接保持。销毁成功后，所有人都会收到 `whiteboardDidDestroy`，连接以 `4108` 关闭。本地画布笔迹不会自动清掉。SDK 会清掉创建者、成员权限、跟随和最新编辑，并禁止 `reconnect()`。宿主收到后自行关闭白板，或重新开板后再 `attach` / `reload()`。

`destroyCollaboration()` 不会调用 `room.destroyWhiteboard`。会议里要让房间也变成没有板，还要再调房间销毁。

## 11. Token

会议 token 和白板 token 是两条线。`RTCRoom.updateToken` 不会刷新白板连接。

`attach` 必须传入白板 JWT。JWT 需包含 `app_id`、`room_id`、`user_id`。`room_id` 必须等于板 id。向业务后台取票，不要传空串。改别人权限时也用这张白板 JWT，不需要管理票，客户端也不需要 `app_secret`。改自己权限不走 HTTP。

1. `attach` 传入白板 JWT
2. 收到 `whiteboardTokenWillExpire` 后向业务后台换票
3. 调用 `board.updateToken(newToken)`
4. 用 `tokenUpdateSucceeded` 看结果
5. 若已经因 4104 / 4105 断开，换票后仍要 `reconnect()`

## 12. 成员和键盘

```swift
func whiteboard(_ board: RTCWhiteboardView, membersDidChange members: [RTCWhiteboardMember], totalCount: Int)
func whiteboard(_ board: RTCWhiteboardView, keyboard event: RTCWhiteboardKeyboardEvent)

let roster = try await board.members()
```

成员列表不含本机，也不带编辑权限。权限看 `relayState.members[].writeEnabled`。光标和名字由白板页绘制，宿主不用画。键盘事件给自定义快捷键用。跟随别人时，目标 `userId` 从这份成员列表取，也可以用最新操作里的 `userId`。

## 13. 白板创建者

白板创建者优先看 `room.whiteboardOwner`，画布就绪后再以 `board.creatorUserId` 为准。不要从会议创建者去猜。`attach` 在房间 owner 是本机，或 owner 未知且本机场次创建过这块板时，会带上本机 `userId` 作为 `creatorUserId`。加入别人已经建好的板时不带这个字段。空的 `room.whiteboardOwner` 表示未知，不表示没有创建者。会议创建者不等于白板创建者。中继仍可把创建者改成只读。只有创建者能 `destroyCollaboration()`。

`boardReady` 或 `whiteboardDidBecomeReady` 时，创建者可能还没到。`creatorUserId` 为空表示状态帧还没到，继续等，不要显示成“没有创建者”。

```swift
let creator = board.creatorUserId
let state = try await board.relayState()

func whiteboard(_ board: RTCWhiteboardView, relayStateDidChange state: RTCWhiteboardRelayState)
```

推荐先听 `relayStateDidChange`。漏听或晚进房时，再调一次 `relayState()`。不要轮询。

`state.members` 含本机，并带 `writeEnabled`，只是状态帧当时的快照。成员列表仍以 `members()` 为准。判断本机是不是创建者：`creatorUserId` 等于本机 userId。

`reload`、画布失败、离开协作、销毁或 `detach` 后清空。

## 14. 最新编辑

远端每来一次操作，页面就立刻推一次，包括画笔、对象、缩放和拖动画布。不要轮询。

```swift
let latest = board.latestOperation

func whiteboard(_ board: RTCWhiteboardView, latestOperationDidChange operation: RTCWhiteboardLatestOperation)
```

`userId`、`nickname` 是最新操作的人。`event` 是操作类型。`operations` 是当前这一条操作的原始内容。还没有人操作时，`userId` 为空。这个 `userId` 可以传给 `startFollow`。若最新操作的是本机，`startFollow` 会返回 `false`。若产品上的“最新编辑”不应包含纯拖动画布，宿主可忽略 `event == "viewport:sync"`。

`reload`、画布失败、离开协作、销毁或 `detach` 后清空。改编辑权限不再重连，板上内容还在。

## 15. 视角跟随

跟随的是对方当前看见的场景矩形，不是同一个缩放值。手机竖屏跟随电脑横屏时，本机会把对方整块可见区域装进自己的屏幕。

| | |
|---|---|
| 谁能被跟随 | 可编辑成员。只读成员可以跟随别人，不能被跟随 |
| 谁可以跟随 | 可编辑成员和只读成员 |
| 开始 | `startFollow(userId)`。返回 `false` 表示没有开始：目标是自己、不在房间里，或者当前只读 |
| 退出 | `stopFollow()`；或本机自己平移、滚轮缩放、双指捏合、点重置视图。切工具不会退出 |
| 对方离开 / 变成只读 | 自动退出，并回调跟随状态 |

```swift
let started = try await board.startFollow(userId)
try await board.stopFollow()
let state = try await board.followState()
let following = board.follow

func whiteboard(_ board: RTCWhiteboardView, followDidChange state: RTCWhiteboardFollowState)
```

未跟随时 `followingUserId`、`followingNickname` 都为空。开始、停止、被跟随者离开、本机自己平移或缩放，都会回调。不要轮询。

会议里 SDK 默认隐藏用户栏，页面左下角的「跟随 xxx」不会出现。宿主用自己的按钮调用上面的接口，并用 `followDidChange` 显示「正在跟随 xxx」和停止入口。跟随中任意工具下都可以双指缩放，手机上捏合就能退出。

换板、`reload`、画布失败、离开协作、销毁或 `detach` 后跟随结束。对方被改成只读后，页面会自动退出跟随。

## 16. 本版本不包含

- 笔透明度、橡皮粗细
- 三角、平行四边形、折线、曲线
- 客户端自绘光标
- 宿主侧单独的层级调整接口。需要层级时保留内置选区浮动条
