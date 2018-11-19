- [1、属性初始化与对象方法简写](#object1)
- [2、支持属性名表达式](#object2)
- [3、对象方法的name属性](#object3)
- [4、遍历对象属性的所有方法与枚举顺序](#object4)
- [5、super关键字](#object5)

#### <a name="object1"></a>1、属性初始化与对象方法简写
属性简写
```
const name = 'ming'
let obj = {name}
// 等同于
let obj = {name: name}
```

```
function (a, b) {
    return {a, b}
}
// 等同于
function (a, b) {
    return {
        a: a,
        b: b
    }
}
```
方法简写
```
let obj = {
    sayHello: function() {
        return 'hello'
    }
}
// 简写：
let obj = {
    sayHello () {
        return 'hello'
    }
}
```
**注意**：方法名简写的好处是可以使用`super`关键字。
#### <a name="object2"></a>2、支持属性名表达式
注意：
- 属性名表达式与简写用法，不能同时使用。
- 属性名如果是一个对象，默认会转成字符串`[object Object]`

ES6支持在使用对象字面量方式定义对象时，可使用表达式作为属性名
```
let keyWord = 'key word'
let obj = {
    [keyWord] : '123'
}
console.log(obj[keyWord]) // 123
console.log(obj['key word']) // 123
```
还可以使用表达式定义方法名
```
let keyWord = 'key word'
let obj = {
    [keyWord](){
        return '123'
    }
}
console.log(obj[keyWord]()) // 123
console.log(obj['key word']()) // 123
```

#### <a name="object3"></a>3、对象方法的name属性
- 对于get与set，会在名称前加上`get|set`前缀
- 对于bind方法生成的函数，会在名称前加上`bound`前缀
- 对于构造函数生成的函数，会在名称前加上`anonymous`前缀
- 如果对象的方法是一个symbol值, name属性返回Symbol值的描述

```
const key1 = Symbol('description');
const key2 = Symbol();
let obj = {
  [key1]() {},
  [key2]() {},
};
obj[key1].name // "[description]"
obj[key2].name // ""
```

#### <a name="object4"></a>4、遍历对象属性的所有方法与枚举顺序

- for...in，循环遍历`自身`以及`继承`的所有可枚举属性，不包括Symbols；
- object.keys(obj)，返回一个包含`自身`所有可枚举属性的数组，不包含Symbols以及继承的属性；
- Object.getOwnPropertyNames(obj)，返回一个包含`自身`所有属性的数组，包括可枚举、不可枚举的属性，不包含Symbols；
- Object.getOwnPropertySymbols(obj)，返回一个包含`自身`所有Symbols属性的数组
- Reflect.ownKeys(obj)，返回一个包含`自身所有`的属性的数组，不区分是否是Symbols，是否可枚举。

**ES6中规定了枚举的顺序**
- 1、先遍历数字键，按照升序排序
- 2、再遍历字符串键，按照加入对象的顺序
- 3、遍历Symbols键，按照加入对象的顺序
**注意**：
- 明确规定会影响的有`Object.getOwnPropertyNames`和`Reflect.ownKeys(obj)`方法；
- 对于`for...in`，不同的浏览器行为不同，所以顺序不能明确，另外`object.keys(obj)`与`JSON.stringify()`方法均指明，枚举顺序与`for...in`相同。

**对于可枚举**
- for...in 循环，只可以遍历对象自身和继承的可枚举属性
- Object.keys()，返回自身所有可枚举的属性的键
- JSON.stringify()，只串行化对象自身可枚举的属性
- Object.assign()，只拷贝对象自身可枚举的属性，不包括访问器属性
- ES6中规定，所有calss原型的方法均不可枚举

#### <a name="object5"></a>5、super关键字