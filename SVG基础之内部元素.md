说明：SVG概念，元素样式设置等请查看[SVG基础](https://github.com/junruchen/junruchen.github.io/wiki/SVG基础)
## 结构元素
1. 克隆
2. 模版
3. 组

## 图形元素
### 1. 矩形
矩形使用`<rect></rect>`标签进行绘制

示例图：

![rectDemo.png](http://upload-images.jianshu.io/upload_images/1500315-31df3693806db8e5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/200)

示例代码如下：
```
<svg width="200" height="200">
  <rect x="10" y="10" width="100" height="100" rx="5" ry="5" fill="yellow"></rect>
</svg>
```
参数说明：
* x：左上角x的坐标，距离左边的距离，相当于margin-left
* y：左上角y的坐标，距离顶部的距离，相当于margin-top
* width：矩形的宽度
* height：矩形的高度
* rx：圆角矩形，x轴方向的半径
* ry：圆角矩形，y轴方向的半径

说明：fill用来设置填充颜色，在文章[SVG基础](https://github.com/junruchen/junruchen.github.io/wiki/SVG基础)已进行详细说明，这里不做更多解释

### 2. 圆形
圆形使用`<circle></circle>`标签进行绘制

示例图：

![circleDemo.png](http://upload-images.jianshu.io/upload_images/1500315-938e60b15a3bf859.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/200)

示例代码如下：
```
<svg width="200" height="200">
  <circle cx="50" cy="50" r="40" fill="yellow"></circle>
</svg>
```
参数说明：
* x：圆心的x坐标
* y：圆心的y坐标
* r：半径

### 3. 椭圆形
椭圆形使用`<ellipse></ellipse>`标签进行绘制，与圆形的绘制方法类似。

示例图：

![ellipseDemo.png](http://upload-images.jianshu.io/upload_images/1500315-b29604550ab6c5a5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/200)

示例代码如下：
```
<svg width="200" height="200">
  <ellipse cx="50" cy="50" rx="40" ry="20" fill="yellow"></ellipse>
</svg>
```
参数说明：
* x：圆心的x坐标
* y：圆心的y坐标
* rx：水平方向上的半径
* ry：垂直方向上的半径

### 4. 线段
线段使用`<line></line>`标签进行绘制

示例代码如下：
```
<svg width="200" height="200">
  <line x1="10" y1="10" x2="90" y2="90" stroke="yellow"></line>
</svg>
```
参数说明：
* x1：起点的x坐标
* y1：起点的y坐标
* x2：终点的x坐标
* y2：终点的y坐标

### 5. 折线与多边形
折线与多边形的绘制方法类似，都是用points属性设置各个点的坐标。

折线使用`<polyline></polyline>`标签进行绘制，而多边形使用`<polygon></polygon>`标签进行绘制，且多边形会将起点与终点连接起来，折线不会。

示例图：

![demo.png](http://upload-images.jianshu.io/upload_images/1500315-51374f4f24f990e6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/400)

示例代码如下：
```
/* 图一 折线，不会将起点与终点连接 */
<svg width="200" height="200">
  <polyline points="50,10 80,90 10,30 90,30 20,90" stroke="#fb3" stroke-width="3" fill="transparent"></polyline>
</svg>

/* 图二 多边形，将起点与终点连接 */
<svg width="200" height="200">
  <polygon points="50,10 80,90 10,30 90,30 20,90" stroke="#fb3" stroke-width="3" fill="transparent"></polygon>
</svg>
```
参数说明：
* points：设置各个点的坐标，各组坐标之间使用**空格**分割，x坐标与y坐标之间使用**逗号**分割

### 6. 路径
路径使用`<path></path>`标签进行绘制，使用`d`属性控制路径的类型及绘制。路径的功能最多，前面的所有图形均可使用路径进行绘制。

`d`属性值的书写格式有两种，可以使用逗号分割坐标，如：`d="M10, 10"`，也可使用空格的形式，如：`d="M 10 10"`

**注意：大写字母：表示坐标系中使用绝对坐标，小写字母：使用相对坐标（相对当前画笔所在的点）** 

**移动类**参数：
* M：moveto，将画笔移动到指定坐标，如：`d="M10, 10"`，表示将画笔移动到坐标（10，10）的位置。

**绘制直线类**参数：
* L：lineto，绘制直线到指定坐标，如：`d="M10, 10 L 80 80"`，表示绘制一条起点坐标为（10，10），终点坐标为（80，80）的直线。
* H：horizontal lineto，绘制水平直线到指定坐标，如：`d="M10, 10 H 100"`，表示绘制一条起点坐标为（10，10），终点坐标为（100，10）的直线，注意：H只需要设置一个值，如果设置多个值，则取最后一个值。
* V：vertical lineto，绘制垂直直线到指定坐标，如：`d="M10, 10 V 100"`，表示绘制一条起点坐标为（10，10），终点坐标为（10，100）的直线，注意：V只需要设置一个值，如果设置多个值，则取最后一个值。

**绘制曲线类**参数：
* C：curveto，绘制三次方贝塞尔曲线到终点坐标，中间经过两个控制点控制曲线的弧度，所以需指定三个坐标来绘制曲线，如：`d="M10,10 C40,5 40,140 100,100"`
* S：shorthand/smooth curveto，绘制平滑三次方贝塞尔曲线到终点坐标，与上一条三次方贝塞尔曲线相连，第一个控制点为上一条曲线第二个控制点的对称点，所以还需指定一个控制点坐标和终点坐标，如：`d="M10,10 C40,5 40,140 100,100 S140,180 160,160"`，如果不与贝塞尔曲线相连，即：`d="M10,10 S140,180 160,160"`，则绘制的图线接近于二次贝塞尔曲线。
* Q：quadratic Bezier curveto，绘制二次贝塞尔曲线到终点坐标，中间经过一个控制点控制曲线的弧度，如：`d="M10,10 Q40,140 100,100"`
* T：shorthand/smooth quadratic Bezier curveto，绘制平湖二次贝塞尔曲线到终点坐标，与上一条二次贝塞尔曲线相连，控制点为上一条曲线控制点的对称点，所以还需指定一个终点坐标，如：`d="M10,10 Q40,140 100,100 T160,160"`，如果不与贝塞尔曲线相连，即：`d="M10,10 T160,160"`，则绘制的图线是一条直线。

示例图：

![demo.png](http://upload-images.jianshu.io/upload_images/1500315-2a522d6bae797328.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/600)

示例代码如下：
```
/* 图一 三次方贝塞尔曲线 */
<svg width="200" height="200">
  <path d="M10,10 C40,5 40,140 100,100" stroke="#fb3" stroke-width="4px" fill="transparent"></path>
</svg>

/* 图二 三次方贝塞尔曲线，与上一条曲线相连 */
<svg width="200" height="200">
  <path d="M10,10 C40,5 40,140 100,100 S140,180 160,160" stroke="#fb3" stroke-width="4px" fill="transparent"></path>
</svg>

/* 图三 二次贝塞尔曲线 */
<svg width="200" height="200">
  <path d="M10,10 Q40,140 100,100" stroke="#fb3" stroke-width="4px" fill="transparent"></path>
</svg>

/* 图四 二次方贝塞尔曲线，与上一条曲线相连 */
<svg width="200" height="200">
  <path d="M10,10 Q40,140 100,100 T160,160" stroke="#fb3" stroke-width="4px" fill="transparent"></path>
</svg>
```

**绘制弧线类**参数：
* A：el liptical arc，绘制椭圆曲线到指定坐标，需设置的参数有：
1. rx ry：x轴方向半径、y轴方向半径
3. x-axis-rotation：x轴与水平顺时针方向夹角 
4. large-arc-flag：角度弧线大小(1:大 0:小) 
5. sweep-flag：绘制方向(1:顺时针 0:逆时针到终点) 
6. x y：终点坐标

示例图：

![demo.png](http://upload-images.jianshu.io/upload_images/1500315-5bf35f95531be178.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/400)

示例代码：
```
<svg width="500" height="500">
    <path d="M50,50 A60 30 0 1,0 150,50 Z" stroke="#fb3" stroke-width="4px" fill="transparent"></path>
  </svg>
```
分析：起点坐标（50，50），终点坐标（150，50），角度为0。角度弧线大小 large-arc-flag为1，选择大弧度，根据下面分析图，即选择红色的弧线，又绘制方向sweep-flag为0，为逆时针，即从起点沿逆时针防线绘制到终点，所以红色弧线位于下方。

![分析图](http://upload-images.jianshu.io/upload_images/1500315-7bd11452437008f6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/600)

注意：当 (起点与终点之间的直线距离／2) > (椭圆的水平半径) 时，角度为0的情况下，此时椭圆会等比放大，到相等为止。


**闭合类**参数：
* Z：closepath，绘制直线将终点与起点连接

**再次提醒：大写字母：表示坐标系中使用绝对坐标，小写字母：使用相对坐标（相对当前画笔所在的点）** 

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