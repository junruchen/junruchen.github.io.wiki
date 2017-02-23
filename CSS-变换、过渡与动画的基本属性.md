变换、过渡与动画是CSS3新增的功能，在平时的项目中使用的也比较多。
### 目录
* 变换transform的基本用法
* 过渡transition属性介绍
* 动画animate常见用法

### 变换 transform
可对元素进行位移、旋转、缩放、倾斜操作，支持2D或者3D转换，IE9+支持。

为了兼容各个浏览器，可加上浏览器的私有前缀

语法：transform: none | transform-function...
#### 取值介绍
1. none 无转换
2. 2D Transform Functions

* `translate()`：平移，第一个参数对应X轴，第二个参数对应Y轴[不指定，则为0]，注意百分比是相对自身的宽度和高度进行计算的，如：```transform:translate(10%,20%);```
* `translatex()`：X轴进行平移；
* `translatey()`：Y轴进行平移；
* `rotate()`：旋转，使用时可结合 transform-origin 设置旋转原点，如：
```
    rotate()取值单位有多种：
    deg [角度制]，如：transform:rotate(45deg); 旋转45度
    gard [百分制]，如：transform:rotate(100gard); 旋转90度
    rad [弧度制]，如：transform:rotate(6.124124rad);
    turn [比例]，如：transform:rotate(.2turn); 旋转72度  使用时注意低版本的firefox兼容性问题
```
* `scale()`：缩放，第一个参数对应X轴，第二个参数对应Y轴[不指定，则使用第一个参数的值]；
* `scalex()`：X轴进行缩放
* `scaley()`：Y轴进行缩放
* `skew()`：斜切，第一个参数对应X轴，第二个参数对应Y轴[不指定，则为0]；
* `skewx()`：Y轴进行斜切
* `skewy()`：Y轴进行斜切
* `matrix()`：一个含六值的(a,b,c,d,e,f)变换矩阵的形式指定一个2D变换
3. 3D Transform Functions
  * `translate3d()`：平移，第一个参数对应X轴，第二个参数对应Y轴，第三个参数对应Z轴，参数不可以省略；
  * `translatez()`：Z轴进行平移；
  * `rotate3d()`：旋转，前三个参数对应旋转的x y z方向，最后一个参数指定旋转的角度，参数不可以省略；
  * `rotatex()`：指定X轴的旋转角度；
  * `rotatey()`：指定Y轴的旋转角度；
  * `rotatez()`：指定Z轴的旋转角度；
  * `scale3d()`：缩放，第一个参数对应X轴，第二个参数对应Y，第三个参数对应Z轴，参数不可以省略；
  * `scalez()`：Z轴进行缩放
  * `perspective()`：指定透视距离；
  * `matrix3d()`：以一个4x4矩阵的形式指定一个3D变换

### 原点设置 transform-origin
设置变换的原点，默认值：50% 50% 0，通常和rotate旋转一起使用，IE9+
#### 取值介绍
1. X轴：left｜center｜right｜length｜%
2. Y轴：top｜center｜bottom｜length｜%
3. Z轴：length

注意：如果只设置一个值，则该值作用于横坐标，纵坐标默认50%。

如：
```
//为了兼容各个浏览器，可加上浏览器的私有前缀
{
  transform: rotate(45deg);
  transform-origin: 0 0;
  -ms-transform: rotate(45deg);     /* IE 9 */
  -ms-transform-origin: 0 0;      
  -o-transform: rotate(45deg);      /* Opera */
  -o-transform-origin: 0 0;       
  -moz-transform: rotate(45deg);    /* Firefox */
  -moz-transform-origin: 0 0; 
  -webkit-transform: rotate(45deg); /* Safari and Chrome */ 
  -webkit-transform-origin: 0 0;
}
```
   
### 过渡 transition
设置对象变换时的过渡，是一个简写属性。

可设置属性如下：
* `transition-property`：指定过渡的属性，取值：none | all | 其他css属性，all表示所有可进行过渡的css属性，属性可以设置多个，用逗号分隔；
* `transition-duration`：指定过渡的持续时间，属性可以设置多个，用逗号分隔；
* `transition-timing-function`：指定过渡的动画类型，默认值：ease，属性可以设置多个，用逗号分隔，动画类型如下：
  *  linear，线性过渡，即匀速
  *  ease，平滑过渡，由快到慢
  *  ease-in，由慢到快
  *  ease-out，由快到慢
  *  ease-in-out，由慢到快再到慢
  *  steps，接受两个参数的步进函数。第一个参数必须为正整数，指定函数的步数。第二个参数取值可以是start或end，指定每一步的值发生变化的时间点。第二个参数是可选的，默认值为end
  *  step-start，等同于 steps(1, start)
  *  step-end，等同于 steps(1, end)
  *  cubic-bezier(<number>, <number>, <number>, <number>)，特定的贝塞尔曲线类型，4个数值需在[0, 1]区间内

* `transition-delay`：设置延迟过渡时间，属性可以设置多个，用逗号分隔；

简写顺序并不是固定的，但是要注意：如果只设置一个时间，则该时间表示过渡的持续时间，如果设置两个时间则第一个值表示持续时间，第二个值表示延迟时间。

transition为复合属性，也可设置多组。

代码示例
```
  {
    transition:
	opacity .5s ease-in .1s,
	background-color .5s ease-in .1s,
	color .5s ease-in .1s;
  }
```

## 动画 animate
设置动画特效，是简写属性
注意：设置时间时，必须带有单位，即使是0s，否则浏览器将报错。

可设置属性如下：
* `animation-name`：定义一个或多个动画名称，需要与@keyframes一起使用
* `animation-duration`：动画的持续时间
* `animation-timing-function`：动画的过渡类型，与过渡使用的函数一致
* `animation-delay`：动画延迟的时间
* `animation-iteration-count`：设置循环次数，infinite表示无限循环，也可以使用数值设置具体次数
* `animation-direction`：设置循环中是否反向运动，取值如下：
  * normal：正常方向
  * reverse：反方向运行
  * alternate：动画先正常运行再反方向运行，并持续交替运行
  * alternate-reverse：动画先反运行再正方向运行，并持续交替运行
* `animation-fill-mode`：检索或设置对象动画时间之外的状态
  * none：默认值，不设置
  * forwards：动画结束停留在最后一帧
  * backwards：动画结束停留在第一帧
  * both：第一帧或者最后一帧
* `animation-play-state`：设置动画的状态，running：运动，paused：暂停

简写顺序并不是固定的，但是要注意：如果只设置一个时间，则该时间表示持续时间，如果设置两个时间则第一个值表示持续时间，第二个值表示延迟时间。

[@keyframe的使用案例](https://github.com/junruchen/junruchen.github.io/wiki/CSS-%E5%8F%98%E6%8D%A2-%E8%BF%87%E6%B8%A1-%E5%8A%A8%E7%94%BB%E4%BD%BF%E7%94%A8%E6%A1%88%E4%BE%8B)

注意：transition与animate的区别，transition需要触发，如hover时触发，而animate不需要触发。