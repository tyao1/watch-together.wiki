# 前言
要完成这个插件，一个必要条件就是能够获得用户对于播放器的各种操作（播放、暂停、跳转进度、调整音量）等等。
而这需要能够将自定义的代码注入到原有的html5播放器代码之中。这一步非常的有趣。

# 查看源代码
在播放按钮节点上加上断点，然后代码跳转到播放器源代码界面，

![](https://ooo.0o0.ooo/2016/09/03/57ca8d9481545.png)

Unuglify之后发现，Bilibili的源代码由webpack打包，（没有去掉注释啊）突然想起来之前看过一个注入JS到Facebook网页的文章，随搜之：

[Facebook sixth sense](http://kirszenberg.com/facebook-sixth-sense) 非常有趣的一篇文章，但是Facebook打包用的貌似不是Webpack，并没有暴露require方法，参考价值不大。

我们要做的，是能够修改，播放对象的prototype，那么就要找到webpack代码的入口！


![直接操作播放器](https://ooo.0o0.ooo/2016/09/03/57ca92679fe42.png)

原来以为是一项艰难的工作，不过搜索了一下发现直接把播放器对象初始化到了 window.player里，那么直接修改原函数就行了……

那么事情就简单了，目前就需要做以下两件事：

1、由于bilibili默认加载的是flash播放器，所以要注入到点击html播放器的事件当中，当html播放器从网络载入完成后，执行下一步操作

2、修改原来的播放器的各种函数，让我们能够第一时间获取到用户对播放器进行的操作，以进行客户端之间同步的操作！

其实并不是！ window.player只是暴露出来的部分函数，而真正点击按钮产生的操作，另有函数之行。

经过仔细察看，webpack打包出来的代码完好的封装到一个闭包当中去了，没法读去其中的内容，虽然一无所获，倒是把webpack打包后的代码结构看清楚了。。

但是追溯到加载bilibiliPlayer.min.js的代码，其中`window.palyer = new bilibiliPlayer(a)` 

尝试直接在这一步初始化之前，直接修改暴露出来的bilibiliPlayer!

![成功](https://ooo.0o0.ooo/2016/09/03/57cae04b85994.png)

然后再点击播放按钮，发现已经被正确修改了，这下终于可以正常的获得用户的操作了！！！！

# Chrome插件的准备
整体使用之前fork修改的框架，不过在inject进页面的部分有了较大的修改

- 单独打包inject.bundle.js
- 直接以script标签的方式将JS注入进页面的script标签中（只有这样才能操作原网页的`window`，否则`window`为Chrome插件自己的)（原先实现的方案为注入一小段JS进网页的script，用来直接解析运行从插件传给网页的函数，但是和bilibili的交互比较复杂繁多，这样做显然不合适）
- 在上述改动进行后，原先插件的connect,和message的发送和监听，对于浏览的页面来说，已经变成了外部的了（因为JS是直接从网页内载入，网页内运行了）这样需要在`connect`和`sendMessage`的时候需要加上插件的id，而在background页面的监听中，则需要额外监听`onConnectExternal`和`onMessageExternal`才能正确的和植入页面的JS之间传递信息。但是`postMessage`不需要额外处理。另外需要修改mainefest.json, 参考[这里](https://gist.github.com/johnschimmel/fad562a4352e93353a91)

