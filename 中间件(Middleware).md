# 介绍
实际上vig里有很多固定的中间件，这里主要介绍自定义的中间件的使用。

在这个版本的中间件中，我们还没有区分中间件的位置，但是随着新版本的发布，中间件的位置将会更加的多样化，从而更好的对`Web直线`的结果进行控制。


# 编写方式

## 常规的写法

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
   put: [async () => {}, async () => {}, ... , async () => {}]
}
...
});

```

2. 写在handler文件夹

创建如下的文件夹：

```sh
\-
|---middlewares
|   |---get.ts
|   |---post.ts
|   |---put.ts
```

然后在对应的文件里放上返回函数或者数组即可。

3. express 中间件在 vig里的使用

```js
import { promisify } from "bluebird";
import * as middleware from "express-middleware";

import { VBase, VHandler } from "vig";

const base = new VBase();

const handler = new VHandler({
...
middlewares: {
   // 返回函数
   get: base.toAsync(middleware, middleware),
   post: base.toAsync(middleware, middleware),,
   /// 返回数组
   put: [async () => {}, async () => {}, ... , async () => {}]
}
...
});

```

## 可阻止执行的中间件

通常中间件都是不返回的，但是如何你在中间件里返回了布尔值：false，那么vig就会中断执行，完成整个`Web直线`的执行。

```js
const handler = new VHandler({
...
middlewares: {
   // 可退出中间件
   get: async(req, res, scope) {
     ...
     // 执行到这里，会让整个请求退出
     return false;
     ...
   },
   post: async(req, res, scope) {
   },
   /// 返回数组
   put: [async () => {}, async () => {}, ... , async () => {}]
}
...
});

```

