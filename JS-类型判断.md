## typeof
* 未定义、未初始化：返回`"undefined"`
* 布尔值：返回`"boolean"`
* 字符串：返回`"string"`
* 数值(包括NAN)：返回`"number"`
* 对象、null：返回`"object"`， `null`，表示空对象指针
* 函数：返回`"function"`
**注意**： `typeof`可以判断基本类型，无法判断对象的类型或者null

## instanceof
语法：`variable instanceof constructor`
如果变量是引用类型，可以使用instanceof判断，检测基本类型时，会返回false，如：判断person是否是object类型对象，`person instanceof Object`

## Object.prototype.toString
## constructor
## duck type
### 总结
* **typeof** 适合基本类型和function类型的检测，遇到null失效
* **instanceof** 适合自定义对象，也可以用来检测原生对象，在不同的iframe 和 window间检测时失效
* **{}.toString** 适合内置对象和基元类型，遇到null和undefined失效（IE678返回[object Obejct]）