# Class: Marker3D

## Marker3D

动态标记，实现对3D标注对象的操作
一般通过api.marker3d调用其方法
![](../images/api/marker3d_style.gif)

---

#### new Marker3D()

**See:**

- [DigitalTwinAPI#marker3d](DigitalTwinAPI.md#marker3d)

### Extends

- [BaseObject](BaseObject.md)

### Methods

---

#### add(data, fn)

添加一个或多个动态标记

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `data` | object \| array | 动态标记的数据，可以是Object类型或者Array类型，对于每一个3D标注点，支持以下属性： **id** (string) 3D标注的唯一标识符 **groupId** (string) 可选，Group分组 **userData** (string) 可选，用户自定义数据 **text** (string) 3D标注显示文字，字符长度范围[0~100] **textSize** (number) 3D标注显示文字字体大小，默认值：70 **textColor** (Color) 3D标注显示文字颜色，支持四种格式，[取值示例](tutorial-API_Color.md) **textOutlineSize** (number) 3D标注显示文字轮廓大小 **textOutlineColor** (Color) 3D标注显示文字轮廓颜色，支持四种格式，[取值示例](tutorial-API_Color.md) **textFixed** (boolean) 3D标注显示文字是否固定文本朝向，默认值：true **fixedSize** (boolean) 3D标注是否使用固定尺寸，默认：false 近大远小 **textVisible** (boolean) 3D标注显示文字是否显示文本，默认值：true **textLocation** (array) 文字位置：[X,Y,Z]，[取值示例](tutorial-API_Coordinates.md)，数组元素类型：(number)，取值范围：[任意数值] **textRotation** (array) 文字旋转：[Pitch,Yaw,Roll]，数组元素类型：(number)，取值范围：Pitch[-90~90] Yaw[-180~180] Roll[0] **textScale** (array) 文字缩放：[X,Y,Z]，数组元素类型：(number)，取值范围：[任意正整数] **pointName** (string) 3D标注展示的特效名称，取值详见Explorer资源面板->动态标记下的显示名称，取值示例：Point_B_特效编号 **pointVisible** (boolean) 3D标注是否显示，默认值：true **pointScale** (number) 3D标注整体缩放比例，取值范围：[0.01,任意正数] **coordinate** (array) 3D标注的位置坐标: [X,Y,Z]，[取值示例](tutorial-API_Coordinates.md) **coordinateType** (number) 3D标注的坐标系类型，取值范围：0为Projection类型，1为WGS84类型，2为火星坐标系(GCJ02)，3为百度坐标系(BD09)，默认值：0 **range** (array) 3D标注的可视距离范围：[min,max]，单位：米 **viewHeightRange** (array) 可见高度范围：[最小可见高度, 远最大可见高度]，默认值: [-1000000000, 1000000000] **autoHeight** (boolean) 可选，自动判断下方是否有物体，设置正确高度，默认值：false **collision** (boolean) 可选，设置Marker3D对象加载后是否开启碰撞，默认：true |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### callBPFunction(data, fn)

调用Marker3D对象包含的多个蓝图函数，注意：可以根据marker3d的对象id查询包含的所有蓝图函数 fdapi.misc.getBPFunction(id);

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `data` | object \| array | 数据结构，支持对象或数组，对于每一个对象支持以下属性： **id** (string) CustomObject对象的ID **functionName** (string) 蓝图函数名 **parameters** (array) 蓝图函数包含的多个参数，可选参数，数组类型，注意：传入多参数的顺序与类型务必与蓝图函数的参数顺序及其参数类型一致以保证执行结果符合预期。多个参数结构示例：[{"paramType":BPFuncParamType.String,"paramValue":"示例值"},{"paramType":BPFuncParamType.Bool,"paramValue":false},{"paramType":BPFuncParamType.Float,"paramValue":100.8}] |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### clear(fn)

清空场景中所有的3D标注

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### delete(ids, fn)

删除一个或多个3D标注对象

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 要删除的3D标注对象的ID或者ID数组（可以删除一个或者多个） |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### deleteByGroupId(groupId, fn)

根据分组ID删除动态标注

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `groupId` | string | 动态标注创建时指定的分组ID |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### focus(ids, distance, flyTime, rotation, fn)

自动定位到合适的观察距离

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 3D标注对象的ID或者ID数组 |
| `distance` | number | 可选参数，观察点距离目标点（被拍摄物体）的距离，取值范围：[0.01~任意正数]，如果设置为0或者不设置，系统自动计算 |
| `flyTime` | number | 可选参数，相机飞行的时间，取值范围：[0~任意正数]，单位：秒，默认值2秒 |
| `rotation` | array | 可选参数，相机旋转的欧拉角：[Pitch,Yaw,Roll]，数组元素类型：(number)，取值范围：Pitch[-90~90] Yaw[-180~180] Roll[0] |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### get(ids, fn)

根据ID获取3D标注的详细信息

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 要获取的3D标注对象ID或者ID数组（可以获取一个或者多个） |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

##### Example

```
返回3DMarker的详细信息
{
        "id": "m1",
        "text": "3DMarker-Add",//3D标注显示文字
        "textSize" : 18,//3D标注显示文字大小
        "textColor ": Color.Blue,//3D标注显示文字颜色
        "textOutlineSize": 1,//3D标注显示文字轮廓大小
        "textOutlineColor" : Color.Black,// 3D标注显示文字轮廓颜色
        "textFixed": true,// 3D标注显示文字是否固定文本朝向
        "textVisible": true,//3D标注显示文字是否显示文本
        "textLocation": [0,0,0],// 文字位置
        "textRotation": [0,0,0],// 文字旋转
        "textScale": [1,1,1],// 文字缩放
        "pointName": "Point_B_1",//3D标注展示的特效名称
        "pointVisible": true,//3D标注是否显示
        "pointScale": 5,//3D标注整体缩放比例
        "coordinate": [0, 0, 10]//3D标注的位置坐标
    }
```

---

#### getBPFunction(ids, fn)

根据marker3d对象的id查询其包含的蓝图函数信息

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 3D标注对象ID或者ID数组 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### hide(ids, fn)

隐藏3D标注

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 3D标注对象的ID或者ID数组 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### hideAll(fn)

隐藏所有3D标注

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### hideByGroupId(groupId, fn)

根据分组ID隐藏动态标注

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `groupId` | string | 动态标注创建时指定的分组ID |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### setAttachCustomObject(data, fn)

设置Marke3D贴合模型对象CustomObject对象，设置后Marker3D会跟随模型运动

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `data` | object \| array | 自定义对象和三维标注映射绑定的数据结构，可以是Object类型或者Array类型，对于每一个映射对象，支持以下属性： **marker3dId** (string) 三维标注Marker3D对象id **objectId** (string) 贴合的CustomObject自定义对象 **offset** (array) 坐标偏移量，[X,Y,Z]，[取值示例](tutorial-API_Coordinates.md) |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### setViewHeightRange(id, minVisibleHeight, maxVisibleHeight, fn)

设置Marker3D对象的可视高度范围

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `id` | string | Marker3D对象的ID |
| `minVisibleHeight` | number | 可视高度范围最小值，取值范围：[任意负数~任意正数]，单位：米 |
| `maxVisibleHeight` | number | 可视高度范围最大值，取值范围：[任意负数~任意正数]，单位：米 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### show(ids, fn)

显示3D标注

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `ids` | string \| array | 3D标注对象的ID或者ID数组 |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### showAll(fn)

显示所有3D标注

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### showByGroupId(groupId, fn)

根据分组ID显示动态标注

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `groupId` | string | 动态标注创建时指定的分组ID |
| `fn` | function | 可选的回调函数，请参考[二次开发：异步接口调用方式](tutorial-API_AsyncCall.md) |

---

#### update(data, fn)

修改一个或多个3D标注对象

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| `data` | data \| array | 3D标注点的数据，参考add方法 |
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
