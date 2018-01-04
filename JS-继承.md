继承的目的：将父级【Super】的属性变成自己的属性，且实例之间不会互相影响；共用父级原型【Super.prototype】中的方法。

常用继承方式总结
* [构造函数方式继承](#way1)
  - [原型链与构造函数结合方法继承](#prototype)
  - [借助空对象](#null)
  - [拷贝](#copy)
* [非构造函数方式继承](#way2)
  - [深拷贝](#deepcopy)

## <a name="way1"></a>构造函数方式继承
### <a name="prototype"></a>原型链与构造函数结合方法继承
1）原型链的方式直接实现继承
```
function Super () {
  this.type = 'super'
  this.colors = ['red', 'blue', 'black']
}
function Child (name) {
  this.type = 'child'
  this.name = 'name'
}
Child.prototype = new Super()
Child.prototype.constructor = Child
var child1 = new Child('cat')
var child2 = new Child('dog')

// 问题一：引用类型值的原型属性会被所有实例共享，所以当其中一个修改时，其他实例也会接收到变化
child2.colors.push('pink')
console.log(child1.colors) // [ 'red', 'blue', 'black', 'pink' ]
console.log(child2.colors) // [ 'red', 'blue', 'black', 'pink' ]

// 问题二：没法向父级构造函数【Super】传递参数
```
2）构造函数的方式实现继承

使用call或者apply的方式获取到父级元素的属性和方法。
```
function Super () {
  this.type = 'super'
  this.colors = ['red', 'blue', 'black']
}
function Child (name) {
  Super.call(this)
  this.type = 'child'
  this.name = 'name'
}
var child = new Child('cat')

// 优势一：call或者apply的方式，可以传递参数，可以解决原型链中无法传递参数的问题
// 问题一：只能在父级构造函数中定义方法，所以函数无法复用
// 问题二：不能继承原型中的方法
```

3）使用原型链与构造函数相结合的方式实现继承
使用Super.call(this)将Super本身的属性绑定到Child中，就可以解决上述问题。
```
function Super () {
  this.type = 'super'
  this.colors = ['red', 'blue', 'black']
}
function Child (name) {
  Super.call(this)
  this.type = 'child'
  this.name = 'name'
}
Child.prototype = new Child()
var child1 = new Child('cat')
var child2 = new Child('dog')

child2.colors.push('pink')
console.log(child1.colors) // [ 'red', 'blue', 'black' ]
console.log(child2.colors) // [ 'red', 'blue', 'black', 'pink' ]
```





### <a name="null"></a>借助空对象
### <a name="copy"></a>拷贝

### <a name="way2"></a>非构造函数方式继承
### <a name="deepcopy"></a>深拷贝