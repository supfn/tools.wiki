js 是基于原型编程的一门语言，要得到一个对象，不是通过实例化类，而是找到一个对象作为原型并克隆它。

下面来模拟new运算的过程：

```javascript
function P(name){
    this.name = name
}

P.prototype.getName = function(){
    return this.name
};

objFactory = function(){
    var obj = new Object();
    var Constructor = [].shift.call(arguments);
    obj.__proto__ = Constructor.prototype;
    var ret = Constructor.apply(obj, arguments);
    return typeof ret === 'object' ? ret : obj
};

var a = objFactory(P, 'sunny');

console.log(Object.getPrototypeOf(a) === P.prototype); // true

console.log(a instanceof P); // true

console.log(a.constructor === P); // true
```

`new Constructor()` 运算实现步骤：

1. 基于`Object`新建一个空对象`obj`
2. 将空对象`obj`的原型`__proto__`指向`Constructor.prototype`
3. 将`this`绑定到空对象`obj`上执行`Constructor`
4. 根据执行`Constructor`的`return`结果`ret`是否对象类型，来决定返回`ret`还是对象`obj`