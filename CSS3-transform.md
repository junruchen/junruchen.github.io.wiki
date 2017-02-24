在介绍有关transform相关的知识之前，先来讲一下`transform-origin`的用法以及关于`<angle>角度`的几种取值单位。另外，在使用时，为了兼容各个浏览器，可加上浏览器的私有前缀［－moz- -webkit -ms-］。

### transform-origin
设置对象变换的原点，通常和rotate旋转、scale缩放、skew斜切等一起使用，IE9+

2D情况下：默认值 50% 50%，即center center

3D情况下：默认值 50% 50% 0

取值介绍：

1. X轴：left｜center｜right｜length｜%
2. Y轴：top｜center｜bottom｜length｜%
3. Z轴：length

注意：如果只设置一个值，则该值作用于横坐标，纵坐标默认50%，Z轴默认为0，另外百分比是相对于自身进行计算的。

如：
```
{
  transform: rotate(45deg);
  transform-origin: 0 0;
  -ms-transform: rotate(45deg);     /* IE 9 */
  -ms-transform-origin: 0 0;          
  -moz-transform: rotate(45deg);    /* Firefox */
  -moz-transform-origin: 0 0; 
  -webkit-transform: rotate(45deg); /* Safari Opera and Chrome */ 
  -webkit-transform-origin: 0 0;
}
```
效果图：


![transform-origin使用示例图](http://upload-images.jianshu.io/upload_images/1500315-cc05f841e1452b0d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/500)


### 角度的单位
CSS3新增，角度单位有四种，在所有可使用角度的地方均可使用这四种单位，但是需要注意兼容性，除turn单位外其他单位均可兼容IE9+浏览器版本。

单位说明：

90deg = 100grad = 0.25turn ≈ 1.570796326794897rad

| 单位| 说明           |
| ----|-------------  | 
| deg |度数，一个圆共360度，IE9+| 
| grad |梯度，一个圆共400梯度，IE9+| 
| rad |弧度，一个圆共2n弧度，IE9+|
| turn |转、圈，一个圆共1转，IE＋ FireFox13.0+|

## transform
变换，可对元素进行位移、旋转、缩放、倾斜操作，支持2D或者3D转换，IE9+支持。

### 目录
* translate 位移
* rotate 旋转
* scale 缩放
* skew 斜切
* 变换综合应用

### translate 位移


### rotate 旋转
对象进行2D或3D旋转。

使用规则：
```
rotate(): 2D旋转，根据指定的旋转角度进行旋转;
rotate3D(): 3D旋转，必须指定四个参数，前3个参数分别表示旋转的方向x y z, 第4个参数表示旋转的角度;
rotateX(): 指定X轴的旋转角度;
rotateY(): 指定Y轴的旋转角度;
rotateZ(): 指定Z轴的旋转角度;
```
使用rotate()时需要注意以下几点：

1. 旋转角度必须有单位，否则将报错。
2. rotate()值为正值时，顺时针旋转；否则逆时针旋转。
3. 在2D情况下，rotate()只能指定一个参数；在3D情况下，rotate3D()必须指定四个参数，否则将报错。

旋转45度，代码示例：
```
    /* X轴旋转45度 */
    .item1{
        transform: rotateX(-45deg);

        -moz-transform: rotateX(-45deg);
        -ms-transform: rotateX(-45deg);
        -webkit-transform: rotateX(-45deg);
    }

    /* Y轴旋转45度 */
    .item2{
        transform: rotateY(-45deg);

        -moz-transform: rotateY(-45deg);
        -ms-transform: rotateY(-45deg);
        -webkit-transform: rotateY(-45deg);
    }
    
    /* Z轴旋转45度 */    
    .item3{
        transform: rotateZ(-45deg);

        -moz-transform: rotateZ(-45deg);
        -ms-transform: rotateZ(-45deg);
        -webkit-transform: rotateZ(-45deg);
    }
```
示例图：

![rotateX(-45deg)](http://upload-images.jianshu.io/upload_images/1500315-10f15f990d577bac.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/300)![rotateY(-45deg)](http://upload-images.jianshu.io/upload_images/1500315-02217ddf068b3845.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/300)![4.png](http://upload-images.jianshu.io/upload_images/1500315-bd24ddfe68533230.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/300)


### scale 缩放

### skew 斜切

### 综合应用