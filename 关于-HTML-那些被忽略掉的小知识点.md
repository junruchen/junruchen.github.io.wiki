HTML: 超文本标记语言(HyperText Markup Language)

1、 Doctype的用法、作用；标准模式和兼容模式的区别；HTML5可以只写<!DOCTYPE HTML>的原因
```
  Doctype位于文档第一行，<html>标签之前。用来指定浏览器解析文档的标准。

  标准模式：standard mode, 结构排版以及js运作都采用浏览器的最高标准执行；
  兼容模式：quirks mode, 页面以宽松向后兼容的模式呈现，模拟老版本的行为以防止站点无法工作。
  
  HTML5不基于SGML，所以不需要引用DTD，但是还需要DOCTYPE来规范浏览器的行为；
  SGML：Standard Generalized Markup Language 标准通用标记语言
  DTD：Document Type Definition  文档类型定义
```
2、 HTML5新特性；新特性、移除的元素；兼容性问题；如何区分
```
  不基于SGML，主要是关于图像、存储等功能的增加。

  新特性：
        绘图：canvas
        媒介标签：audio video
        表单：新控件，如：calendar、date、time、email、url、search
        结构标签，比如 article、footer、header、nav、section等
        存储：对本地离线存储的更好的支持。localStorage，长期存储，关闭浏览器数据不丢失。
        新的技术webworker, websocket, Geolocation;
  移除的元素：
        纯表现的元素：basefont，big，center，font, s，strike，tt，u;
        对可用性产生负面影响的元素：frame，frameset，noframes；

  兼容性处理[针对IE9以下版本]：
        可以采用document.createElement("newName");添加新的标签元素，并为这个元素赋上默认样式；
        也可以使用框架
          <!--[if lt IE 9]>
            <script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script>
          <![endif]-->

  区分HTML与HTML5：
         查看doctype写法，有无HTML5新特性
```
3、什么是html语义化，为什么要html语义化，实现html语义化
```
  html语义化：根据内容的结构化，选择合适的标签，即用正确的标签做正确的事。

  为什么要实现html语义化：
        1. 便于开发者维护与优化；
        2. 在没有css的情况下，也能呈现很好的代码结构，便于阅读；
        3. 利于SEO，搜索引擎的爬虫依赖于HTML标记来确定上下文和各个关键字的权重；
        4. 方便设备解析，盲人设备，移动设备等

  实现html语义化：尽可能少用没有含义的标签，如：span；应该准确使用语义样式标签，如 strong em, 但不能滥用, 如果不能确定时首选使用自然样式标签，如 b i。
    
```
4、cookies，sessionStorage 和 localStorage
```
  cookies数据会在浏览器与服务器之间来回传递，且每次http请求时，在可选条件允许的情况下，每个请求中都将cookies数据返回至服务器。
  不会发送cookie的情况：expires过期情况下；非Set-Cookie中设置的domain域名；与Set-Cookie中设置的path不匹配。
  要注意的是只有在domain选项核实完毕之后才会对path属性进行比较。path属性的默认值是发送Set-Cookie消息头所对应的URL中的path部分。

  存储大小：
      cookies 最大为4k;
      sessionStorage和localStorage 比cookies大的多，一般可以达到5M甚至更多。 
  存储时间：
      cookies 根据设置的过期时间而定;
      sessionStorage 关闭浏览器数据自动删除；
      localStorage 存储永久，关闭浏览器数据也不会丢失，除非主动删除数据。
```
5、label标签
```
  为input元素定义标注。用户选择该标签时，浏览器将焦点转移到和该标签关联的表单元素上。
```
6、浏览器内核
```
  内核分两部分：渲染引擎和JS引擎，JS引擎越来越独立，内核就倾向于只指渲染引擎。
  常见内核：
      Trident内核：IE,MaxThon,TT,The World,360,搜狗浏览器等。［又称MSHTML］ -ms-
      Gecko内核：Netscape6及以上版本，FF,MozillaSuite/SeaMonkey等          -moz-
      Presto内核：Opera7及以上。［Opera内核原为：Presto，现为：Blink;］      -o-
      Webkit内核：Safari,Chrome等。 ［ Chrome的：Blink（WebKit的分支）］    -webkit-
```
6、DOM文档加载的顺序
```
解析HTML结构。
加载外部脚本和样式表文件。
解析并执行脚本代码。
DOM树构建完成。//DOMContentLoaded
加载图片等外部文件。
页面加载完毕。//load
```