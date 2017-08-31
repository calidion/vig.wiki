文件上传功能是非常重要的功能，但是也是比较占用处理的时间。
所以需要谨慎的使用，以免避免框架的性能。

所以在vig里基于URL路由并且分离的情况下，可以让上传的数据处理完全与其它的数据处理中间件完全分开，提高整体框架的情况。

vig提供了最简单的文件上传功能。它是基于body的处理的。


# vig文件上传

```js
   var handler = new VHandler();
    handler.set({
      urls: ["/file"],
      bodies: {
        post: {
          file: true
        }
      },
      routers: {
        post: async (req, res) => {
          // filefieldname是上传过来的文件字段名
          // files是上传的文件数组，所有的上传文件都是以数组形式生成，通常取第一个即可。
          const files = await req.storage("filefieldname");
          const file = files[0];
        }
      }
     });
```