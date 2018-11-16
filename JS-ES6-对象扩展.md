#### 1、属性初始化与对象方法简写，属性名可计算
属性简写
```
const name = 'ming'
let obj = {name}
// 等同于
let obj = {name: name}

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
#### 2、对象方法的name属性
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