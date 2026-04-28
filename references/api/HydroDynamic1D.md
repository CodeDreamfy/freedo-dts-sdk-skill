# Class: HydroDynamic1D

## HydroDynamic1D

HydroDynamic1D类
一般通过api.hydrodynamic1d调用其方法

---

#### <protected>new HydroDynamic1D()

**See:**

- [DigitalTwinAPI#hydrodynamic1d](DigitalTwinAPI.md#hydrodynamic1d)

### Methods

---

#### add(data, fn)

添加一个或多个HydroDynamic1D对象

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `data` | object \| array | HydroDynamic1D数据，可以是Object类型或者Array类型，对于每一个HydroDynamic1D，支持以下属性： **id** (string) 字符串类型的ID **groupId** (string) 可选，Group分组 **userData** (string) 可选，用户自定义数据 **coordinateType** (number) 坐标系类型，取值范围：0为Projection类型，1为WGS84类型，2为火星坐标系(GCJ02)，3为百度坐标系(BD09)，默认值：0 **collision** (boolean) 是否开启模型碰撞，默认：false，注意：开启后会影响加载效率 **displayMode** (number) 显示模式，取值范围：[0,1]，0水样式（默认值），1热力样式 **alphaMode** (number) 透明模式，取值：[0,1]，0 : 使用colors调色板的不透明度值 1 : 使用系统默认值 **waterMode** (number) 水面显示模式，枚举类型，详情请参考 [WaterMode](global.md#WaterMode) **waveBrightness** (number) 水波纹的显示亮度，取值范围：[0,10000]，值越大亮度越高水波纹越明显 **waterColor** (Color) 水面颜色和透明度，注意：仅在displayMode=0时生效，支持四种格式，[取值示例](tutorial-API_Color.md) **arrowDisplayMode** (number) 箭头显示模式，取值范围：[0,1]，0默认样式（受arrowColor参数影响），1热力样式（受arrowColors调色板参数影响） **arrowAlphaMode** (number) 箭头透明度模式，仅在arrowDisplayMode=0时生效，取值：[0,1]，0使用arrowColor的透明度，1使用调色板的透明度 **arrowColor** (Color) 箭头颜色和透明度，仅在arrowDisplayMode=0时生效，支持四种格式，[取值示例](tutorial-API_Color.md) **arrowColors** (object) 箭头颜色调色板，仅在arrowDisplayMode=1时生效，河道箭头热力样式下的调色板配色对象，包含颜色渐变控制、无效像素颜色和调色板区间数组 **gradient** (boolean) 是否渐变 **invalidColor** (Color) 无效像素点的默认颜色，默认白色 **colorStops** (array) 调色板对象数组，每一个对象包含热力值和对应颜色值，结构示例：[{"value":0, "color":[0,0,1,1]}]，每一个调色板对象支持以下属性： **color** (Color) 值对应的调色板颜色 **value** (number) 值 **arrowTiling** (number) 箭头平铺方式 **speedFactor** (number) 速度因子 **rippleDensity** (number) 辐射强度 **rippleTiling** (number) 辐射平铺系数 **updateTime** (number) 更新动画的插值时间，注意：仅在update()方法执行时生效 **shpFilePath** (string) 裁切河道使用的shp文件路径，即使用此shp文件对河道采样点进行裁切，推荐使用@path 文件格式类型路径 **points** (array) 河道信息对象数据，包含采样点坐标、河道宽度和采样点位置流速和采样点位置热力值（水文业务属性），数组包含的对象结构如下： **coordinate** (array) 采样点对应坐标位置，取值：[x, y, z] **width** (number) 采样点对应的河道宽度 **speed** (number) 可选，采样点对应的流速，单位：米/秒 **heatValue** (number) 可选，采样点对应的热力值（即水深、污染浓度、流量、流速等水文属性），用来控制热力样式的颜色，对应colors调色板的value值 **speedRange** (array) 河道流速的范围，取值示例：[speedMin, speedMax] **valueRange** (array) 河道热力值的范围，取值示例：[heatValueMin, heatValueMax] **colors** (object) 河道热力样式下的调色板配色对象，包含颜色渐变控制、无效像素颜色和调色板区间数组 **gradient** (boolean) 是否渐变 **invalidColor** (Color) 无效像素点的默认颜色，默认白色 **colorStops** (array) 调色板对象数组，每一个对象包含热力值和对应颜色值，结构示例：[{"value":0, "color":[0,0,1,1]}]，每一个调色板对象支持以下属性： **color** (Color) 值对应的调色板颜色 **value** (number) 值 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### clear(fn)

删除场景中所有的HydroDynamic1D

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### delete(ids, fn)

删除一个或多个HydroDynamic1D对象

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 要删除的HydroDynamic1D对象的ID或者ID数组（可以删除一个或者多个） |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### focus(ids, distance, flyTime, rotation, fn)

自动定位到合适的观察距离

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | HydroDynamic1D对象的ID或者ID数组 |
| `distance` | number | 可选参数，观察点距离目标点（被拍摄物体）的距离，取值范围：[0.01~任意正数]，如果设置为0或者不设置，系统自动计算 |
| `flyTime` | number | 可选参数，相机飞行的时间，取值范围：[0~任意正数]，单位：秒，默认值2秒 |
| `rotation` | array | 可选参数，相机旋转的欧拉角：[Pitch,Yaw,Roll]，数组元素类型：(number)，取值范围：Pitch[-90~90] Yaw[-180~180] Roll[0] |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### get(ids, fn)

根据ID获取HydroDynamic1D的详细信息

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 要获取的HydroDynamic1D对象ID或者ID数组（可以获取一个或者多个） |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### hide(ids, fn)

隐藏HydroDynamic1D

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | HydroDynamic1D对象的ID或者ID数组 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### show(ids, fn)

显示HydroDynamic1D

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | HydroDynamic1D对象的ID或者ID数组 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### update(data, fn)

修改一个或多个HydroDynamic1D对象

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `data` | object \| array | HydroDynamic1D数据，以下属性支持更新 **id** (string) 根据HydroDynamic1D对象的ID更新以下属性 **groupId** (string) 可选，Group分组 **userData** (string) 可选，用户自定义数据 **updateTime** (number) 更新动画的插值时间，注意：仅在update()方法执行时生效 **points** (array) 河道信息对象数据，包含采样点坐标、河道宽度和采样点流速和流向，数组包含的对象结构如下： **coordinate** (array) 采样点对应坐标位置，取值：[x, y, z] **width** (number) 采样点对应的河道宽度 **speed** (number) 可选，采样点对应的流速，单位：米/秒 **heatValue** (number) 可选，采样点对应的热力值（即水深、污染浓度、流量、流速等水文属性），用来控制热力样式的颜色，对应colors调色板的value值 **collision** (boolean) 是否开启模型碰撞，默认：false，注意：开启后会影响加载效率 **displayMode** (number) 显示模式，取值范围：[0,1]，0水样式（默认值），1热力样式 **alphaMode** (number) 透明模式，取值：[0,1]，0 : 使用colors调色板的不透明度值 1 : 使用系统默认值 **waterMode** (number) 水面显示模式，枚举类型，详情请参考 [WaterMode](global.md#WaterMode) **waveBrightness** (number) 水波纹的显示亮度，取值范围：[0,10000]，值越大亮度越高水波纹越明显 **waterColor** (Color) 水面颜色和透明度，注意：仅在displayMode=0时生效，支持四种格式，[取值示例](tutorial-API_Color.md) **arrowDisplayMode** (number) 箭头显示模式，取值范围：[0,1]，0默认样式（受arrowColor参数影响），1热力样式（受arrowColors调色板参数影响） **arrowAlphaMode** (number) 箭头透明度模式，仅在arrowDisplayMode=0时生效，取值：[0,1]，0使用arrowColor的透明度，1使用调色板的透明度 **arrowColor** (Color) 箭头颜色和透明度，仅在arrowDisplayMode=0时生效，支持四种格式，[取值示例](tutorial-API_Color.md) **arrowColors** (object) 箭头颜色调色板，仅在arrowDisplayMode=1时生效，河道箭头热力样式下的调色板配色对象，包含颜色渐变控制、无效像素颜色和调色板区间数组 **gradient** (boolean) 是否渐变 **invalidColor** (Color) 无效像素点的默认颜色，默认白色 **colorStops** (array) 调色板对象数组，每一个对象包含热力值和对应颜色值，结构示例：[{"value":0, "color":[0,0,1,1]}]，每一个调色板对象支持以下属性： **color** (Color) 值对应的调色板颜色 **value** (number) 值 **arrowTiling** (number) 箭头平铺方式 **speedFactor** (number) 速度因子 **rippleDensity** (number) 辐射强度 **rippleTiling** (number) 辐射平铺系数 **speedRange** (array) 河道流速的范围，取值示例：[speedMin, speedMax] **valueRange** (array) 河道热力值的范围，取值示例：[heatValueMin, heatValueMax] **colors** (object) 河道热力样式下的调色板配色对象，包含颜色渐变控制、无效像素颜色和调色板区间数组 **gradient** (boolean) 是否渐变 **invalidColor** (Color) 无效像素点的默认颜色，默认白色 **colorStops** (array) 调色板对象数组，每一个对象包含热力值和对应颜色值，结构示例：[{"value":0, "color":[0,0,1,1]}]，每一个调色板对象支持以下属性： **color** (Color) 值对应的调色板颜色 **value** (number) 值 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |
