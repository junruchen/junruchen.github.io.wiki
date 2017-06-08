# SVG基础 
* 概念
* 作用于SVG标签的属性
* 作用于SVG内部元素的样式
* SVG内部元素

## 一、概念
该部分主要说明**SVG**、**贝塞尔曲线**以及**颜色矩阵**的基本概念以及使用，以便于对其他SVG基础元素的理解。
1. SVG (Scalable Vector Graphics 可伸缩矢量图形)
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

2. 贝塞尔曲线
3. 颜色矩阵
## 二、作用于SVG标签的属性
1. width，height
用来控制SVG的宽度和高度
2. viewbox
3. preserveaspectRatio
## 三、作用于SVG内部元素的样式
说明：可使用style，class 或者直接写在标签上
1. 填充
2. 边框
3. 透明度
4. 字体
5. 旋转【变换】
## 四、SVG内部元素
### 结构元素
1. 克隆
2. 模版
3. 组
### 图形元素
#### 1. 矩形
示例图：

![rectDemo.png](http://upload-images.jianshu.io/upload_images/1500315-4418fd95cf68a5e5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/200)

实例代码如下：
```
<svg width="200" height="200">
  <rect x="10" y="10" width="100" height="100" rx="5" ry="5"></rect>
</svg>
```
参数：
* x
#### 2. 圆形
#### 3. 椭圆形
#### 4. 直线
#### 5. 折线
#### 6. 多边形
#### 7. 路径
### 文字元素
1. text　
2. tspan
3. a
4. textpath
### 滤镜元素
1. feBlend
2. feColorMatrix
3. feComponentTransfer
4. feComposite
5. feConvolveMatrix
6. feDisplacementMap
7. feFlood
8. feGaussianBlur
9. feImage
10. feMerge
11. feMorphology
12. feOffset
13. feSpecularLighting
14. feTile
15. feTurbulence
16. feDiffuseLighting
17. feDistantLight
18. fePointLight
19. feSpotLight
### 渐变元素
1. 线性渐变
2. 径向渐变