Welcome to the vig wiki!

目前的底层web框架相对较多，有express, koa, restify, loopback等。

但是上层的框架相对较少。

并且都是基于MVC理论的。

而MVC理论并不是一个精细的理论。

所以我们在这里推会使用一个更加符合Web的框架理论或者原型。

同时放弃简单的MVC概念，我们在vig框架里采用的是更加细致的模型，并且主要关注C端。

但是因为C其实是非常复杂的，所以在vig中并不会有单独的类叫控制器，因为整个框架的内容就是围绕着控制器的，

所以整个框架并不会有控制器的定义，而是会有下面这些阶段的各类定义：

```
Requst => 中间件 => 安全/策略 => 条件判断 => 数据校验 => 路由管理 => 业务响应 => 业务处理 => 业务输出 => 输入处理（错误/数据渲染） => Response
```

#  特点或者优点

1. 性能超强

    经过测试，默认与基本框架的速度是一样的。而所有的中间件都是可选的，这样可以有效的提高框架的性能。

2. 代码简洁

   由于vig默认将代码复用放在非常重要的位置的，各类组件是可以基于字符给出，所以可以节约很多重复代码。

3. 刀片式处理方式

   vig的处理是基于配置的，当有配置时，才会触发相应的处理。从而不同路径上的处理是不一样的，可以有效的提高系统的吞吐能力

4. 架构优雅
   vig即有基础框架的性能，又具有大型框架的功能，并且还易于编写，有非常好的扩展性，兼容性。即支持新技术，又能完美的应对已有的技术。

5. 提倡业务模块化导向

   vig提倡以URL为业务基础，在URL上构筑业务能力，即一个性质的业务处理就是一个URL。

6. 精细化C端

   vig之前，C端总是通过一个简单的Controller来表达的。而实际上却忽略了Web业务与产品或者项目业务之间的差别。用一个非常简单的Controller来表达复杂的Web请求，以及业务处理，显然是不够的，是错误的。而vig试图将Controller精华准确化。并区分项目/产品业务的C端与Web的C端，并努力将Web的C端做好。

7. 组件化/微服务化

  vig的任何一个独立的业务都是可以直接拿过来使用的，或者组合使用。也就是说，任何一个URL的处理代码，可以轻松的组件出来一个新的服务器，同时可以被别的组件所调用。

8. 标准的错误处理

  通常现有的框架是不包括错误的统一定义与处理的，而vig提供了统一的处理，让你可以更好的处理错误，并统一输出格式。

9. 数据的统一校验

  vig的数据校验功能非常强大，可以很方便，而又很简单的对输入数据进行处理。并且还可以添加出错后的处理函数，从而不会影响到基本处理代码。让代码更加的优雅，简洁。

# Web基本的业务模型内容

对于现在常见的Web模型，他通常包括如下的内容：
1. 请求与返回（Request & Response）
2. 前端与后端（Frontend & Backend）
3. 数据库抽象与业务逻辑的连接（Database Design & Business Logic analystics）
4. 安全策略与权限管理（Security & Privileges）
5. 共享用户与单点登录（User Sharing & Autchenication)
6. 配置动态化与自动化( Configuration & Automation）
7. 标准化接口（API Standardization）
8. 模块化与独立化，可分布式化（Modulization，Indepency， Distribution）
9. 错误返回（Error Response)
10. 文件上传与云传输（Cloud File Distribution）

所以我们在设计这个框架时，将会着重关注以上的几点。
并努力的将这些核心内容接口化，标准化，从而方便迁移与升级。

# vig框架的原型
vig 框架的原型已经在forim框架有所体现。
但是vig未来会加强forim里的原型代码的模块化并且会适时的更新到forim上去验证。
forim项目地址：
https://github.com/calidion/forim/
原型代码地址：
https://github.com/calidion/forim/tree/master/lib/v2

# vig的现有组成

## 基础web框架
会优先选择express
项目地址：
http://expressjs.com/

## 错误标准
会使用errorable的错误规范
项目地址：
https://github.com/calidion/errorable

## api标准
目前称为egg api，不会考虑restful api，因为vig是偏向业务的Web框架，所以使用偏向于业务的egg api，而不是偏向资源的API。
未来egg api会修改为 vig api
项目地址：
https://github.com/calidion/egg

## 云存储
采用file cloud uploader
项目地址：
https://github.com/calidion/file-cloud-uploader

# 为什么要使用vig，而不直接使用sailsjs

sailsjs是一个很前卫的框架，但是sailsjs的集成度过高，不利用于Web业务的拆分。
同时因为nodejs本身的积累相对比较少，模块的成熟度并不高，因些有时候一个可替换能力是非常重要的。
所以vig会尽量优先考虑降低耦合性，目标将几大模块的接口进行标准化。
目前我们在使用sailjs的时候已经发现了很多因为集成度过度导致的问题，所以解耦合是这个框架的主要目标之一。
而vig项目的原因就是我们使用了sails框架，会受到sailsjs的束缚。

# 项目地址
https://github.com/calidion/vig
