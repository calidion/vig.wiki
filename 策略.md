策略就是对于用户访问能力的控制。
就是我们通常所说的权限管理。
策略在vig里面是独立存在的。
它存放在独立的目录里，并要求唯一的文件名。

## 基本规则

1. 文件名在同一个服务器策略内必须唯一
2. 可以是函数，也可以是字符，当字符标注时，对应全局的策略

示例：

表示要求用户登录的策略的文件名是这样的：
```
isLogin.js
```
那么策略就需要这样写

```js
polices: {
  get: function(req, res, next) {
    if (error) {
      return next(false)
    }
    next(true);
  }，
  post: 'isLogin'
}
```