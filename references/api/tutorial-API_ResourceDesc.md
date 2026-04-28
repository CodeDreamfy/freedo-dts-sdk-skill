# DTS二次开发文档 Tutorial: API_ResourceDesc

## API_ResourceDesc

### 关于引入外部资源文件的说明

API接口调用过程中需要引入外部资源，如弹窗url地址、图片、视频、三维模型等。

#### 外部资源分两类，如下：

- 弹窗地址：目前对弹窗网页进行渲染的是C++内置的简化版浏览器渲染引擎，推荐使用原生JS语法，避免使用ES6新特性，也尽量避免使用一些CSS3新特性。
- 资源文件：包含图片、视频、3dt、shapeFile、pakFile等文件类型；目前全部接口已经支持资源文件的相对路径写法，示例如下

```
@path:/images/demo1.png
@path:/movies/demo.mov
@path:/3dt/demo.3dt
@path:/shapefile/demo.shp
注:@path:相当于CloudMaster里文件资源的根目录
```
