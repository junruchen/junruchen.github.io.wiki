### 目录
* 方块“Z”字形运动
* 线段围绕盒子运动
* 饼图[动图, 固定比例，如20%]

### 方块“Z”字形运动

![demo-1.png](http://upload-images.jianshu.io/upload_images/1500315-582e58f2c40d7c76.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

[点击查看效果](https://junruchen.github.io/css-z-move)

代码示例：
```
  dom结构：
  <div class="box">
    <div class="square"></div>
  </div>
  
  基本样式：
  .box{
    position: relative;
    width: 200px;
    height: 200px;
    background-color: #fb3;
  }
  .box .square{
    position: absolute;
    width: 30px;
    height: 30px;
    background-color: #58a; 
    animation: move 2s linear 0s 5 alternate forwards; //动画，这里要注意，时间必须带上单位
  }
  
  move动画定义
  @keyframes move {
    0% {
      transform: translateX(0);
    }
    33% {
      transform: translateX(170px);
    }
    66% {
      transform: translate(0, 170px);
    }
    100% {
      transform: translate(170px, 170px);
    }
  }
```

### 线段围绕盒子运动
这个动画效果使用animation并不能很好的实现，最终实现方法是使用了 ```clip``` 属性，该属性用来剪裁对象。

动画实现的原理是用line-box盒子覆盖住box盒子，line-box无背景只设置边框，然后使用clip进行剪裁。

clip语法：rect(number number number number)，依据上-右-下-左的顺序剪裁，如设置为auto则该边不剪裁。

![demo-2.png](http://upload-images.jianshu.io/upload_images/1500315-790af22f20bcb0f7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

[点击查看效果](https://junruchen.github.io/css-line-move)

代码示例：
```
  dom结构：
  <div class="box">
    <div class="line-box"></div>
  </div>
  
  基本样式：
  .box{
    position: relative;
    width: 200px;
    height: 200px;
    background-color: #fb3;
  }
  .box .line-box{
    position: absolute;
    width: 220px; //多出来的20像素为线段到盒子的边距
    height: 220px;
    left: 0;
    top: 0;
    margin-left: -10px;
    margin-top: -10px;
    border: 2px solid #58a;
    background-color: #58a; 
    box-sizing: border-box;
    animation: move 5s linear infinite;
  }
  
  move动画定义
  @keyframes move {
    0% {
      clip: rect(0 220px 2px 0); //依据上-右-下-左的顺序剪裁
    }
    25% {
      clip: rect(0 0 220px 2px);
    }
    50% {
      clip: rect(2px 220px 0 0);
    }
    75% {
      clip: rect(0 2px 220px 0);
    }
  }
```
### 饼图

效果图：

![pie.png](http://upload-images.jianshu.io/upload_images/1500315-c72a05b4600ce613.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

实现方法：
* 使用渐变色生成背景
* 借助伪元素旋转效果实现饼图

代码示例：
```
    .box {
      position: relative;
      width: 200px;
      height: 200px;
      border-radius: 50%;
      background: linear-gradient(to right, #58a 50%, #fb3 0);
    }

    .box:before {
      content: '';
      position: absolute;
      width: 50%;
      height: 100%;
      background-color: #58a;
      right: 0;
      border-radius: 0 100% 100% 0 / 50%;
      transform-origin: left center;
      animation: rotate 6s linear infinite, change 12s step-end infinite;
    }

    @keyframes rotate{
      to{
        transform: rotate(180deg);
      }
    }
    @keyframes change{
      50%{
        background-color: #fb3;
      }
    }
```

