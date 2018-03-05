Background属性的用法不仅仅停留在引入背景图片，设置背景颜色，还可以创造出更多神奇的渐变效果。

利用CSS3新增的 `linear-gradient()` `repeating-linear-gradient()` `radial-gradient()` `repeating-radial-gradient()` 属性, 可实现各种意想不到的渐变图像，如下图：

![渐变效果图][7]

### 线性渐变 linear-gradient( )
第一个参数: 可不写, 默认值为 to bottom (即180%), 用来指定渐变的方向, 可是是具体的角度值, 也可以直接指定方位 to left/ to right/ to top/ to bottom。

为实现渐变, 还需要至少定义两个颜色结点, 每个颜色节点可由两个参数组成, [颜色值 位置值, 颜色值 位置值, ...], 其中颜色值为必填项, 位置值可为长度, 也可以是百分比, 非必填项。

如: `linear-gradient(red 30%, blue 80%);` 表示: 容器顶部30%的区域被填充为红色实色, 容器中间50%的高度区域被填充为从红色到蓝色的渐变色, 容器底部20%区域被填充为蓝色实色。

各个参数之间只用逗号分隔。

**实现简单的渐变背景**

简单渐变示例:

![简单渐变效果][8]

代码示例:

```
图一: background: linear-gradient(#58a, #fb3);
图二: background: linear-gradient(45deg, #58a, #fb3);
图三: background: linear-gradient(to right, #58a 20%, #fb3 60%);
渐变填充区域为容器中间40%的高度区域, 其他区域填充的颜色为实色。
```
**实现条纹效果**

当`相邻`两个颜色的位置值相同时, 颜色之间会产生无限小的过渡区域。其产生的效果和条纹一样。

效果图:

![大条纹][9]

代码示例:

```
图一: background: linear-gradient(#58a 50%, #fb3 50%);
图二: background: linear-gradient(#58a 33%, #fb3 33%, #fb3 66%, #e45b5a 66%);
图三: background: linear-gradient(#58a 40%, #fb3 0);
```

> CSS图像(第三版)规范: 如果某个色标的位置值比整个列表中在它之前的色标的位置值都要小, 则该色标的位置值会被设置为它前面所有色标位置值的最大值。

所以上述示例中, 图三第二个颜色的位置值 0 即表示 40%; 图二中代码也可以替换为: linear-gradient(#58a 33%, #fb3 0, #fb3 66%, #e45b5a 0);

**实现条纹背景**

刚刚已经实现了简单的条纹效果, 接下来实现简单的条纹背景, 这里需要借助 `background-size` 来控制每一块条纹背景的大小, 并且 `background-repeat` 应该设置为 `repeat`。

效果图:

![条纹背景][10]

代码示例:

```
图一:
background: linear-gradient(#58a 50%, #fb3 0);
background-size: 100% 40px;
图二:
background: linear-gradient(to right, #58a 33%, #fb3 0, #fb3 66%, #e45b5a 0);
background-size: 50px 100%;
```

**斜向条纹背景的实现**

如果只是简单的设置一个角度, 是不能实现斜向条纹背景的, 如下图所示:

![斜向条纹1][11]

图一将渐变条纹旋转了45度, 图二设置切片大小后进行重复, 并不能实现斜向条纹背景。

代码示例:

```
图一:
background: linear-gradient(45deg, #58a 50%, #fb3 0);
图二:
background: linear-gradient(45deg, #58a 50%, #fb3 0);
background-size: 50px 50px;
```

为了实现斜向条纹背景, 联想使用位图生成条纹的方法, 将切片设置称为四条条纹, 如下图所示:

![斜向条纹2][12]

代码示例:

```
图一:
background: linear-gradient(45deg, #58a 25%, #fb3 0, #fb3 50%, #58a 0, #58a 75% #fb3 0);
图二:
background: linear-gradient(45deg, #58a 25%, #fb3 0, #fb3 50%, #58a 0, #58a 75% #fb3 0);
background-size: 50px 50px;
```

上述的方法有局限性, 如果想实现30度或者其他角度的斜向条纹, 使用刚刚的方法效果则会很糟糕, 如下图:

![斜向条纹3][13]

```
background: linear-gradient(30deg, #58a 25%, #fb3 0, #fb3 50%, #58a 0, #58a 75% #fb3 0);
```
**各种角度的斜向条纹**

如果想实现各种角度的斜向条纹, CSS3提供了很好的方法, linear-gradient() 的超级版 `repeating-linear-gradient()` 。

### repeating-linear-gradient( )
用重复的线性渐变创建图像, 语法与 `linear-gradient()` 相同。

![斜向条纹4][14]

代码示例:

```
图一:
background: repeating-linear-gradient(45deg, #58a, #58a 10px, #fb3 0, #fb3 20px);
图二:
background: repeating-linear-gradient(70deg, #58a, #58a 15px, #fb3 0, #fb3 30px, #e45b5a 0, #e45b5a 45px);
图三:
background: repeating-linear-gradient(30deg, #58a, #58a 20px, #fb3 0, #fb3 40px);
```
使用 `repeating-linear-gradient()` 的好处是, 不需要借助 `background-size` 控制大小, 而且角度可以随意设置。

这里需要注意: 使用 repeating-linear-gradient() 实现渐变时, 用法与 linear-gradient() 有一点点不同。repeating-linear-gradient() 必须明确指定每一个颜色的范围值, 而 linear-gradient() 可以适当省略, 详解如下:

如: 实现一个简单的黄蓝渐变, 渐变范围为容器中间60%区域。

效果图:

![简单渐变效果图][15]

代码示例:

```
使用 linear-gradient() 实现(可简写):
background: linear-gradient(#fb3 20%, #58a 80%);
或者:
background: linear-gradient(#fb3, #fb3 20%, #58a 80%);
或者:
background: linear-gradient(#fb3, #fb3 20%, #58a 80%, #58a 100%);

使用 repeating-linear-gradient() 实现(必须写明每一个颜色范围值):
background: repeating-linear-gradient(#fb3, #fb3 20%, #58a 80%, #58a 100%);
```

**其他条纹背景以及缺角背景的实现**

效果图:

![效果图][16]

代码示例:
```
图一:
background: linear-gradient(0, rgba(200, 0, 0, 0.5) 50%, transparent 0), 
            linear-gradient(90deg, rgba(200, 0, 0, 0.5) 50%, transparent 0);
background-size: 20px;

图二:
background: linear-gradient(0, rgba(200, 0, 0, 0.5) 1px, transparent 0),
            linear-gradient(90deg, rgba(200, 0, 0, 0.5) 1px, transparent 0);
background-size: 20px;

图三:
background: linear-gradient(0, #fff 1px, transparent 0), 
            linear-gradient(90deg, #fff 1px, transparent 0),
            linear-gradient(0, #fff 4px, transparent 0), 
            linear-gradient(90deg, #fff 4px, transparent 0), #58a;
background-size: 20px, 20px, 40px, 40px;


图四:
background: linear-gradient(-125deg, #fff 15px, #58a 0);

图五:
background: linear-gradient(125deg, #fff 15px, #58a 0), 
            linear-gradient(-125deg, #fff 15px, #58a 0);
background-size: 50% 100%;
background-position: left, right;
background-repeat: no-repeat;

图六:
background: linear-gradient(125deg, #fff 15px, #58a 0), 
            linear-gradient(-125deg, #fff 15px, #58a 0),
            linear-gradient(45deg, #fff 15px, #58a 0), 
            linear-gradient(-45deg, #fff 15px, #58a 0);
background-size: 50% 50%;
background-position: top left, top right, bottom left, bottom right;
background-repeat: no-repeat;
```
### 径向渐变 radial-gradient( )

第一组参数用来指定渐变的类型[shape]、渐变的半径长度[size]、以及圆心的位置[position]。 

shape 指定渐变的类型 circle[圆形渐变] 和 ellopse[椭圆形渐变] ;

size 半径长度为具体的长度值, 其中椭圆形渐变的半径长度可以用百分比。

也可以用以下四种指定半径长度:
    closest-side：半径长度为从圆心到离圆心最近的边
    closest-corner：半径长度为从圆心到离圆心最近的角
    farthest-side：半径长度为从圆心到离圆心最远的边
    farthest-corner：半径长度为从圆心到离圆心最远的角

position 确定圆心的位置, 值必须跟在 at 后。如果提供2个参数，第一个表示横坐标，第二个表示纵坐标；如果只提供一个，第二值默认为50%，即center 位置可以是具体的长度也可以是百分比。另外也可以用方位表示。横坐标可取的方位值有left、center、right, 纵坐标可取的方位值有top、center、bottom。

注意: 当渐变类型为 circle[圆形渐变] 时, 只能指定一个size值, 即直径; 当渐变类型为 ellopse[椭圆形渐变] 时, 需要指定两个个size值, 即水平半径, 垂直半径。

为实现渐变, 还需要至少定义两个颜色结点, 每个颜色节点可由两个参数组成, [颜色值 位置值, 颜色值 位置值, ...], 其中颜色值为必填项, 位置值可为长度, 也可以是百分比, 非必填项。

如: `radial-gradient(red 30%, blue 80%);` 

各个参数之间只用逗号分隔。

简单的径向渐变如下图示例:

![径向渐变][17]

代码示例:

```
图一:
background: radial-gradient(#58A, #FB3)
图二:
background: radial-gradient(50px, #58A, #FB3)
图三:
background: radial-gradient(70px, #58A, #FB3, #e45b5a);

图四:
background: radial-gradient(ellipse 50px 70px, #58A, #FB3);
图五:
background: radial-gradient(ellipse 50px 70px at left top, #58A, #FB3);
图六:
background: radial-gradient(ellipse 50px 70px at 60px bottom, #58A, #FB3);
```

**径向渐变实现波点背景**

![波点背景][18]

代码示例:

```
图一:
background: radial-gradient(rgba(200, 0, 0, 0.5) 30%, transparent 0);
background-size: 40px;
图二:
background: radial-gradient(rgba(200, 0, 0, 0.5) 30%, transparent 0),
                  radial-gradient(rgba(200, 0, 0, 0.5) 30%, transparent 0);
background-size: 40px;
background-position: 0 0 , 20px 20px;
```

### repeating-radial-gradient( )

用重复的径向渐变创建图像。语法与radial-gradient()相同, 也可以实现一些有意思的效果, 如下图:

![环形背景][19]

```
background: repeating-radial-gradient(rgba(200, 0, 0, 0.5) 0, rgba(200, 0, 0, 0.5) 20px, transparent 0, transparent 40px);
```



  [7]: http://img.mukewang.com/589984d70001271f07540171.png
  [8]: http://img.mukewang.com/589985380001937c06850247.png
  [9]: http://img.mukewang.com/589985910001d7f306790251.png
  [10]: http://img.mukewang.com/589985d70001bef405070245.png
  [11]: http://img.mukewang.com/58998610000113e104590254.png
  [12]: http://img.mukewang.com/589986450001d6c804630253.png
  [13]: http://img.mukewang.com/589986710001d87e02310234.png
  [14]: http://img.mukewang.com/589986de0001d30e06700246.png
  [15]: http://img.mukewang.com/589987290001a56b02370233.png
  [16]: http://img.mukewang.com/5899877400012d1a06870501.png
  [17]: http://img.mukewang.com/589988520001d70206870510.png
  [18]: http://img.mukewang.com/589989050001e16004500256.png
  [19]: http://img.mukewang.com/58998ab80001a2b302330223.png