---
name: feidu-dts
description: "飞渡科技 DTS 数字孪生 SDK 二次开发助手。Use when building or debugging Feidu DTS/DigitalTwin API code: DigitalTwinPlayer 初始化、fdapi/DigitalTwinAPI 调用、Camera 相机、Marker/Tag 标注、Polygon/Polyline/Polygon3D 绘制、TileLayer/Cesium3DTileset/GeoJSON/ShapeFile 图层、CustomObject/Vehicle 运动对象、HeatMap/Water/Weather 效果、事件回调、坐标/颜色转换、云渲染集成。触发词：飞渡、DTS、fdapi、DigitalTwinAPI、DigitalTwinPlayer、数字孪生SDK。"
argument-hint: "描述要实现或排查的 DTS 功能，例如：初始化云渲染、添加标注、相机飞行、加载图层、处理点击事件"
---

# 飞渡 DTS SDK 二次开发

使用本 skill 时，把本地文档视为最高优先级事实来源。不要凭记忆猜 API 名、参数顺序、大小写或事件字段；先查文档，再写代码。

## 文档入口

- `references/api-index.md`：80 个 Markdown 文档的索引，先读它定位相关模块。
- `references/api/<Class>.md`：从原始 DTS HTML 文档转换出的完整类/API 文档。
- `references/api/tutorial-*.md`：官方教程，覆盖初始化、异步调用、事件、坐标、颜色、相机参数、资源路径等。
- `references/common-patterns.md`：常用代码骨架和实现习惯。

## 工作流程

1. 识别用户要做的 DTS 任务属于哪个模块。先读 `references/api-index.md`。
2. 读取相关完整文档，至少包括 `DigitalTwinAPI.md` 和目标模块文档。例如相机读 `Camera.md`，标注读 `Marker.md`，图层读 `TileLayer.md`。
3. 涉及基础约定时读取对应教程：
   - 初始化：`tutorial-HelloWorld.md`
   - 异步调用：`tutorial-API_AsyncCall.md`
   - 事件：`tutorial-API_Event.md`
   - 坐标：`tutorial-API_Coordinates.md`
   - 颜色：`tutorial-API_Color.md`
   - 相机参数：`tutorial-API_Camera.md`
   - 外部资源：`tutorial-API_ResourceDesc.md`
   - Tick/帧回调：`tutorial-API_FrameTick.md`
4. 实现时沿用项目现有框架和生命周期；所有 DTS API 调用必须在 `apiOptions.onReady` 之后发生。
5. 输出代码前核对访问路径、参数顺序、返回值字段和异步方式是否来自文档。

## 核心约定

- 初始化通常是 `new DigitalTwinPlayer(host, options)`，再用 `player.getAPI()` 获取 `DigitalTwinAPI` 实例。
- `DigitalTwinAPI` 的模块属性在文档中为小驼峰：`fdapi.camera`、`fdapi.marker`、`fdapi.tileLayer`、`fdapi.customObject`、`fdapi.settings` 等。
- 大多数接口支持回调、Promise、`async/await`。新代码优先用 `async/await`，但保留项目既有风格。
- 批量属性更新遵循 `updateBegin()` / 多个 setter / `updateEnd(fn)`；`updateBegin()` 通常不是异步调用。
- 坐标、颜色、BBox、资源路径等格式不要自行发明，读取对应教程或类文档后再写。
- `Tag` 文档中标注为旧标签能力时，新增标注优先考虑 `Marker`，除非项目已有 Tag 体系或用户明确要求。

## 常见模块定位

- 初始化和播放器：`DigitalTwinPlayer.md`、`DigitalTwinAPI.md`、`tutorial-HelloWorld.md`
- 相机：`Camera.md`、`CameraTour.md`、`tutorial-API_Camera.md`
- 标注：`Marker.md`、`Marker3D.md`、`MarkerLayer.md`、`Tag.md`、`CustomTag.md`
- 图形：`Polyline.md`、`Polygon.md`、`Polygon3D.md`、`ODLine.md`、`HighlightArea.md`
- 图层：`TileLayer.md`、`Cesium3DTileset.md`、`ImageryLayer.md`、`GeoJSONLayer.md`、`ShapeFileLayer.md`
- 对象/运动：`CustomObject.md`、`InfoTree.md`、`Vehicle.md`、`Vehicle2.md`
- 热力/水/流场：`HeatMap.md`、`HeatMap3D.md`、`WaterMesh.md`、`WaterFlowField.md`、`DynamicWater.md`、`Fluid.md`、`VectorField.md`
- 环境和工具：`Weather.md`、`Light.md`、`Settings.md`、`SettingsPanel.md`、`Coord.md`、`Tools.md`
