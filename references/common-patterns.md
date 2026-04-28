# 飞渡 DTS 常用实现模式

本文件只放常用骨架。具体字段、参数顺序和返回值必须以 `references/api/` 中的完整文档为准。

## 初始化

```html
<script src="lib/ac.min.js"></script>
<div id="player" style="width:800px;height:500px;"></div>
```

```javascript
let player;
let fdapi;

function onReady() {
  fdapi = player.getAPI();
  // 只有这里之后才能调用 fdapi.*
}

function onEvent(event) {
  console.log("DTS event:", event);
}

player = new DigitalTwinPlayer("192.168.1.27:8081", {
  domId: "player",
  apiOptions: {
    onReady,
    onLog: (message) => console.info(message),
    onEvent,
  },
  events: {
    onVideoLoaded: () => console.info("video loaded"),
    onConnClose: () => console.info("connection closed"),
  },
  keyEventTarget: "none",
});
```

## 异步调用

```javascript
// 推荐：async/await
const camera = await fdapi.camera.get();

// 兼容：Promise
fdapi.camera.get().then((result) => console.log(result));

// 兼容：回调
fdapi.camera.get((result) => {
  console.log(result);
});
```

## 批量更新

```javascript
fdapi.marker.updateBegin();
fdapi.marker.setText("m001", "新文本");
fdapi.marker.setCoordinate("m001", [491433.6, 2486907.5, 685.2]);
await fdapi.marker.updateEnd();
```

`updateBegin()` 通常只是开始标记，不需要 `await`；`updateEnd()` 才提交批量修改。

## 相机

```javascript
const camera = await fdapi.camera.get();
console.log(camera.camera); // [X, Y, Z, Pitch, Yaw, Roll]

await fdapi.camera.lookAt(
  [491433.6, 2486907.5, 0],
  300,
  [-30, 90, 0],
  2
);
```

如果涉及三种相机设置格式，读取 `api/tutorial-API_Camera.md` 后再实现。

## 标注

```javascript
await fdapi.marker.add({
  id: "marker-001",
  coordinate: [491433.6, 2486907.5, 30],
  text: "监测点",
  imagePath: "images/marker.png",
  imageSize: [32, 32],
  groupId: "sensors",
});

await fdapi.marker.showPopupWindow("marker-001");
```

新增复杂标注优先查 `api/Marker.md`；旧项目使用 `Tag` 时查 `api/Tag.md`。

## 事件

```javascript
function onEvent(event) {
  switch (event.eventtype || event.type) {
    case "LeftMouseButtonClick":
      console.log(event);
      break;
    default:
      console.log(event);
  }
}
```

事件字段在不同版本示例中可能有差异。处理事件前读取 `api/tutorial-API_Event.md` 和相关模块文档，不要硬编码未核对的字段。

## 坐标与颜色

- 坐标数组格式读取 `api/tutorial-API_Coordinates.md`。
- 颜色格式读取 `api/tutorial-API_Color.md`。
- 屏幕/世界/地理坐标转换读取 `api/Coord.md` 和 `api/DigitalTwinPlayer.md`。
