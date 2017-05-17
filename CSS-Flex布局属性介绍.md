### Flex布局
* `display: flex;` ：将对象作为弹性伸缩盒展示，用于块级元素，webkit内核浏览器应增加前缀 `display: -webkit-flex;`
* `display: inline-flex;` ：将对象作为弹性伸缩盒展示，用于行内元素，webkit内核浏览器，应增加前缀：`display: -webkit-inline-flex;`

注意：flex布局只能兼容IE11及以上版本浏览器

示例的dom结构：
```
<div class="box"> <!--容器-->
  <div class="item">1</div> <!--子项-->
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```
基础样式设计：
```
.box {
  width: 200px;
  height: 200px;
  background-color: #58a;
}
.item {
  width: 50px;
  height: 50px;
  background-color: #fb3;
}
```
### Flex 作用于Box容器上的6个属性介绍
**1、flex-direction**
用于指定Flex主轴的方向，继而决定 Flex子项在Flex容器中的位置

取值：row | row-reverse | column | column-reverse
* row：默认值，表示水平方向从左到右排列
* row-reverse：与row相反
* column：表示垂直方向从上到下排列
* column-reverse：与column相反

`flex-direction`四种取值的效果图如下：

![row.png](http://upload-images.jianshu.io/upload_images/1500315-ae4221ba84201761.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/400)
![column.png](http://upload-images.jianshu.io/upload_images/1500315-0f557e69efb8d339.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/400)

**1、flex-wrap**
用于指定Flex子项是否换行
取值：nowrap | wrap | wrap-reverse
* nowrap：默认值，表示不换行，Flex子项可能会溢出
* wrap：表示换行，溢出的Flex子项会被放到下一行
* wrap-reverse：表示反方向换行

`flex-direction`四种取值的效果图如下：

![wrap.png](http://upload-images.jianshu.io/upload_images/1500315-7d21694a786b11b6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/800)

从示例图中不难发现，换行以后两行之间产生了很大的间距，不要着急，在后面介绍的 `align-content` 属性可以很好的解决这个问题。







### Flex 作用于Item子项上的属性介绍