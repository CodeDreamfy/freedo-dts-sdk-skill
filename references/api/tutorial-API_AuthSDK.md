# DTS二次开发文档 Tutorial: API_AuthSDK

## API_AuthSDK

### SDK高级付费接口授权说明

需要单独授权的对象和所属授权模块如下表：

| 列1 | 列2 | 列3 |
| --- | --- | --- |
| 对象名称 | 对象描述 | 授权模块 |
| HeatMap3D | 三维热力图 | 高级分析模块 |
| FloodFill | 水淹分析 | 高级分析模块 |
| Tools | 涉及分析工具对象下九个分析接口： 方法名称 方法描述 startContourLineAnalysis(options, fn) 开始等高线分析，适用于地形 startCutFillAnalysis(options, fn) 开始填挖方分析，适用于地形 startFloodFill(options, fn) 开始水淹分析 startSkylineAnalysis(options, fn) exportSkyline(path, size, options, fn) 开始天际线分析 导出天际线图片 startSunshineAnalysis(options, fn) 开始日照分析 startTerrainSlopeAnalysis(options, fn) 开始坡度坡向分析，适用于地形 startViewDomeAnalysis(options, fn) 开始开敞度分析 startViewshedAnalysis(options, fn) 开始视域分析 startVisiblityAnalysis(options, fn) 开始通视分析 | 高级分析模块 |
| 方法名称 | 方法描述 |  |
| startContourLineAnalysis(options, fn) | 开始等高线分析，适用于地形 |  |
| startCutFillAnalysis(options, fn) | 开始填挖方分析，适用于地形 |  |
| startFloodFill(options, fn) | 开始水淹分析 |  |
| startSkylineAnalysis(options, fn) exportSkyline(path, size, options, fn) | 开始天际线分析 导出天际线图片 |  |
| startSunshineAnalysis(options, fn) | 开始日照分析 |  |
| startTerrainSlopeAnalysis(options, fn) | 开始坡度坡向分析，适用于地形 |  |
| startViewDomeAnalysis(options, fn) | 开始开敞度分析 |  |
| startViewshedAnalysis(options, fn) | 开始视域分析 |  |
| startVisiblityAnalysis(options, fn) | 开始通视分析 |  |
| Antenna | 天线方向图 | 高级分析模块 |
| SignalWave | 信号波束 | 高级分析模块 |
| WaterFlowField | 水流场 | 水仿真模块 |
| Fluid | 三维水体仿真 | 水仿真模块 |
| HydroDynamic1D | 一维水动力模型 | 水仿真模块 |
| HydroDynamic2D | 二维水动力模型 | 水仿真模块 |
| VectorField | 向量场 | 海洋气象模块 |
| Vehicle2 | 高级载具 | 交通仿真模块 |
