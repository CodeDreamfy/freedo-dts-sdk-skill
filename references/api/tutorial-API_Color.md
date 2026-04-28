# DTS二次开发文档 Tutorial: API_Color

## API_Color

### 关于颜色参数格式的说明

若需设置透明度时请使用数组类型参数，颜色值转换函数参考： [颜色值转换](global.md#__convertColor)

#### 目前支持以下四种格式：

- 常量颜色：Color.Red， [取值参考](global.md#Color) ，常量颜色目前不支持透明度设置
- RGB颜色：RGB(255,255,255)，取值顺序：红绿蓝，取值范围：[0~255]
- 16进制颜色：#FFFEEE， [取值参考](http://tools.jb51.net/color/rgb_hex_color)
- 数组颜色：[0.5,0.5,0.5,1]，取值顺序：红绿蓝透明度，取值范围：[0~1.0]，按RGBA颜色值比例缩小255倍

```
//常量颜色
var constColor = Color.Red;

//RGB颜色
var rgbColor = 'RGB(255,255,255)';

//16进制颜色
var hexColor =  '#FFFEEE';

//数组颜色 支持透明度设置
var colorArr = [0.5,0.5,0.5,1];
```
