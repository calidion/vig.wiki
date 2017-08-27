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


