## HTML: 超文本标记语言(HyperText Markup Language)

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
7、DOM文档加载的顺序
```
解析HTML结构。
加载外部脚本和样式表文件。
解析并执行脚本代码。
DOM树构建完成。//DOMContentLoaded
加载图片等外部文件。
页面加载完毕。//load
```

## HTML5 标签
HTML5增加了主要增加了一些结构标签，媒体标签，表单标签以及一些功能性标签。

1、 结构标签
```
* section 定义文档中的节，如果章节，页眉页脚等，可与h1、h2等标签结合使用，表示文档结构 
* article 定义页面独立的内容区域，如一篇文章
* aside 定义页面的侧边栏内容
* header 定义文档的头部区域
* hgroup 对页面中一个内容区块的标题进行整合
* footer 定义页脚，如作者姓名、地址等
* nav 定义导航部分
* figure 定义独立的流内容，如图像、图标、照片、代码等
```
2、表单标签

需要注意兼容性问题，使用时需严格测试，大部分标签只有高版本浏览器支持。
```
* email 输入邮件地址，提交表单时会自动验证是否合法，如： <input type="email">
* url 输入url地址，提交表单时会自动验证是否合法，如： <input type="url">
* number 输入域为数字，如： 
  <input type="number" max="10">
  特有属性介绍：
      max：设定最大值
      min：设定最小值
      pattern：验证输入字段的模式
      required：不可为空
      step：规定合法的间隔

* range 包含一定范围内数字值的数字域
  <input type="range" min="1" max="10">
  特有属性介绍：
      max：设定最大值
      min：设定最小值
      step：规定合法的间隔

* date 从日期选择器中选择一个日期，如： <input type="date">
* datetime-local 从日期选择器中选择一个日期和时间，如： <input type="datetime-local">
* month 选择一个月份，如： <input type="month">
* week 选择一个周，如： <input type="week">
* search 搜索，如： <input type="search">
* color 颜色选取，可获取颜色相应的十六进制颜色值，如： <input type="color" value="#FFFFFF"> 
```
2、媒体标签
```
* video 定义视频，IE9+，目前只支持MP4、Ogg、WebM格式，如：
  <video src="movie.mp4" controls>您的浏览器不支持video标签</video>
  或者：
  <video width="320" height="240" controls>
      <source src="movie.mp4" type="video/mp4">
      <source src="movie.ogg" type="video/ogg">
      您的浏览器不支持video标签
  </video>
  属性介绍：
      src：视频URL
      autoplay：视频就绪后马上播放
      controls：向用户展示控件，如播放按钮
      height：定义播放器高度
      width：定义播放器宽度
      loop：是否循环播放
      muted：静音
      poster：值为URL，规定点击播放按钮前展示的图像 
      preload：视频在页面加载时就进行加载，并预备播放，如使用autoplay属性，则忽略该属性

* audio 定义音频，IE9+，目前只支持MP3、Ogg、Wav格式，如
  <audio src="music.mp4" controls>您的浏览器不支持audio标签</audio>
  或者：
  <video width="320" height="240" controls>
      <source src="music.mp3" type="audio/mp4">
      <source src="music.ogg" type="audio/ogg">
      您的浏览器不支持audio标签
  </video>  
  属性介绍：
      src：音频URL
      autoplay：视频就绪后马上播放
      controls：向用户展示控件，如播放按钮
      loop：是否循环播放
      muted：静音
      preload：视频在页面加载时就进行加载，并预备播放，如使用autoplay属性，则忽略该属性

* embed 定义嵌入的内容，可以是各种类型的内容，如插件、视频、音频等等
  <embed src="demo.swf" />
  属性介绍：
      src：内容URL
      hight：嵌入内容的高度
      width：嵌入内容的宽度
      type： 嵌入内容的MIME类型，如：application/x-shockwave-flash
      还有一些其它属性可以根据引入的内容类型来选择使用，如当引用内容为音频或视频时，可使用autoplay、loop、volume[音量调节]等属性。
```
4、新增其他功能标签
```
* mark 标记文本，IE9+，如：<mark>被标记文本</mark>
* progress 进度条，IE9+，如：<progress value＝"10" max="100"></progress>
* time 标记时间，方便搜索引擎搜索，IE9+，如：
  <time datetime="2016-02-14">情人节</time>
  还可以设置 pubdate 属性，来表示该时间为文档的创建时间，注意兼容性问题。

* ruby 注释，rt内为注释的内容，rp内为浏览器不支持时展示的内容
  <ruby>
      字
      <rt>zi</rt>
      <rp>当浏览器不支持时，展示内容</rp>
  </ruby>

* canvas 标签定义图形，比如图表和其他图像。该标签基于 JavaScript 的绘图 API
* command 定义命令按钮，如单选按钮、复选框或者按钮，兼容性极差，IE9支持
* details 用于描述文档或文档的某个部分的细节，类似于下拉列表，兼容性较差，chrome与Safari支持，如：
  <details>
      <summary>指定的标题，用户点击标题时展示下面的所有内容，内容可以是任何形式的内容</summary>
      <div>
          <p>内容描述</p>
      </div>
  </details>
  当增设open属性时，描述内容默认展示。
  <details open>
      <summary>指定的标题，用户点击标题时展示下面的所有内容，内容可以是任何形式的内容</summary>
      <div>
          <p>内容描述</p>
      </div>
  </details>

* dialog 定义对话框，如提示框，兼容性较差，chrome与Safari支持，如：
  <dialog>内容</dialog>
  当增设open属性时，对话框显示。
  <dialog open>内容</dialog>

* keygen 加密，新的web标准中已经废弃
* output 计算结果输出展示，IE不支持，如：
  属性介绍：
    name：定义唯一名称，提交表单时使用
    for： 计算中使用的元素
  <form oninput="x.value=parseInt(a.value)+parseInt(b.value)"> 
      0
      <input type="range" id="a" value="50">
      100+
      <input type="number" id="b" value="50">
      =
      <output name="x" for="a b"></output>
  </form>

* menu 菜单，目前主流浏览器不支持
```