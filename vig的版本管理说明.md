vig 目前尚处于初级阶段，但是已经可以使用，功能已经经过验证。

但是我们不会采用SEMVER的形式进行版本管理，原因是SEMVER的版本管理存在严重的非现实主义。

就是SEMVER认为人类不会出错，并且从引入SEMVER的npm的大量问题来看，SEMVER是一个很失败的版本管理方案。

所以vig的版本管理将会走[Effective Versioning](https://github.com/calidion/effective-versioning)的方案。

它是对SEMVER的错误的理念的推翻，但是保留了SEMVER里实践出来的一些理念，比如保留基本版本规则：

```
MAJOR.MINOR.PACTH-(alpha|beta|rc)-NO
```

主要理念如下：

1. 主版本只反映重大的产品方向与架构的调整

2. 次版是小的功能增强主与小的结构调整

3. 补丁版主要是错误修复

4. 会保护API的稳定，但是不保证升级的必然稳定。

5. 不建议随意的升级版本，升级版本时需对自己的测试做完全的测试。
