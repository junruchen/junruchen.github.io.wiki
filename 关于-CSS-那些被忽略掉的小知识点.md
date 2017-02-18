CSS: 层叠样式表(Cascading Style Sheets)

1、 IE盒子模型，标准盒子模型
```
  盒子模型包括：margin、border、padding、content。
  IE盒子模型的content区域包含border和padding。
  如果页面顶部不加上doctype声明，各个浏览器会按照自己的模式解析，如IE会使用IE的盒子模型，firefox则使用标准盒子模型。
```
2、选择器
```
  id选择器，class选择器，标签选择器，属性选择器，伪类选择器，后代选择去[div p]，子代选择器[div>p]，兄弟选择器[选择后面所有兄弟h1 ~ p, 选择相邻兄弟h1 + p]

  可继承属性：与基本的样式设计有关的，如 字体颜色、字体大小、背景颜色、行高等等

  不可继承属性：与盒子模型相关、position相关的，如float、border、padding、width、height等等
```
3、css权重，优先级
```
  优先级：
      !important > id > class > tag；
      !important的优先级比内联优先级高；
      同权重: 内联样式表（标签内部）> 嵌入样式表（当前文件中）> 外部样式表（外部文件中）。

  权重计算：
      第一等［1000］：内联样式；
      第二等［100］：ID选择器；
      第三等［10］：类选择器，伪类选择器，属性选择器；
      第四等［1］：标签选择器，伪元素选择器

  伪类：用于向某些选择器添加特殊的效果，如：:link :active，（在原有的元素上添加类别）伪类的效果可以通过添加一个实际的类来达到
  伪元素：用于将特殊的效果添加到某些选择器，如：:after :before，（添加新元素后加以标识）伪元素的效果需要通过添加一个实际的元素才能达到 
```
4、居中
```
  普通元素水平居中（已知宽）：
  margin： 0 auto；
  
  绝对定位absolute元素居中：
      1、（已知宽高）借助 left/top 和 margin-left/margin-top
      2、使用 top:50%, left:50%, transform: translate(-50%, -50%)  translate百分比是相对于自身宽度高度
      3、flex布局
```
5、position各个值的定位原点
```
  absolute：绝对定位，相对第一个值不是static的元素定位
  relative：相对定位，相对其正常位置定位
  fiexd：固定定位，相对浏览器窗口
  static：默认值，无定位
  inherit：继承父级position值
```
6、display值介绍
```
  block：块类型，可设置宽高，换行展示
  inline：行内类型，不可设置宽高，同行展示
  inline-block：默认宽度为元素宽度，可设置宽高，同行展示
  none：像行内元素类型一样显示
  table：块级表格
  list-item：像块类型元素一样显示，并添加样式列表标记
  inherit：继承父级
```