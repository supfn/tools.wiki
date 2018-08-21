### 单行文本溢出

```css
.inaline{
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}
```

### 多行文本溢出，合适WebKit浏览器或移动端（绝大部分是WebKit内核的）浏览器。


```css
.intwoline{
    display: -webkit-box !important;
    overflow: hidden;
    text-overflow: ellipsis;
    word-break: break-all;
    -webkit-box-orient: vertical;
    -webkit-line-clamp:2;
}
```
  1. display: -webkit-box; 必须结合的属性 ，将对象作为弹性伸缩盒子模型显示 。
  2. -webkit-box-orient 必须结合的属性 ，设置或检索伸缩盒对象的子元素的排列方式 。
  3. text-overflow: ellipsis;，可以用来多行文本的情况下，用省略号“…”隐藏超出范围的文本 。

###  未知图片水平垂直居中

1. after伪元素实现

```html
<div class="img-box">
    <img src="img/xx.png" />
</div>
<style>
.img-box{
    border:1px solid red;
    width: 300px;
    height: 300px;
    text-align: center;
    overflow: hidden;
    font-size: 0;
}
.img-box:after{
    content: "";
    height: 100%;
    display: inline-block;
    vertical-align: middle;
}
img{
    vertical-align: middle;
}
</style>
```

2. table-cell实现

```html
<!-- 实现1 -->
<div class="img-box">
    <a href="#">
        <img src="img/xx.png" />
    </a>
</div>
<style>
.img-box{
    display: table;
    border:1px solid red;
    width: 308px;
    height: 308px;
    overflow: hidden;
    text-align: center;
}
.img-box a{
    display: table-cell;
    vertical-align: middle;
    width: 300px;
    height: 300px;
}
</style>
```

```html
<!-- 实现2 -->
<div class="img-box">
 　　<img src="xx.jpg">
</div>
<style>
.img-box{
     width: 400px;
     height: 300px;
     border: 1px dashed #ccc;
     display: table-cell;
     vertical-align: middle;
     text-align: center;
 }
</style>

```

3. line-height 实现

```html
<!-- 实现1 -->
<div class="img-box">
   <img src="xx.jpg">
</div>
<style>
.img-box{
     width: 400px;
     height: 300px;
     border: 1px dashed #ccc;
     text-align: center;
     line-height:300px;
     font-size:0;
}
.img-box img{
    vertical-align:middle;
    border:1px solid #ccc;
}
</style>
```

```html
<!-- 实现2 -->
<div class="img-box">
     <p><img src="xx.jpg"></p>
</div>
<style>
 .img-box{
    width: 400px;
    height: 300px;
    border: 1px dashed #ccc;
    text-align: center;
 }
.img-box p{
    width:400px;
    height:300px;
    line-height:300px;
}
 .img-box p img{
    vertical-align:middle;
    border:1px solid #ccc;
}
</style>
```

### nth-child和 nth-of-type的区别

`ele:nth-of-type(n)`是指父元素下第n个ele元素

`ele:nth-child(n)`是指父元素下第n个元素且 这个元素为ele，若不是，则选择失败

```html
<ul class="demo">
    <p>zero</p>
    <li>one</li>
    <li>two</li>
</ul>
<!--
    .demo li:nth-child(2)选择的是<li>one</li>节点
    .demo li:nth-of-type(2)则选择的是<li>two</li>节点。
-->
```
n 可以是数字、关键词或公式:

1. odd 和 even 是可用于匹配下标是奇数或偶数的子元素的关键词（第一个子元素的下标是 1）。
2. 使用公式 (an + b)。描述：表示周期的长度，n 是计数器（从 0 开始），b 是偏移值

```css
p:nth-of-type(3n+0){
    background:#ff0000;
}
/* 在这里，我们指定了下标是3的倍数的所有p元素的背景色 */
```

### 盒模型

1. 标准盒模型：
与css3中的 `box-sizing：content-box` 属性类似, 设置的`width` = `content`部分的宽
2. IE下的盒模型：与css3中的 `box-sizing：border-box` 属性类似，将`padding`值与`border`值归纳与设置的`width`中,设置的`width`= `content`+`padding`+`border `


### css中几个属性的值为百分比的意义

1. `height`的值设置为百分比时值参照的是：它的首个设置了高度的祖先级块级元素的高度
2. `padding`、`margin`的值设置为百分比时参照的是：它的首个设置了宽度的祖先级块级元素的宽度

> 另外，在计算 Overflow 时，是将元素的内容区域（即 width / height 对应的区域）和 Padding 区域一起计算的。换句话说，即使将元素的 overflow 设置为 hidden，“溢出”到 Padding 区域的内容也会照常显示。
由此可以纯css实现高度与宽度成比例:

```html
<div class="wrap">
    <div class="inner"></div>
</div>

<style>
   .wrap{
       width: 200px;
   }
    .inner{
        width: 100%;
        height: 0;
        padding-bottom: 50%;
        background-color: red;
        overflow: hidden;
    }
</style>
```

### 使用`:not()`选择器来决定表单是否显示边框

先为元素添加边框
```css
/* 添加边框 */
.nav li {
  border-right: 1px solid #666;
}
```

为最后一个元素去除边框
```css
/* 添加边框 */
.nav li {
  border-right: 1px solid #666;
}
```

不过不要这么做，使用`:not()`伪类来达到同样的效果：
```css
.nav li:not(:last-child) {
  border-right: 1px solid #666;
}
```
当然，你也可以使用`.nav li + li`或者`.nav li:first-child ~ li`，但是`:not()`更加清晰，具有可读性。


### 逗号分隔列表

使列表的每项都由逗号分隔：
```css
ul > li:not(:last-child)::after {
  content: ",";
}
```
因最后一项不加逗号，可以使用 :not() 伪类。

==注意==：这一技巧对于无障碍，特别是屏幕阅读器而言并不理想。而且复制粘贴并不会带走CSS生成的内容,需要注意。


### 使用负的`nth-child`来选择元素

使用负的`nth-child`可以选择 1 至 n 个元素。

```css
li {
  display: none;
}

/* 选择第 1 至第 3 个元素并显示出来 */
li:nth-child(-n+3) {
  display: block;
}
```

或许你已经掌握了如何使用 :not()这个技巧，试下这个：

```css
/* 选择除前3个之外的所有项目，并显示它们 */
li:not(:nth-child(-n+3)) {
  display: none;
}
```

