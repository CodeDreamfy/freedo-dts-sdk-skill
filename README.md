# 飞渡 DTS SDK Skill

`feidu-dts` 面向飞渡科技 DTS 数字孪生 SDK 二次开发，适合在编写或排查 `DigitalTwinPlayer`、`DigitalTwinAPI`、`fdapi` 相关代码时使用。

该 Skill 将 DTS 官方 HTML 文档转换为 Markdown 参考资料，并提供索引、常用代码模式和调用约束。使用时从 `references/api-index.md` 开始，按模块读取对应 API 文档。

## 适用场景

适用于以下任务：

- 初始化 `DigitalTwinPlayer`，连接云渲染实例。
- 使用 `fdapi` 或 `DigitalTwinAPI` 调用 DTS SDK。
- 控制相机飞行、定位、环绕、导览动画。
- 创建和管理 `Marker`、`Tag`、`Marker3D` 等标注。
- 绘制 `Polyline`、`Polygon`、`Polygon3D`、`ODLine` 等图形对象。
- 加载和控制 `TileLayer`、`Cesium3DTileset`、`GeoJSONLayer`、`ShapeFileLayer` 等图层。
- 操作 `CustomObject`、`Vehicle`、`Vehicle2` 等三维对象和运动对象。
- 使用热力图、水体、流场、天气、灯光等可视化能力。
- 处理 DTS 事件回调、坐标转换、颜色格式、外部资源路径和 Tick 回调。

## 目录结构

```text
feidu-dts/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── api-index.md
    ├── common-patterns.md
    └── api/
        ├── DigitalTwinAPI.md
        ├── DigitalTwinPlayer.md
        ├── Camera.md
        ├── Marker.md
        ├── Vehicle.md
        └── ...
```

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `SKILL.md` | Skill 的触发描述、工作流程和核心约束。 |
| `agents/openai.yaml` | Codex UI 中展示该 Skill 的元信息。 |
| `references/api-index.md` | 80 个 DTS Markdown 文档的导航索引。 |
| `references/common-patterns.md` | 初始化、异步调用、批量更新、相机、标注、事件等常用代码骨架。 |
| `references/api/*.md` | 从 DTS 原始 HTML 文档转换出的完整 API 文档。 |

## 调用方式

需要 DTS 开发辅助时，可以显式引用 Skill：

```text
使用 $feidu-dts，初始化一个飞渡 DTS SDK，并创建一个 Marker。
```

也可以描述更具体的实现目标：

```text
使用 $feidu-dts，实现车辆载具沿路径运动，并让 Marker 跟随车辆移动。
```

## 推荐流程

使用该 Skill 时，建议按以下顺序处理：

1. 先读取 `references/api-index.md`，定位相关模块。
2. 再读取目标模块完整文档，例如 `Marker.md`、`Vehicle.md`、`TileLayer.md`。
3. 涉及初始化、异步调用、事件、坐标、颜色等基础约定时，读取对应教程文档。
4. 编写代码前核对 API 访问路径、参数顺序、返回字段和异步方式。
5. 保持项目现有框架和生命周期，不强行改写已有结构。

## 常用文档定位

| 任务 | 推荐读取 |
| --- | --- |
| 初始化播放器 | `DigitalTwinPlayer.md`、`DigitalTwinAPI.md`、`tutorial-HelloWorld.md` |
| 异步调用 | `tutorial-API_AsyncCall.md` |
| 事件交互 | `tutorial-API_Event.md` |
| 坐标格式与转换 | `tutorial-API_Coordinates.md`、`Coord.md` |
| 颜色格式 | `tutorial-API_Color.md` |
| 相机控制 | `Camera.md`、`CameraTour.md`、`tutorial-API_Camera.md` |
| 标注 | `Marker.md`、`Marker3D.md`、`MarkerLayer.md`、`Tag.md` |
| 车辆载具 | `Vehicle.md`、`Vehicle2.md` |
| 图层 | `TileLayer.md`、`Cesium3DTileset.md`、`GeoJSONLayer.md`、`ShapeFileLayer.md` |
| 自定义对象 | `CustomObject.md`、`InfoTree.md` |
| 水体和流场 | `WaterMesh.md`、`WaterFlowField.md`、`DynamicWater.md`、`Fluid.md` |
| 天气和环境 | `Weather.md`、`Light.md`、`Settings.md` |

## 关键约束

- DTS API 调用必须在 `apiOptions.onReady` 之后执行。
- 初始化通常使用 `new DigitalTwinPlayer(host, options)`，再通过 `player.getAPI()` 获取 `fdapi`。
- 文档中的模块属性为小驼峰形式，例如 `fdapi.camera`、`fdapi.marker`、`fdapi.vehicle`。
- 多数接口支持回调、Promise 和 `async/await`，新代码优先使用 `async/await`。
- `updateBegin()` / 多个 setter / `updateEnd()` 是常见批量更新模式，其中 `updateBegin()` 通常不需要 `await`。
- 坐标、颜色、资源路径、BBox、事件字段必须以文档为准，不应凭经验补全。
- `Tag` 和 `CustomTag` 已停止更新或不推荐新项目使用时，优先考虑 `Marker`。

## 示例：车辆绑定 Marker

以下示例展示车辆与 Marker 的绑定方式：先创建车辆，再创建 Marker，最后用 `marker.setAttachCustomObject()` 让 Marker 跟随车辆。

```javascript
const vehicleId = "vehicle-001";
const markerId = "marker-vehicle-001";

await fdapi.vehicle.add({
  id: vehicleId,
  assetPath: "/JC_CustomAssets/VehicleLibrary/Exhibition/SUV_01",
  coordinate: [-1498, -2804, 0],
  coordinateType: 0,
  autoHeight: true,
  visible: true,
});

await fdapi.marker.add({
  id: markerId,
  coordinate: [-1498, -2804, 0],
  coordinateType: 0,
  text: "车辆 001",
  imagePath: "images/car-marker.png",
  imageSize: [32, 32],
  displayMode: 2,
});

await fdapi.marker.setAttachCustomObject({
  markerId,
  objectId: vehicleId,
  offset: [0, 0, 3],
});
```

## 来源

`references/api/` 中的 Markdown 文件来自项目 `doc/` 目录下的 DTS HTML 文档转换结果。转换后的文件按原 HTML 文件名独立保存，便于 Skill 在需要时按模块加载。

## 维护建议

当 DTS 官方 HTML 文档更新时，建议重新执行 HTML 到 Markdown 的转换流程，再更新 `references/api/` 和 `references/api-index.md`。更新后应抽查关键模块，例如 `DigitalTwinAPI.md`、`DigitalTwinPlayer.md`、`Marker.md`、`Vehicle.md`、`Camera.md`，确认链接、表格和方法标题正常。
