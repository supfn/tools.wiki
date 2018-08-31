FPS 表示的是每秒钟画面更新次数。我们平时所看到的连续画面都是由一幅幅静止画面组成的，每幅画面称为一帧，FPS 是描述“帧”变化速度的物理量。

理论上说，FPS 越高，动画会越流畅，目前大多数设备的屏幕刷新率为 60 次/秒，所以通常来讲 FPS 为 60 frame/s 时动画效果最好，也就是每帧的消耗时间为 16.67ms。

## Chrome 开发者工具查看

打开 Chrome 开发者工具，勾选上 Show FPS meter，开启页面实时 Frame Rate (帧率) 观测及页面 GPU 使用率。

缺点

- 这个只能一次观测一到几个页面，而且需要人工实时观测
- 数据只能是主观感受，并没有一个十分精确的数据上报或收集


## requestAnimationFrame

MDN上的概述：

> window.requestAnimationFrame() 方法告诉浏览器您希望执行动画并请求浏览器在下一次重绘之前调用指定的函数来更新动画。该方法使用一个回调函数作为参数，这个回调函数会在浏览器重绘之前调用。

在页面重绘前，浏览器会执行传入 requestAnimationFrame 的入参函数，一般多用来实现连贯的逐帧动画。那我们基于 requestAnimationFrame 不就可以获得页面的绘制频率，计算出 FPS，而且浏览器支持情况也不错，示例代码如下：

```javascript
var RAF = window.requestAnimationFrame || window.webkitRequestAnimationFrame || (cb => setTimeout(cb, 16.67));

var frame = 0;
var lastTime = performance.now();
var lastFrameTime = performance.now();

var loop = function() {
    var now = performance.now();
    var fs = (now - lastFrameTime);
    var fps = Math.round(1000/fs);
    lastFrameTime = now;
    frame++;
    if (now > 1000 + lastTime) {
        var fps = Math.round( ( frame * 1000 ) / ( now - lastTime ) );
        // console.log(`${new Date()} 1S内 FPS：`, frame);
        console.log(`${new Date()} 1S内 FPS：`, fps);
        frame = 0;
        lastTime = now;
    }
    RAF(loop);
};

loop();
```

需要注意的是，这个方法计算的结果和真实的帧率肯定是存在误差的，因为它是将每两次主线程执行 javascript 的时间间隔当成一帧，而实际上一帧所消耗的时间为主线程加合成线程消耗的时间。

那是否有方法可以让我们分别取到 Render 主线程和 Compositor 合成线程的数据呢？答案是 [Frame Timing](http://wicg.github.io/frame-timing/)。


## Frame Timing

在介绍下面这种方法前，继续做一些基础知识的科普。

### Blink 内核早期架构

以 Chrome 浏览器内核 Blink 渲染页面为例。对早期的 Chrome 浏览器而言，每个页面 Tab 对应一个独立的 renderer 进程，Renderer 进程中包含了主线程和合成线程。早期 Chrome 内核架构：

![image](https://raw.githubusercontent.com/supfn/tools/master/wiki_images/web_performance/fps/blink-framework.jpg)

其中，主线程主要负责：

- Javascript 的计算与执行
- CSS 样式计算
- Layout 计算
- 将页面元素绘制成位图（paint），也就是光栅化（Raster）
- 将位图给合成线程

合成线程则主要负责：

- 将位图(GraphicsLayer 层)以纹理(texture)的形式上传给 GPU
- 计算页面的可见部分和即将可见部分（滚动）
- CSS 动画处理
- 通知 GPU 绘制位图到屏幕上

Chrome 浏览器渲染页面时，涉及了两个线程，Render 主线程和 Compositor 合成线程，且两个线程通过名为 Commit 的消息来保持同步，而每一帧消耗时间应该是包含两部分，Render 主线程消耗的时间和 Compositor 线程消耗的时间。典型的状态如下：

![image](https://raw.githubusercontent.com/supfn/tools/master/wiki_images/web_performance/fps/frame.png)

主线程 Commit 消息提交给合成线程，任务都在 16.66ms 内完成。当然，对于一些输入事件，比如滚动，是先转移给合成线程进行处理，然后通知给主线程，这样可以保证对用户的输入操作做及时的响应，同时，对于一些页面更新，如 CSS 动画和 CSS 滤镜，只需合成线程处理，而无需请求主线程，如下所示：

![image](https://raw.githubusercontent.com/supfn/tools/master/wiki_images/web_performance/fps/frame-no-main-commit.png)

当然，也有可能，主线程处理耗时较多，导致提交给合成线程的时间推迟到了下一帧，如下所示：

![image](https://raw.githubusercontent.com/supfn/tools/master/wiki_images/web_performance/fps/frame-long-running-main.png)

针对以上三种情况，那流畅性如何定义呢？就需要因地制宜，不同环境分别分析了。

对于滚动和 CSS 动画，由于不涉及主线程的影响，我们会更关心合成线程的绘制频率，而合成线程的绘制频率也反映了滚动和 CSS 动画的流程性。
 
对于 JS 帧动画而言，我们期望主线程和合成线程的消耗加起来到能在 16.66ms 内，且不丢帧。因此我们需要同时关注主线程的 Commit 频率和合成线程的绘制频率，并且我们期望每个主线程的 Commit 都对应唯一一个合成线程的绘制（保证不丢帧）。

### Frame Timing API
Frame Timing API 是 Web Performance Timing API 标准中的其中一位成员，目前还只是草案，暂时还没发现有浏览器支持，不过我们可以先实现，目前的 API 如下：

```javascript
var rendererEvents = window.performance.getEntriesByType("renderer");
var compositeEvents = window.performance.getEntriesByType("composite");
```
获取 Render 主线程和合成线程的记录，每条记录包含的信息基本如下：
```
{
	sourceFrameNumber: 120,
	startTime: 1342.549374253,
	duration: 10.654313323
}
```
每个记录都包括唯一的 Frame Number、Frame 开始时间以及持续时间。根据 duration 就可以知道该帧是否达到 16.66ms 的标准，同时根据单位时间记录数（Frame）的个数就能算出主线程或者合成线程每秒的帧率。

同时，对于主线程 Commit 给合成线程绘制的情况，可以根据唯一的 sourceFrameNumber 将 renderEvents 的记录和 compositeEvents 的记录做关联，得出每个主线程 Commit 所对应的合成线程绘制的次数，如前所说，这也是判断 JS 动画流程性的一个可检测指标