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
* input标签新增属性
```
  新增属性：
    autocomplete：是否启动自动完成功能；
    autofocus：页面加载时自动获取焦点；
    height：设置type＝image的高度；
    width：设置type＝image宽度；
    required：必填；
    placeholder：提示文字；
    pattern：指定输入格式，如pattern="[0-9]";
    multiple：允许多个值；
    list：引用包含输入字段的预定义选项的 datalist；
    max：规定输入字段的最大值；
    maxlength：规定输入字段中的字符的最大长度。
    min：最小值
    form：input 元素所属的一个或多个表单，值必须是form_id；
    formaction：可以覆盖form的action属性；
    formenctype：覆盖表单的 enctype 属性；
    formmethod：覆盖表单的 method 属性；
    formnovalidate：覆盖表单的 novalidate 属性，如果使用该属性，则提交表单时不进行验证。
    formtarget：覆盖表单的 target 属性。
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
* script  
```
  新增属性介绍：
    async：规定异步执行脚本（仅适用于外部脚本）
```
  script标签async与defer属性的区别(蓝色：js脚本加载的时间；红色：js脚本执行的时间；绿色：html解析的时间)：

![示例图](http://upload-images.jianshu.io/upload_images/1500315-3321dd314dd75034.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)tt c c

1. 没有async与defer参数时，浏览器会立即加载并执行js脚本，按照文档的顺序依次执行；
2. defer：文档的加载与js脚本的加载同时执行，等文档所有元素解析完成后，DomContentLoaded事件触发致歉才执行js脚本
3. async： 文档与js脚本的加载与执行是并行进行的，即异步执行。