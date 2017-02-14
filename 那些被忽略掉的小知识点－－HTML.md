1. Doctype的用法、作用；标准模式和兼容模式的区别；HTML5可以只写<!DOCTYPE HTML>的原因
```
  Doctype位于文档第一行，<html>标签之前。用来指定浏览器解析文档的标准。

  标准模式：standard mode, 结构排版以及js运作都采用浏览器的最高标准执行；
  兼容模式：quirks mode, 页面以宽松向后兼容的模式呈现，模拟老版本的行为以防止站点无法工作。
  
  HTML5不基于SGML，所以不需要引用DTD，但是还需要DOCTYPE来规范浏览器的行为；
  SGML：Standard Generalized Markup Language 标准通用标记语言
  DTD：Document Type Definition  文档类型定义
```