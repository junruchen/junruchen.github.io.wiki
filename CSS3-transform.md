在介绍有关transform相关的知识之前，先来讲一下`transform-origin`的用法以及关于`<angle>角度`的几种取值单位。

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
//为了兼容各个浏览器，可加上浏览器的私有前缀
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


![1.png](http://upload-images.jianshu.io/upload_images/1500315-cc05f841e1452b0d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/500)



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