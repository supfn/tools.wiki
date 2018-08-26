## Node模块加载机制

### 模块分类
1. 原生(核心)模块：指的 lib 目录下排除 `lib/internal` 文件下的模块，在Node.js源代码编译的时候编译进了二进制执行文件，它们被预置在 Node 中。
2. 内部模块：指的是 `lib/internal` 文件夹下的模块，这些模块仅仅供 Node.js 核心的内部使用，不能被外部使用。
3. 文件模块：动态加载
    - .js：通过fs模块同步读取js文件，并编译执行。
    - .node：通过C/C++进行编写的Addon，通过process.dlopen方法进行加载。
    - .json：通过fs模块同步读取json文件，调用JSON.parse解析加载。

### 模块加载流程图

![image](https://github.com/supfn/tools/blob/master/wiki_images/node/module/load-module.png)

##### 注意

假如要加载http模块(原生模块)，尽管在目录lib下存在http.js文件，`require('http')`都不会从这个文件中加载，而是从原生模块中加载。

```
// lib/internal/bootstrap_node.js   line 58
NativeModule._source = process.binding('natives');
```


### 源码执行流程

```javascript
// 0. node运行入口文件，进程直接调用到runMain静态方法。
// lib/internal/bootstrap_node.js 
Module.runMain()

//1.  lib/module.js 
Module._load(process.argv[1], null, true)

//2. lib/module.js 
var filename = Module._resolveFilename(request, parent, isMain);

//3. lib/module.js 
var module = new Module(filename, parent);

//4. lib/module.js 
tryModuleLoad(module, filename);

//5. lib/module.js 
module.load(filename);

//6. lib/module.js 
module._compile(internalModule.stripBOM(content), filename);

//7. 对js文件内容进行头尾包装 
// lib/module.js 
var wrapper = Module.wrap(content);

//8. lib/internal/bootstrap_node.js 
NativeModule.wrap = function(script) {
    return NativeModule.wrapper[0] + script + NativeModule.wrapper[1];
  };
NativeModule.wrapper = [
    '(function (exports, require, module, __filename, __dirname) { ',
    '\n});'
  ];
  
/* 9. 
通过vm原生模块的runInThisContext方法执行,类似eval
只是具有明确上下文，不污染全局，返回为一个具体的function对象。
最后传入module对象的exports，require方法，module，文件名，目录名作为实参并执行。
*/
// lib/module.js 
  result = compiledWrapper.call(this.exports, this.exports, require, this,
                                  filename, dirname);
```


### 模块包装器

```javascript
(function(exports, require, module, __filename, __dirname) {
    // 模块的代码实际上在这里
});
```
它提供了一些看似全局的但实际上是模块特定的变量

1. **require**:  `Module.prototype.require`
    - ==require.main==：`process.mainModule`，主模块，即用node运行的入口文件模块。
    - ==require.cache==：`Module._cache`，被引入过的模块将被缓存在这个对象中。从此对象中删除键值对将会导致下一次 require 重新加载被删除的模块。注意不能删除 native addons（原生插件），因为它们的重载将会导致错误。

    - ~~require.extensions：Module._extensions~~
    - ==require.resolve(request, options)==：`Module._resolveFilename(request, mod, false, options)`
    - ==require.resolve.paths(request)==：`Module._resolveLookupPaths(request, mod, true)`
2. **exports**： `module.exports`，当前文件模块的导出
3. **__filename**: `module.filename`，当前文件的绝对路径
4. **__dirname**: `path.dirname(__filename)`
5. **module**：`module`，当前文件模块


### 文件路径查找


```javascript
// filename : log_module.js
console.log(JSON.stringify(module, null, 4));
```

```shell
node log_module.js  
```

```
// result:
{
    "id": ".",
    "exports": {},
    "parent": null,
    "filename": "/Users/peakleo/WebstormProjects/self/node_action/module/log_module.js",
    "loaded": false,
    "children": [],
    "paths": [
        "/Users/peakleo/WebstormProjects/self/node_action/module/node_modules",
        "/Users/peakleo/WebstormProjects/self/node_action/node_modules",
        "/Users/peakleo/WebstormProjects/self/node_modules",
        "/Users/peakleo/WebstormProjects/node_modules",
        "/Users/peakleo/node_modules",
        "/Users/node_modules",
        "/node_modules"
    ]
}
```


`module.paths`的生成规则为：从当前文件目录开始查找`node_modules目录`；然后依次进入父目录，查找父目录下的`node_modules`目录；依次迭代，直到根目录下的`node_modules`目录。

除此之外还有一个全局`module path`，是当前`node执行文件`的相对目录`../../lib/node`。如果在环境变量中设置了`HOME`目录和`NODE_PATH`目录的话，整个路径还包含`NODE_PATH`和`HOME`目录下的`.node_libraries`与`.node_modules`。其最终值大致如下：

```javascript
[
    NODE_PATH，
    HOME/.node_modules，
    HOME/.node_libraries，
    execPath/../../lib/node
]
```

整个文件查找流程： 

```javascript
// lib/module.js 

// line-530
paths = Module._resolveLookupPaths(request, parent, true);
 
// line-534 
// look up the filename first, since that's the cache key.
var filename = Module._findPath(request, paths, isMain);

```
如果require绝对路径的文件，查找时不会去遍历每一个node_modules目录，其速度最快。其余流程如下：
  1. 从module path数组中取出第一个目录作为查找基准。
  2. 直接从目录中查找该文件，如果存在，则结束查找。如果不存在，则进行下一条查找。
  3. 尝试添加.js、.json、.node后缀后查找，如果存在文件，则结束查找。如果不存在，则进行下一条。
  4. 尝试将require的参数作为一个包来进行查找，读取目录下的package.json文件，取得main参数指定的文件。
  5. 尝试查找该文件，如果存在，则结束查找。如果不存在，则进行第3条查找。
  6. 如果继续失败，则取出module path数组中的下一个目录作为基准查找，循环第1至5个步骤。
  7. 如果继续失败，循环第1至6个步骤，直到module path中的最后一个值。
  8. 如果仍然失败，则抛出异常。
  

#### 整个查找流程：

  ![image](https://github.com/supfn/tools/blob/master/wiki_images/node/module/find-path.jpg)

### NPM 包结构

JavaScript缺少包结构，CommonJS致力于改变这种现状，于是定义了[包的结构规范](http://wiki.commonjs.org/wiki/Packages/1.0)。而NPM的出现则是为了在CommonJS规范的基础上，实现解决包的安装卸载，依赖管理，版本管理等问题。require的查找机制明了之后，我们来看一下包的细节。

一个符合CommonJS规范的包应该是如下这种结构：
- 一个package.json文件应该存在于包顶级目录下
- 二进制文件应该包含在bin目录下。
- JavaScript代码应该包含在lib目录下。
- 文档应该在doc目录下。
- 单元测试应该在test目录下。


由上文的require的查找过程可以知道，Node.js在没有找到目标文件时，会将当前目录当作一个包来尝试加载，所以在package.json文件中最重要的一个字段就是main。而实际上，这一处是Node.js的扩展，标准定义中并不包含此字段，对于require，只需要main属性即可。但是在除此之外包需要接受安装、卸载、依赖管理，版本管理等流程，所以CommonJS为package.json文件定义了如下一些必须的字段：

- name：包名，需要在NPM上是唯一的。不能带有空格。
- description：包简介。通常会显示在一些列表中。
- version：版本号。一个语义化的版本号（[semver](http://semver.org/)），通常为x.y.z。该版本号十分重要，常常用于一些版本控制的场合。
- keywords：关键字数组。用于NPM中的分类搜索。
- maintainers：包维护者的数组。数组元素是一个包含name、email、web三个属性的JSON对象。
- contributors：包贡献者的数组。第一个就是包的作者本人。在开源社区，如果提交的patch被merge进master分支的话，就应当加上这个贡献patch的人。格式包含name和email。 如：

```
"contributors": [{
    "name": "Jackson Tian",
    "email": "mail @gmail.com"
	}, {
    "name": "fengmk2",
    "email": "mail2@gmail.com"
}],
```

- bugs：一个可以提交bug的URL地址。可以是邮件地址，也可以是网页地址。
- licenses：包所使用的许可证。例如：

```
"licenses": [{
    "type": "GPLv2",
    "url": "http://www.example.com/licenses/gpl.html",
}]
```

- repositories：托管源代码的地址数组。
- dependencies：当前包需要的依赖。这个属性十分重要，NPM会通过这个属性，帮你自动加载依赖的包。

除了前面提到的几个必选字段外，我们还发现了一些额外的字段，如bin、scripts、engines、devDependencies、author。这里可以重点提及一下scripts字段。包管理器（NPM）在对包进行安装或者卸载的时候需要进行一些编译或者清除的工作，scripts字段的对象指明了在进行操作时运行哪个文件，或者执行拿条命令。如下为一个较全面的scripts案例：

```
"scripts": {
    "install": "install.js",
    "uninstall": "uninstall.js",
    "build": "build.js",
    "doc": "make-doc.js",
    "test": "test.js",
}
```
如果你完善了自己的JavaScript库，使之实现了CommonJS的包规范，那么你可以通过NPM来发布自己的包，为NPM上5000+的基础上再加一个模块。

```
npm publish <folder>
```

命令十分简单。但是在这之前你需要通过npm adduser命令在NPM上注册一个帐户，以便后续包的维护。NPM会分析该文件夹下的`package.json`文件，然后上传目录到NPM的站点上。用户在使用你的包时，也十分简明：

```
npm install <package>
```

甚至对于NPM无法安装的包（因为某些奇怪的网络原因），可以通过github手动下载其稳定版本，解压之后通过以下命令进行安装：

```
npm install <package.json folder>
```

只需将路径指向`package.json`存在的目录即可。然后在代码中`require('package')`即可使用。

更多NPM使用技巧可以参见 [这里](https://github.com/supfn/tools/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8NPM%E6%9D%A5%E7%AE%A1%E7%90%86Node) 


### Node.js模块与Browser端模块的异同

通常有一些模块可以同时适用于Node&Browser，但是在浏览器端通过script标签的载入JavaScript文件的方式与Node.js不同。Node.js在载入到最终的执行中，进行了包装，使得每个文件中的变量天然的形成在一个闭包之中，不会污染全局变量。而浏览器端则通常是裸露的JavaScript代码片段。所以为了解决前后端一致性的问题，类库开发者需要将类库代码包装在一个闭包内。以下代码片段抽取自著名类库`underscore`的定义方式。

```javascript
(function () {
    // Establish the root object, `window` in the browser, or `global` on the server.
    var root = this;
    var _ = function (obj) {
            return new wrapper(obj);
        };
    if (typeof exports !== 'undefined') {
        if (typeof module !== 'undefined' && module.exports) {
            exports = module.exports = _;
        }
        exports._ = _;
    } else if (typeof define === 'function' && define.amd) {
        // Register as a named module with AMD.
        define('underscore', function () {
            return _;
        });
    } else {
        root['_'] = _;
    }
}).call(this);
```

首先，它通过`function`定义构建了一个闭包，将`this`作为上下文对象直接`call`调用，以避免内部变量污染到全局作用域。续而通过判断`exports`是否存在来决定将局部变量`_`绑定给`exports`，并且根据`define`变量是否存在，作为处理在实现了[`AMD`](http://wiki.commonjs.org/wiki/Modules/AsynchronousDefinition)规范环境下的使用案例。仅只当处于浏览器的环境中的时候，`this`指向的是全局对象（window对象），才将`_`变量赋在全局对象上，作为一个全局对象的方法导出，以供外部调用。
所以在设计Node&Browser通用的JavaScript类库时，都有着以下类似的判断：

```javascript
if (typeof exports !== "undefined") {
    exports.EventProxy = EventProxy;
} else {
    this.EventProxy = EventProxy;
}
```
即，如果`exports`对象存在，则将局部变量挂载在`exports`对象上，如果不存在，则挂载在全局对象上。