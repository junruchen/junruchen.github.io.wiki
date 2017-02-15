### 新增全局属性
* data-* 自定义数据属性，属性名中不要包含大写字母，如：```<p data-type=“content">内容</p>```
* hidden 隐藏
* spellcheck拼写验证［错误画红线］<textarea spellcheck=“true"></textarea>
* contenteditable 指定元素可编辑，如：```<p contenteditable=“true">内容</p>```
* draggable 指定元素可拖动，具体需结合ondragstart等属性来使用，如：
```
  <p draggable=“true">内容</p>
  
  简单的拖动效果实现：
    <div id="box" ondrop="drop(event)" ondragover="allowDrop(event)"></div> 
    <p draggable=“true" id="drag" ondragstart="drag(event)">拖动的内容</p>
  代码说明：
    1. 拖动数据：ondragstart指定了被拖动的数据
    function drag(event){
      event.dataTransfer.setData("Text",ev.target.id);
      //数据类型text，可拖动元素ID为drag
    }
    2. 放到何处： ondragover指定了在何处放置被拖动的数据
    function allowDrop(event){
      event. preventDefault( );
    }
    3. 放置： ondrop 放置时调用drop函数
    function drop(event){
      ev.preventDefault();
      var data=ev.dataTransfer.getData("Text");
      ev.target.appendChild(document.getElementById(data));
    }
```