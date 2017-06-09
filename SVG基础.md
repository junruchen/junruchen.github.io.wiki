* 概念
* 作用于SVG标签的属性
* 作用于SVG内部元素的样式
* [SVG内部元素](https://github.com/junruchen/junruchen.github.io/wiki/SVG基础之内部元素)

## 一、概念
该部分主要说明**SVG**、**贝塞尔曲线**以及**颜色矩阵**的基本概念以及使用，以便于对其他SVG基础元素的理解。
### 1. SVG (Scalable Vector Graphics 可伸缩矢量图形)
* 使用XML格式定义图形；
* 用来定义web上使用的矢量图；
* 改变尺寸图形质量不受损；
* 所有元素属性都可使用动画效果；
* 继承了W3C标准(DOM XSL)；
在HTML中使用SVG有两种方式，可以在HTML文件中直接嵌入svg内容，也可以直接引入后缀名为.svg的文件
如：
```
/* svg标签，这里的rect为矩形，在后面的图形元素中会详细说明  */
<svg width="200" height="200">
  <rect width="20" height="20" fill="red"></rect>
</svg>

/* 引入后缀名为.svg的文件 */
<img src="demo.svg" alt="测试svg图片">
```

注意：svg为inline水平元素。且需要绘制的所有图形都应被包含在<svg></svg>标签内

### 2. 贝塞尔曲线
### 3. 颜色矩阵

## 二、作用于SVG标签的属性
1. width，height
用来控制SVG的宽度和高度
2. viewbox
3. preserveaspectRatio

## 三、作用于SVG内部元素的样式
SVG支持使用**css选择器**给元素添加样式，如：
```
/* 定义样式 */
.rectStyle {
  fill: yellow;
}
<svg width="200" height="200">
  <rect class="rectStyle" width="20" height="20"></rect>
</svg>
```
也可以直接在元素中设置样式：
```
<svg width="200" height="200">
  <rect width="20" height="20" fill="yellow"></rect>
</svg>
```
或者写在**style**中：
```
<svg width="200" height="200">
  <rect style="fill: yellow;" width="20" height="20"></rect>
</svg>
```
常见样式说明：
### 1. 填充
**fill**：定义填充颜色以及文字颜色
**fill-rule**：
**fill-opacity**：定义填充色的透明度，取值 [0,1]
### 2. 边框
****：
****：
****：
****：
### 3. 透明度
****：
### 4. 字体
****：
****：
****：
****：
****：
### 5. 旋转【变换】
****：
## 四、SVG内部元素
详情查看[SVG内部元素](https://github.com/junruchen/junruchen.github.io/wiki/SVG基础之内部元素)