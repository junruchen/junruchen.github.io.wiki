**React Hooks** 是 React16.8 引入的新特性，支持在类组件之外使用 state、生命周期等特性。

**Vue Function-based API** 是 Vue3.0 最重要的 RFC (Requests for Comments)，将 2.x 中与组件逻辑相关的选项以 API函数 的形式重新设计。

目录：
- React Hooks
  - React Hooks是什么
  - useState Hook
  - useEffect Hook
  - React Hooks 引入的原因以及解决的问题 
  - React Hooks 原则及其背后的原理
- Vue Function-based API
  - 基本用法
  - 引入的原因以及解决的问题 
- React Hooks 与 Vue Function-based API 的对比

### React Hooks 

#### React Hooks 是什么？
引用官网的一段话：
>从概念上讲，React 组件更像是函数。而 Hooks 则拥抱了函数，同时也没有牺牲 React 的精神原则。Hooks 提供了问题的解决方案，无需学习复杂的函数式或响应式编程技术。

另外，Hooks 是100%向后兼容的，也是完全可选的。

React Hooks 提供了三个基础 Hook : `useState`、`useEffect`、`useContext`，其他 Hook 可参考[React Hooks API](https://zh-hans.reactjs.org/docs/hooks-reference.html)。

#### useState Hook
下面是一个实现计数器功能的类组件示例：
```javascript
import React from 'react';

class Example extends React.Component {
  constructor (props) {
    super(props)
    this.state = {
      count: 0
    }
  }

  render () {
    return (
      <div>
        <p>You clicked {this.state.count} times</p>
        <button onClick={() => this.setState({count: this.state.count + 1)}}>Click me</button>
       </div>
    )
  }
}
```
需求很简单，设定初始值为0，当点击按钮时，`count` 加 1。

当使用 useState Hook 实现上述需求时：
```javascript
import React, { useState } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```
其中 `useState Hook` 做了哪些事情呢？
1. 在调用 useState 方法时，定义了一个state变量count，它与类组件中的this.state功能完全相同。对于普通变量，在函数退出后即消失，而state中的变量会被 React 保留。
2. useState 方法只接收一个参数，那就是初始值。useState 方法一次只定义一个变量，如果想在state中存储两个变量，只需要调用两次 useState() 即可。
3. useState 的返回值是一个由 `当前state` 以及 `更新state的函数` 组成的数组。这也是采用 **数组解构** 方式来获取的原因。

在使用 Hook 实现的示例中，会发现 useState 让代码更加简洁了：
- 获取state：类组件中使用 `this.state.count` ，而使用了 useSatet Hook 的函数组件中直接使用 `count` 即可。
- 更新state：类组件中使用 `this.setState()` 更新，函数组件中使用 `setCount()` 即可。

这里可能会有几个疑问：
- React 怎么知道 useState 对应哪一个组件？因为 React 是单线程的，在 useState 调用时，它只能在唯一一个组件的上下文中。
- 如果一个组件内有多个 useState，那 useState 又是如何知道哪一次调用返回哪一个state呢？这是由 `Hooks规范` 决定的，本文的最后会对这个问题进行详细解释。

#### useEffect Hook

在讲 `useEffect` 之前，先讲一下 React 的副作用。

在 React 中，数据获取、订阅或者手动修改DOM等操作，均被称为 '副作用'，或者 '作用' 。
 
而 useEffect 就是一个 Effect Hook ，为函数组件添加操作副作用的能力，可以把它看作是类组件中的`componentDidMount`、`componentDidUpdate`、`componentWillUnmount`三个周期函数的组合。

下面是一个关于订阅的例子：
```javascript
import React from 'react';

class Example extends React.Component {
  constructor (props) {
    super(props)
    this.state = {
      isOnline: null
    }
  }

  componentDidMount() {
    ChatAPI.subscribeToFriendStatus(
      this.props.friend.id,
      this.handleStatusChange
    );
  }

  componentDidUpdate(prevProps) {
    // 当 friend.id 变化时进行更新
    if (prevProps.friend.id !== this.props.friend.id) {
      // 取消订阅之前的 friend.id
      ChatAPI.unsubscribeFromFriendStatus(
        prevProps.friend.id,
        this.handleStatusChange
      );
      // 订阅新的 friend.id
      ChatAPI.subscribeToFriendStatus(
        this.props.friend.id,
        this.handleStatusChange
      );
    }
  }

  componentWillUnmount() {
    ChatAPI.unsubscribeFromFriendStatus(
      this.props.friend.id,
      this.handleStatusChange
    );
  }

  handleStatusChange = (state) => {
    this.setState({
      isOnline: status.isOnline
    });
  }

  render () {
    return (
      if (this.state.isOnline === null) {
        return 'Loading...';
      }
      return this.state.isOnline ? 'Online' : 'Offline';
    )
  }
}
```
从上述的代码中不难发现，存在一定的重复代码，逻辑不得不拆分在三个生命周期内部。另外由于类组件不会默认绑定 this ，在定义 `handleStatusChange` 时，还需要为它 `绑定this`。

这里补充一点，对于类组件，需要**谨慎**对待 JSX 回调函数中的 `this`，类组件默认是不会绑定 this 的，下面提供几种绑定 this 的方法：
1. 通常的做法是将事件处理函数声明为 class 中的方法，如：constructor内部 `this.handleClick = this.handleClick.bind(this)`
2. 在 onClick 内部使用箭头函数， 如：`onClick={e=>this.handleClick(id, e)}`，注意：该方法在每次渲染时都会创建不同的回调函数。在大多数情况下，没什么问题，但如果该回调函数作为 prop 传入子组件时，这些组件可能会进行额外的重新渲染。
3. 在 onClick 内部使用 bind 绑定， 如：`onClick={this.handleClick.bind(this, e)}`
4. 使用 class fields 绑定：如：`handleClick = (e) => {}`

这也是 React 引入 Hooks 的其中一个原因。

下面让我们看一下 useEffect Hook 是如何实现上述需求的：
```javascript
import React, { useState, useEffect } from 'react';

function Example(props) {
  const [isOnline, setIsOnline] = useState(null);

  useEffect(() => {
    ChatAPI.subscribeToFriendStatus(props.friend.id, handleStatusChange);
    return () => {
      ChatAPI.unsubscribeFromFriendStatus(props.friend.id, handleStatusChange);
    };
  }, [props.friend.id]);

  render () {
    return (
      if (this.state.isOnline === null) {
        return 'Loading...';
      }
      return this.state.isOnline ? 'Online' : 'Offline';
    )
  }
}
```
在上述例子中，你可能会对 useEffect Hook 产生以下疑问：
1. useEffect 做了什么？首先，接收了一个函数，而 React 会保存这个函数(称为'effect')，并且在执行 DOM 更新后调用这个函数，即添加订阅。
2. `[props.friend.id]` 参数设置了什么？
    - 默认情况下，useEffect 接收一个函数作为第一个参数，在不设置第二个参数时，每一次渲染都会执行 effect，这有可能会导致性能问题。
    - 为了解决这个问题，可添加第二个参数，用来控制什么时候将会执行更新，这时候就相当于 `componentDidUpdate` 做的事情。
    - 如果想只运行一次 effect ，即仅在组件挂载和卸载时执行，第二个参数可传递一个空数组`[]`。
3. 在 useEffect 中为什么要返回一个函数呢？这是一个可选的操作，每一个 effect 都可以返回一个清除函数。在 React 中，有一些副作用是需要清除的，比如 监听函数、定时器等，这时候就需要为 effect 增加一个返回函数，React 会在组件卸载的时候执行清除操作。

Hooks 所提供的功能远不止这些，更多详细的介绍可以查阅[官网文档](https://reactjs.org/)。

#### React Hooks 引入的原因以及解决的问题

React Hooks 具体解决了什么问题呢？ React 为什么要引入这一特性呢？

主要有以下三点原因：
1. 在组件之间复用状态逻辑很困难。
    - React 并没有提供将可复用行为附加到组件的途径，一般比较常见的方法是采用 `render props` 和 `高阶组件` 解决。
    - React Hooks 支持 `自定义Hook`，可以将状态逻辑从组件中提出，使得这些逻辑可进行单独测试、复用，在**无需修改组件结构**的情况下即可实现状态逻辑复用。点击查看[自定义Hook使用说明](https://zh-hans.reactjs.org/docs/hooks-custom.html)。
2. 复杂组件变得难以理解。
    - 每个生命周期函数内部逻辑复杂、功能不单一，相互关联的需求被拆分在各个生命周期中，而不相关的代码却需要在同一个周期内部进行整合。
    - 为了解决这个问题，React Hooks 将组件中相互关联的部分拆分成更小的函数，引入了 `Effect Hook`，如上述 useEffect 的示例，正是解决了这个问题。
3. 难以理解的class。在使用类组件的过程中，必须理解 JavaScript 中 this 的工作方式，时刻需要提醒不能忘记事件处理函数的 this 绑定。而在 Hooks 函数组件中，不再需要担心 this 的绑定问题。

#### React Hooks 原则及其背后的原理
两条原则：
1. 只在最顶层使用 Hooks，不能在循环、条件或嵌套函数中调用 Hooks。这是为了保证 Hooks 在每一次渲染中都按照同样的顺序被调用

2. 只能在 React 的函数组件中或者 自定义Hook 中调用 Hooks。确保组件的状态逻辑在代码中清晰可见。

这两条原则让 React 能够在多次的 useState 和 useEffect 调用之间保持 hook 状态的正确。

每个组件内部都有一个`记忆单元格`列表。它们只不过是用来存储一些数据的 JavaScript 对象。当使用 useState() 调用一个 Hook 的时候，它会读取当前的单元格（或在首次渲染时将其初始化），然后把指针移动到下一个。这就是多个 useState() 调用会得到各自独立的本地 state 的原因。

---

### Vue Function-based API

首先提一下 Vue Function-based API 的升级策略。

Vue3.0目前还未发布(预计2019年发布)，vue官方提供了[Vue Function API](https://github.com/vuejs/vue-function-api)，支持Vue2.x版本使用组件**逻辑复用机制**。当3.0发布后，可无缝替换掉该库。

另外，Vue3.0计划发布两个不同版本：
- 兼容版本：同时支持新 API 和 2.x 的所有选项
- 标准版本：只支持新 API 和部分 2.x 选项

下面是一个基础例子：
```javascript
import { value, computed, watch, onMounted } from 'vue'

const App = {
  template: `
    <div>
      <span>count is {{ count }}</span>
      <span>plusOne is {{ plusOne }}</span>
      <button @click="increment">count++</button>
    </div>
  `,
  setup() {
    // reactive state
    const count = value(0)
    // computed state
    const plusOne = computed(() => count.value + 1)
    // method
    const increment = () => { count.value++ }
    // watch
    watch(() => count.value * 2, val => {
      console.log(`count * 2 is ${val}`)
    })
    // lifecycle
    onMounted(() => {
      console.log(`mounted`)
    })
    // expose bindings on render context
    return {
      count,
      plusOne,
      increment
    }
  }
}
```

#### Vue Function-based API 引入的原因及解决的问题

引入的原因，借用官方推出的一段话：
> 组件 API 设计所面对的核心问题之一就是如何组织逻辑，以及如何在多个组件之间抽取和复用逻辑。

其实也就是 React Hooks 引入时提到的：在组件之间复用状态逻辑很困难。

在Vue2.0中，有一些常见的逻辑复用模式，如：`Mixins`、`高阶组件`、`Renderless Components`，这些模式均或多或少的存在以下问题：
- 模版中的数据来源不清晰
- 命名空间容易冲突
- 性能问题，需要额外的组件实例嵌套来封装逻辑，带来不必要的性能开销等

Function-based API 受React Hooks 的启发，提供一个全新的逻辑复用方案，且不存在上述问题。

### React Hooks 与 Vue Function-based API 的对比
两者均具有基于函数提取和复用逻辑的能力。

React Hooks 在每次组件渲染时都会调用，通过隐式地将状态挂载在当前的内部组件节点上，在下一次渲染时根据调用顺序取出。而 Vue 的 setup() 每个组件实例只会在初始化时调用一次 ，状态通过引用储存在 setup() 的闭包内。这也是vue不受调用顺序限制的原因。

参考文档：
- [React Hook 官方文档](https://react.docschina.org/docs/hooks-intro.html) 
- [Vue Function-based API RFC](https://zhuanlan.zhihu.com/p/68477600) 

关于 React Hooks 更多原理的介绍，可参考[没有设计就是最好的设计](https://mp.weixin.qq.com/s/968ukIjEhhEOeLD5SQoKaw)