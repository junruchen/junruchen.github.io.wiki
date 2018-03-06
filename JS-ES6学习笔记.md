**目录**
- let 与 const 命令
- 块级作用域

------
### let 与 const 命令
#### let命令
let命令用来声明变量，存在以下特性：
- 只在代码快内有效
- 不存在变量提升（var命令存在变量提升，即变量可在声明之前使用）
- 在同一作用域内不可重复声明
- 尽量避免暂时性死区(即避免在变量声明之前使用和获取该变量)

**暂时性死区**
> 在代码块内，使用let／const命令声明变量之前，该变量都是不可用的，这在语法上成为"暂时性死区"(temporal dead zone 简称 TDZ)。

如下面的代码，在tmp被声明之前使用，均会报错ReferenceError。
```
if (true) {
  // TDZ 开始
  tmp = 'abc'; // ReferenceError
  typeof tmp; // ReferenceError
  console.log(tmp); // ReferenceError

  let tmp; // TDZ 结束
  console.log(tmp); // undefined

  tmp = '123;
  console.log(tmp); // 123
}
```
暂时性死区也意味着`typeof`不再是一个百分之百安全的操作。

### 块级作用域
- ES5中存在`函数作用域`和`全局作用域`；且函数只能在全局作用域以及函数作用域中声明
- ES6中新增加了`块级作用域`；函数可在块级作用域中声明。