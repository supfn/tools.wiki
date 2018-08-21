## 事件与事件流

事件是与浏览器或文档交互的瞬间，如点击按钮，填写表格等，它是JS与HTML之间交互的桥梁。

DOM是树形结构，如果同时给父子节点都绑定事件时，当触发子节点的时候，这两个事件的发生顺序如何决定?这就涉及到事件流的概念，它描述的是页面中接受事件的顺序。

事件流有两种：

- 事件冒泡：从下往上的传播方式。事件从`target`逐渐向上传播到`window`。
- 事件捕获：与事件冒泡相反。事件是由`window`向下传播到`target`。

## 事件模型

### DOM0级事件处理

又称为原始事件模型，在该模型中，事件不会传播，即没有事件流的概念。事件绑定监听函数比较简单, 有两种方式:

#### 1. 添加在html结构中的事件
```html
<div id="div1" onclick="alert('append click event in html')"> </div>
```
点击div1之后弹出 append click event in html；其实在html结构中添加的事件也属于DOM0级事件。

#### 2. 通过JS代码指定属性值
```
<div id="div1"></div>
<script>
    var dom1 = document.getElementById('div1');
    dom1.onclick = function(){alert(' first dom0 ')};
    dom1.onclick = function(){alert(' second dom0 ')};
</script>
```
点击div1之后只弹出 second dom0；说明DOM0级事件后面赋值的事件会覆盖掉前面的
如果在div中在加 `onclick="alert('append click event in html')`, 代码如下：
```html
<div id="div1" onclick="alert('append click event in html')"> </div>
<script>
    var dom1 = document.getElementById('div1');
    dom1.onclick = function(){alert(' first dom0 ')};
    dom1.onclick = function(){alert(' second dom0 ')};
</script>
```
点击div后 仍然只弹出second dom0， 说明在html中添加的点击事件处理程序也被覆盖。
实际上 dom1.onclick 等价于html结构中div标签中的`onclick=""`; 
 
### DOM2级事件处理

属于W3C标准模型，现代浏览器(除IE6-8之外的浏览器)都支持该模型。在该事件模型中，一次事件共有三个过程:

- 事件捕获阶段(capturing phase)。事件从`window`一直向下传播到目标元素, 依次检查经过的节点是否绑定了事件监听函数，如果有则执行。
- 事件处理阶段(target phase)。事件到达目标元素, 触发目标元素的监听函数。
- 事件冒泡阶段(bubbling phase)。事件从目标元素冒泡到`window`, 依次检查经过的节点是否绑定了事件监听函数，如果有则执行。

绑定事件监听的方式如下:

```javascript
addEventListener(eventType, handler, useCapture)
```
移除事件监听的方式如下:

```javascript
removeEventListener(eventType, handler, useCapture)
```

useCapture表示该事件的响应顺序,默认值为false。
- true：事件捕获：表示在捕获阶段调用事件处理程序。
- false：事件冒泡：表示在冒泡阶段调用事件处理程序。

关于事件冒泡和捕获在后面再举出实例代码。

使用addEventListener添加事件不会被覆盖也不会覆盖dom0级事件，如下：
```html
<div id="div1" onclick="alert('append click event in html')"> </div>
<script>
    var dom1 = document.getElementById('div1');
    var handle = function () {
        alert('dom2 event handle');
    };
    dom1.onclick = function(){alert(' first dom0 ')};
    dom1.onclick = function(){alert(' second dom0 ')};
    dom1.addEventListener("click", function(){alert(' first dom2 ')}, false);
    dom1.addEventListener("click", handle, false);
</script>
```
点击div1时弹出 second dom0、first dom2 、dom2 event handle ，dom0级绑定的最后一个事件覆盖了前面所有的dom0级事件，
而绑定的两个dom2级事件都存在,并且先执行dom0级事件在执行dom2级事件。
 
使用removeEventListener移除事件，传入的参数与添加处理程序时addEventListener使用的参数相同。
这也意味着事件处理程序为匿名函数的无法移除，如下所示：
```html
<div> </div>
<script>
    var dom1 = document.getElementById('div1');
    var handle = function () {
        alert('event handle');
    };
    dom1.addEventListener("click", function(){alert(' first dom2 ')}, false);
    dom1.addEventListener("click", function(){alert(' second dom2 ')}, false);
    dom1.addEventListener("click", handle, false);
    dom1.removeEventListener("click", handle, false);    
    dom1.removeEventListener("click", function(){alert(' second dom2 ')}, false);
</script>
```
点击div1依次弹出 first dom2 、second dom2

### 关于事件冒泡和捕获的代码实例：

```html
<div id="div1">
    <div id="div2">
        <div id="div3">
            <div id="div4"></div>
        </div>
    </div>
</div>
<script>
    var html = document.getElementsByTagName('html')[0];
    var body = document.getElementsByTagName('body')[0];
    var dom1 = document.getElementById('div1');
    var dom2 = document.getElementById('div2');
    var dom3 = document.getElementById('div3');
    var dom4 = document.getElementById('div4');
    window.addEventListener("click", function(){alert('window')}, false);
    document.addEventListener("click", function(){alert('document')}, true);
    html.addEventListener("click", function(){alert('html')}, false);
    body.addEventListener("click", function(){alert('body')}, true);
    dom1.addEventListener("click", function(){alert('div1')}, false);
    dom2.addEventListener("click", function(){alert('div2')}, true);
    dom3.addEventListener("click", function(){alert('div3')}, false);
    dom4.addEventListener("click", function(){alert('div4')}, false);
   /* 
    addEventListen 添加的第三个参数true则是事件捕获,不添加或false则为事件冒泡，
    由事件源dom4元素 --> 父元素dom3 --> 爷爷元素dom2 --> ... --> body --> html --> document --> window  执行事件处理程序 
    若从事件源dom4元素到window 有存在事件捕获的绑定事件 ，
    则事件从window到事件源dom4 依次执行完设置为true的捕获事件 
    再从事件源dom4到window执行完其他未设置为true的冒泡事件。
    */
    //如上述代码 点击div4依次弹出 document body div2 div4 div3 div1 html window
</script>
```

注意：IE8及更早IE版本，Opera7.0及其更早版本不支持 addEventListener() 和 removeEventListener() 方法。
对于这类浏览器版本可以使用 attachEvent() 方法来添加事件，detachEvent() 方法来移除事件句柄
 
## 事件对象
在触发dom事件的时候都会产生一个事件对象event，下面列出了 2 级 DOM 事件标准定义的属性与方法。

### 属性：
- bubbles：返回布尔值，表示事件是否冒泡。
- cancelable：返回布尔值，表明是否可以取消事件的默认行为。
- currentTarget：返回注册该事件的元素。
- eventPhase：返回事件传播的当前阶段。1表示捕获阶段，2表示处于目标，3表示冒泡阶段。
- target：返回触发此事件的元素。
- timeStamp：返回事件发生时的时间戳.
- type：返回事件类型。

### 方法：

- initEvent()：初始化新创建的 Event 对象的属性。
- preventDefault()：取消事件默认行为，如果cancelable为true，则可以使用这个方法。
- stopPropagation()：取消事件冒泡，如果bubbels为true，则可以使用这个方法。

```html
<div id="div1"> </div>
<script>
    var dom1 = document.getElementById('div1');
    dom1.addEventListener("click",function(event){
        console.log(event.type);
         //输出： click
        console.log(event.target);
         //输出：<div id="div1"> </div>
    });
</script>
 
<div><a></a></div>
<script>
    dom_div.addEventListener("click",fun_div)
    dom_a.addEventListener("click",fun_a)
    /* 
    点击a时触发fun_a 由于事件冒泡再触发fun_div  
    在fun_a的末尾添加event.stopPropagation()
    阻止事件冒泡 则div中的click事件fun_div无效
    */
</script>

<a href="http://www.baidu.com"></a>
<script>
dom_a.addEventListener("click",function(event){}) 
/* 
    点击之后a会跳转到百度 在回调函数中添加event.preventDefault()
    阻止事件默认行为 点击之后不会跳转
*/
</script>
```
 
## 事件委托：
利用冒泡的原理，把事件加到父级上，触发执行效果。可以提高性能，新添加的元素还会有之前的事件。

```html
<ul id="ul">
    <li>aaaaaaaa</li>
    <li>bbbbbbbb</li>
    <li>cccccccc</li>
</ul>
<button id="btn">add li</button>
<script>
    window.onload = function () {
        var oUl = document.getElementById("ul");
        var aLi = oUl.getElementsByTagName("li");
        var btn = document.querySelector("#btn");
        oUl.onmouseover = function (ev) {
            var ev = ev || window.event;
            var target = ev.target || ev.srcElement;
            if (target.nodeName.toLowerCase() == "li") {
                target.style.background = "red";
            }
        };
        oUl.onmouseout = function (ev) {
            var ev = ev || window.event;
            var target = ev.target || ev.srcElement;
            if (target.nodeName.toLowerCase() == "li") {
                target.style.background = "";
            }
        };
        var count = 0;
        btn.onclick = function () {
            count++;
            var li = document.createElement('li');
            li.innerHTML = 'new count ' + count;
            oUl.appendChild(li);    
            //点击之后新增的li元素 onmouseover 和 onmouseout 依然有效    
        }
    }
</script>
```

 