# Class: HeatMap

## HeatMap

HeatMap相关的操作
一般通过api.heatmap调用其方法。 HeatMap效果图如下：
![](../images/api/HeatMap.png)

---

#### <protected>new HeatMap()

**See:**

- [DigitalTwinAPI#heatmap](DigitalTwinAPI.md#heatmap)

### Extends

- [BaseObject](BaseObject.md)

### Methods

---

#### addByHeatPoints(heatmap, fn)

根据热力点绘制热力图

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `heatmap` | object | HeatMap对象属性如下： **id** (string) 字符串类型的ID **groupId** (string) 可选，Group分组 **userData** (string) 可选，用户自定义数据 **bbox** (array) 热力图绘制的包围盒范围，格式：[minX,minY,minZ,maxX,maxY,maxZ]，数组元素类型：[任意浮点数] **range** (array) 可选，热力值的范围 **data** (array) 可选，热力图包含的热力点数据，（注意：点的heatValue取值要在range所设定的范围内） **id** (string) 字符串类型的ID **coordinate** (array) 热力点坐标，[取值示例](tutorial-API_Coordinates.md) **radius** (number) 热力点影像半径范围，取值范围：[任意数值] **heatValue** (number) 热力值，取值范围：[range参数设定范围内的任意数值] **style** (array) 可选参数，热力图样式枚举，详情参考 [HeatMapStyle](global.md#HeatMapStyle) **textureSize** (number) style=0或1时参数生效，纹理大小，默认值：1024，取值范围：[128~4096]，注意：值越大纹理越清晰但创建越耗时 **opacityMode** (number) style=0或1时参数生效，不透明度模式，默认值：1，取值范围：0：使用自定义色卡颜色的不透明度 1：使用热力点的不透明度 **opacityRange** (array) style=0或1时参数生效，不透明度范围，默认值：[0~1.0]，注意：仅opacityMode为1时有效 **blur** (number) style=0或1时参数生效，热力点模糊因子，默认值：0.85，注意：模糊系数越高，渐变越平滑，取值范围：[0~1.0] **colors** (object) 可选，默认使用标准热力配色，当style=0或1时参数生效，自定义颜色卡区间数组，包含渐变控制参数、无效点颜色和颜色数组 **gradient** (boolean) 是否渐变 **invalidColor** (Color) 无效像素点的默认颜色，默认白色 **colorStops** (array) 调色板对象数组，每一个对象包含热力值和对应颜色值，结构示例：[{"value":0, "color":[0,0,1,1]}]，每一个调色板对象支持以下属性： **color** (Color) 值对应的调色板颜色 **value** (number) 值 **blendMode** (number) 混合模式，取值范围：[0,1] **light** (boolean) 是否参与光照，布尔类型，默认值：false **updateTime** (number) 更新动画的插值时间，注意：参数仅更新方法执行时生效 **viewHeightRange** (array) 可选，可见高度范围：[最小可见高度, 远最大可见高度]，默认值: [-1000000000, 1000000000] |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### addByTif(heatmap, fn)

根据tif文件加载热力图

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `heatmap` | object | HeatMap对象属性如下： **id** (string) 字符串类型的ID **groupId** (string) 可选，Group分组 **userData** (string) 可选，用户自定义数据 **style** (array) 可选，热力图样式枚举，详情参考 [HeatMapStyle](global.md#HeatMapStyle) **range** (array) 可选，热力值的范围，数据结构参考add方法，如果不想设置range，可将此参数设置为null **opacityMode** (number) style=0或1时参数生效，不透明度模式，默认值：1，取值范围：0：使用自定义色卡颜色的不透明度 1：使用热力点的不透明度 **opacityRange** (array) style=0或1时参数生效，不透明度范围，默认值：[0~1.0]，注意：仅opacityMode为1时有效 **blur** (number) style=0或1时参数生效，热力点模糊因子，默认值：0.85，注意：模糊系数越高，渐变越平滑，取值范围：[0~1.0] **colors** (object) style=0或1时参数生效，自定义颜色卡区间数组，包含渐变控制参数、无效点颜色和颜色数组 **gradient** (boolean) 是否渐变 **invalidColor** (Color) 无效像素点的默认颜色，默认白色 **colorStops** (array) 调色板对象数组，每一个对象包含热力值和对应颜色值，结构示例：[{"value":0, "color":[0,0,1,1]}]，每一个调色板对象支持以下属性： **color** (Color) 值对应的调色板颜色 **value** (number) 值 **blendMode** (number) 混合模式，取值范围：[0,1] **light** (boolean) 是否参与光照，布尔类型，默认值：false **tifFile** (object) tif文件属性对象，包含属性如下： **minHeight** (number) 最小高度，默认值：-1000米，注意：设置贴地模式时 地形高度要在此范围内 **maxHeight** (number) 最大高度，默认值：10000米，注意：设置贴地模式时 地形高度要在此范围内 **file** (string) tif文件路径，路径示例："D:\\test.tif" |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### addPoints(id, data, fn)

为HeatMap添加热力点

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `id` | string | HeatMap的ID |
| `data` | array | 热力点(可以是单个或数组,数据结构请参考add方法) |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### clear(fn)

删除场景中所有的HeatMap

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### delete(ids, fn)

删除一个或多个HeatMap对象

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 要删除的HeatMap对象的ID或者ID数组（可以删除一个或者多个） |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### focus(ids, distance, flyTime, rotation, fn)

自动定位到合适的观察距离

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | HeatMap对象的ID或者ID数组 |
| `distance` | number | 可选参数，观察点距离目标点（被拍摄物体）的距离，取值范围：[0.01~任意正数]，如果设置为0或者不设置，系统自动计算 |
| `flyTime` | number | 可选参数，相机飞行的时间，取值范围：[0~任意正数]，单位：秒，默认值2秒 |
| `rotation` | array | 可选参数，相机旋转的欧拉角：[Pitch,Yaw,Roll]，数组元素类型：(number)，取值范围：Pitch[-90~90] Yaw[-180~180] Roll[0] |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### get(ids, fn)

根据ID获取HeatMap的详细信息

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 要获取的HeatMap对象ID或者ID数组（可以获取一个或者多个） |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

##### Example

```
HeatMap的详细信息
{
            "id":	"heatmap1",
            "groupId":	"",
            "userData":	"",
            "bbox":	[488670.750000, -2488165.000000, 5.700000, 488670.750000, -2488165.000000, 5.700000],
            "range":	[0.000000, 100.000000],
            "data":	[]
        }
```

---

#### hide(ids, fn)

隐藏HeatMap

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | HeatMap对象的ID或者ID数组 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### load(heatmap, fn)

预加载的热力图动画，包含多个Tif文件，加载后可以使用play()方法进行播放。

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `heatmap` | object | HeatMap对象属性如下： **id** (string) 字符串类型的ID **groupId** (string) 可选，Group分组 **userData** (string) 可选，用户自定义数据 **range** (array) 可选，热力值的范围，数据结构参考add方法，如果不想设置range，可将此参数设置为null **data** (array) 可选，热力图包含的热力点 **style** (array) 可选参数，热力图样式枚举，详情参考 [HeatMapStyle](global.md#HeatMapStyle) **opacityMode** (number) style=0或1时参数生效，不透明度模式，默认值：1，取值范围：0：使用自定义色卡颜色的不透明度 1：使用热力点的不透明度 **opacityRange** (array) style=0或1时参数生效，不透明度范围，默认值：[0~1.0]，注意：仅opacityMode为1时有效 **blur** (number) style=0或1时参数生效，热力点模糊因子，默认值：0.85，注意：模糊系数越高，渐变越平滑，取值范围：[0~1.0] **colors** (object) style=0或1时参数生效，自定义颜色卡区间数组，包含渐变控制参数、无效点颜色和颜色数组 **gradient** (boolean) 是否渐变 **invalidColor** (Color) 无效像素点的默认颜色，默认白色 **colorStops** (array) 调色板对象数组，每一个对象包含热力值和对应颜色值，结构示例：[{"value":0, "color":[0,0,1,1]}]，每一个调色板对象支持以下属性： **color** (Color) 值对应的调色板颜色 **value** (number) 值 **blendMode** (number) 混合模式，取值范围：[0,1] **light** (boolean) 是否参与光照，布尔类型，默认值：false **tifAnimation** (object) 预加载的tif文件列表对象，包含属性如下： **minHeight** (number) 最小高度 **maxHeight** (number) 最大高度 **totalSeconds** (number) 动画播放默认的总时长，单位：秒 **time** (number) 从第几秒开始播放，默认值：0 **files** (array) tif文件路径数组，结构示例：["D:\\0.tif","D:\\1.tif",...] ，注意：tif文件纹理尺寸不能超过8192，最大值示例：[8192,8192] |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### pause(id, fn)

暂停播放热力图动画

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `id` | string | HeatMap对象的ID |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### play(id, fn)

播放预加载的热力图动画

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `id` | string | HeatMap对象的ID |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### removePoints(id, pointIds, fn)

为HeatMap移除热力点

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `id` | string | HeatMap的ID |
| `pointIds` | array | 热力点ID（单个或数组） |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### setBBox(id, newVal, fn)

设置BoundingBox 热力点坐标的范围

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `id` | any | HeatMap的ID |
| `newVal` | array | 热力点坐标的范围：[minX,minY,minZ,maxX,maxY,maxZ]，数组元素类型：[任意浮点数] |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### setRange(id, newVal, fn)

设置热力值的范围

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `id` | any | HeatMap的ID |
| `newVal` | array | 热力值的范围：[min,max]，数组元素类型：[任意浮点数] |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### setTime(id, startTime, fn)

从第几秒开始播放

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `id` | string | HeatMap对象的ID |
| `startTime` | number | 可选，从第几秒开始播放，默认值：0秒 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### show(ids, fn)

显示HeatMap

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | HeatMap对象的ID或者ID数组 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### updateBegin()

用于批量多次修改对象的属性

在开始修改之前调用updateBegin，然后可以多次调用setXXX方法，最后调用updateEnd提交修改更新数据
注意：
updateBegin不是异步调用，不需要await，也没有回调函数参数

**Inherited From:**

- [BaseObject#updateBegin](BaseObject.md#updateBegin)

**Overrides:**

- [BaseObject#updateBegin](BaseObject.md#updateBegin)

##### Example

```
fdapi.xxx.updateBegin();
for (let i = 0; i < 1000; i++) {
     fdapi.xxx.setColor(i, Color.Yellow);
}
fdapi.xxx.updateEnd(function () {
     log('update finished!');
});
```

---

#### updateByHeatPoints(heatmap, fn)

更新热力图

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `heatmap` | object | 对象请参考add方法结构 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### updateEnd(fn)

用于批量多次修改对象的属性，与updateBegin配套使用
注意：
updateEnd是异步调用，可以用回调函数也可以await

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

**Inherited From:**

- [BaseObject#updateEnd](BaseObject.md#updateEnd)

**Overrides:**

- [BaseObject#updateEnd](BaseObject.md#updateEnd)
