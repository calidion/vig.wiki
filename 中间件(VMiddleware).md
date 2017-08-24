vig的中间件分为两层：

1.全局层中间件

2.局部层中间件

一般鼓励使用局部层中间件，这样不会影响到全局的请求；可以提高整体框架的性能。

同时中间件是可以共享的。

在vig里编写中间件的方式是：

1. 直接写在handlers

```js
const handler = new VHandler({
...
middlewares: {
   // 返回函数
   get: async(req, res, scope) {
   },
   post: async(req, res, scope) {
   },
   /// 返回数组
   put: [new Promise(), new Promise(), ... , ]
}
...
});

```

2. 写在handler文件夹

创建如下的文件夹：

```
\-
|---middlewares
|   |---get.ts
|   |---post.ts
|   |---put.ts
```

然后在对应的文件里放上返回函数或者数组即可。
