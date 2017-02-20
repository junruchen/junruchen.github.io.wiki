### 目录
* 方块“Z”字形运动
* 线段围绕盒子运动

### 方块“Z”字形运动

[效果查看](https://junruchen.github.io/css-z-move)：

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
    width: 30px;
    height: 30px;
    background-color: #58a; 
    animation: move 2s linear 0s 5 alternate forwards; //动画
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

