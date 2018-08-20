## 缓存规则解析

HTTP缓存有多种规则，根据是否需要向服务器发起请求分为两类

- 强制缓存（本地缓存）200 from cache
- 对比缓存（协商缓存）304 not modified

强制缓存如果生效，不需要再和服务器发生交互，而对比缓存不管是否生效，都需要与服务端发生一次交互。

两类缓存规则可以同时存在，强制缓存优先级高于对比缓存，也就是说，当命中强制缓存规则时，如果缓存生效，直接使用缓存，不再执行对比缓存规则。


### 已存在缓存数据时，仅基于强制缓存，请求数据的流程如下：

#### 强制缓存规则下，缓存命中

![](https://github.com/supfn/tools/blob/master/wiki_images/net/browser_http_cache/1.png)

#### 强制缓存规则下，缓存未命中

![](https://github.com/supfn/tools/blob/master/wiki_images/net/browser_http_cache/2.png)

### 已存在缓存数据时，仅基于对比缓存，请求数据的流程如下：

#### 对比缓存规则下，缓存命中

![](https://github.com/supfn/tools/blob/master/wiki_images/net/browser_http_cache/3.png)

#### 对比缓存规则下，缓存未命中

![](https://github.com/supfn/tools/blob/master/wiki_images/net/browser_http_cache/4.png)

## 强制缓存

在没有缓存数据的时候，浏览器向服务器请求数据时，服务器会将数据和缓存规则一并返回，缓存规则信息包含在响应header中。

对于强制缓存来说，响应header中会有两个字段来标明失效规则 `Expires/Cache-Control` 使用chrome的开发者工具，可以很明显的看到对于强制缓存生效时，网络请求的情况。

#### Expires（绝对时间）

`Expires`的值为服务端返回的到期时间，即下一次请求时，请求时间小于服务端返回的到期时间，直接使用缓存数据。

不过Expires 是HTTP 1.0的东西，现在默认浏览器均默认使用HTTP 1.1，所以它的作用基本忽略。

另一个问题是，到期时间是由服务端生成的，但是客户端时间可能跟服务端时间有误差，这就会导致缓存命中的误差。

所以HTTP 1.1 的版本，使用Cache-Control替代。

#### Cache-Control（相对时间）

Cache-Control 是最重要的规则。常见的取值有private、public、no-cache、max-age，no-store，默认为private。

- private: 客户端可以缓存
- public: 客户端和代理服务器都可缓存（前端的同学，可以认为public和private是一样的）
- max-age=xxx: 缓存的内容将在 xxx 秒后失效
- no-cache: 需要使用对比缓存来验证缓存数据（后面介绍）
- no-store: 所有内容都不会缓存，强制缓存，对比缓存都不会触发


Response Header Example:

```http
Cache-Control: public, max-age=86400
Connection: keep-alive
Content-Length: 639
Content-Type: text/html; charset=UTF-8
Date: Wed, 27 Jun 2018 18:06:29 GMT
ETag: W/"27f-164403a2dc0"
Expires: Fri, 06 Jul 2018 15:03:44 GMT
Last-Modified: Wed, 27 Jun 2018 07:51:52 GMT
```

上例中的缓存时间为86400秒（1天）也就是说，在1天内再次请求这条数据，都会直接获取缓存数据库中的数据，直接使用。

没懂的话，我们换通俗一点的话来说一遍。当客户端第一次访问资源的时候，服务端在返回资源内容的同时也返回了 `Expires: Fri, 06 Jul 2018 15:03:44 GMT`

服务端告诉浏览器： 你Y的先把这个文件给我缓存起来，在这个过期时间之前，这个文件都不会变化了，你下次需要这个文件的时候，你就不要过来找我要了，你就去缓存中拿就好了，又快又好。

浏览器回答说：诺。

于是在第二次又要访问这个资源的时候，并且访问的日期在 `Fri, 06 Jul 2018 15:03:44 GMT` 之前，浏览器就不去服务器那边获取文件了，自己从缓存数据库中取。

但是呢，浏览器毕竟是在客户端的，客户端的时间可是不准确的，用户可以随着自己的喜好修改自己机器的时间，比如我把我机器的时间调成  `Sun, 16 Oct 2018 05:43:03 GMT` ，那么呢？我的浏览器就不会再使用缓存了，而每次都去服务器获取文件。于是，服务器怒了：给你个绝对时间，你由于环境被修改没法判断过期，那么我就给你相对时间吧。于是就返回了Cache-Control: max-age:600，浏览器你给我缓存个10分钟去。于是浏览器只有乖乖的缓存10分钟了。

但是问题又来了，如果服务器同时设置了Expires和Cache-Control怎么办呢？（不是闲的没事干，而是由于Cache-Controll是HTTP1.1中才有的）那么就是根据更先进的设置Cache-Control来为标准。

好了，现在有个问题，我有个文件可能时不时会更新，服务端非常希望客户端能时不时过来问一下这个文件是否过期，如果没有过期，服务端不返回数据给你，只告诉浏览器你的缓存还没有过期（304）。然后浏览器使用自己存储的缓存来做显示。这个就叫做条件请求。


## 对比缓存

对比缓存，顾名思义，需要进行比较判断是否可以使用缓存。浏览器第一次请求数据时，服务器会将缓存标识与数据一起返回给客户端，客户端将二者备份至缓存数据库中。

再次请求数据时，客户端将备份的缓存标识发送给服务器，服务器根据缓存标识进行判断，判断成功后，返回304状态码，通知客户端比较成功，可以使用缓存数据。

对于对比缓存来说，缓存标识的传递是我们着重需要理解的，它在请求header和响应header间进行传递，一共分为两种标识传递，接下来，我们分开介绍。

Request Header Example :

```http
If-Modified-Since: Thu, 28 Jun 2018 02:12:22 GMT
If-None-Match: W/"5b344532-89605"
```

Response Header Example - 304 Not Modified:

```http
Last-Modified: Thu, 28 Jun 2018 02:12:22 GMT
ETag: W/"5b344532-89605"
```

Response Header Example - 200 OK:

```http
Last-Modified: Thu, 28 Jun 2018 02:13:13 GMT
ETag: W/"4455b332-96085"
```

#### Last-Modified / If-Modified-Since

##### Last-Modified：

服务器在响应请求时，告诉浏览器资源的最后修改时间

##### If-Modified-Since：

再次请求服务器时，通过此字段通知服务器上次请求时，服务器返回的资源最后修改时间。

服务器收到请求后发现有头If-Modified-Since 则与被请求资源的最后修改时间进行比对。

若资源的最后修改时间大于If-Modified-Since，说明资源又被改动过，则响应整片资源内容，返回状态码200；若资源的最后修改时间小于或等于If-Modified-Since，说明资源无新修改，则响应HTTP 304，告知浏览器继续使用所保存的cache。


#### Etag / If-None-Match（优先级高于Last-Modified / If-Modified-Since）

第一次客户端访问资源的时候，服务端返回资源内容的同时返回了 `ETag: W/"4455b332-96085"`，代表该资源的唯一标识，如果修改了这个资源的话，这个`ETag`就会不一样了。

第二次客户端访问资源的时候，由于缓存中已经有了 `ETag` 为 `W/"4455b332-96085"` 的资源，客户端要去服务端查询这个资源是否更新，所以带上了 `If-None-Match: W/"4455b332-96085"`。如果服务端资源的`ETag` 还是 `W/"4455b332-96085"`，就返回304，不需要返回资源内容。如果不是的话，返回资源内容了。服务端就比较下Etag是否一致来看是返回304还是200。

#### 既有Last-Modified，何必Etag

HTTP1.1 中 `Etag` 的出现主要是为了解决几个 `Last-Modified` 比较难解决的问题：

- 一些文件也许会周期性的更改，但是他的内容并不改变(仅仅改变的修改时间)，这个时候我们并不希望客户端认为这个文件被修改了，而重新GET；
- 某些文件修改非常频繁，比如在秒以下的时间内进行修改，(比方说1s内修改了N次)，`If-Modified-Since` 能检查到的粒度是s级的，这种修改无法判断(或者说UNIX记录MTIME只能精确到秒)；
- 某些服务器不能精确的得到文件的最后修改时间。
  
这时，利用Etag能够更加准确的控制缓存，因为Etag是服务器自动生成或者由开发者生成的对应资源在服务器端的唯一标识符。


## 页面刷新 & 用户行为

通过对缓的影响分为三类：

- 地址栏回车/页面链接跳转/新开窗口/前进后退
- F5 刷新
- Ctrl+F5 强制刷新
    
假设对一个资源：

浏览器第一次访问，获取资源内容和 `Cache-Control: max-age:600，Last-Modified: Wed, 10 Aug 2013 15:32:18 GMT` 于是浏览器把资源文件放到缓存中，并且决定下次使用的时候直接去缓存中取了。

#### 地址栏回车/页面链接跳转/新开窗口/前进后退

强制缓存与比缓存都有效。浏览器发现缓存中有这个文件了，就不发送任何请求了，直接去缓存中获取展现。（最快）

#### F5 刷新

F5就是禁止强制缓存，但对比缓存仍有效，浏览器会发送一个请求，请求头带上如下字段：

Request Header:

```http
If-Modified-Since: Wed, 27 Jun 2018 07:51:52 GMT
If-None-Match: W/"27f-164403a2dc0"
```

服务器比对修改时间，如果发现这个文件在这个时间后没修改过，返回304。浏览器获取到304后就去缓存中获取资源了。

Response Header:

```http
ETag: W/"27f-164403a2dc0"
Last-Modified: Wed, 27 Jun 2018 07:51:52 GMT
```


##### Ctrl+F5 强制刷新

禁止强制缓存，禁止对比缓存。

发送的请求头不包含任何与缓存相关的字段。

`Pragma: no-cache` 是兼容 HTTP 1.0 不支持 `Cache-Control: no-cache`



