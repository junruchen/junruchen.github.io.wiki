### 新增属性
* sizes 定义链接属性的大小，只对rel="icon"起作用，宽度高度之间用x或者X分隔，如：
```
  <link src="demo.ico" rel="icon" sizes="20x20">
```
* base 为页面上所有的相对链接规定默认URL或默认目标，如：
```
  一个页面最多只能有一个base标签，且必须位于head标签内，最好放置在第一行。
  <base href="http://www.junru.com/images/" target="_blank">
  <body>
      <img src="demo.png">
      <a href="www.baidu.com">将在新窗口打开，因为base的target属性为_blank</a>
  </body>
```
* a 超链接，注意：如果没有href属性，则hreflang、media、rel、target、type不可用。
```
  新增属性：
    download：指定下载链接
    media：指定媒介类型
    type：指定MIME类型
```
* ol 有序列表，如：
```
  新增属性：
    reserved：倒叙
  <ol start="20" reversed>
    <li>one</li>
    <li>two</li>
    <li>three</li>
  </ol>
```
* style 内嵌样式，如：
```
  作用范围为父级下的所有元素。
  <div>
    <style>
      h1{color:red;}
      p{font-size:20px;}
    </style>
    <h1>标题</h1>
    <p>内容</p>
  </div>
```
* iframe  
```
  新增属性介绍：
    seamless：使iframe看起来是父文档的一部分，无边框，无边距
    srcdoc：指定页面中html内容展示在iframe中，src失效
    sandbox：禁止一些行为，禁止表单提交，禁止运行js脚本等，有四个参数可指定允许的操作。
```

iframe专题！！！