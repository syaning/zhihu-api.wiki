# User

`api.user`主要进行用户相关的一些信息获取。一个用户的最基本信息包括：

- `name`：用户名
- `uname`：用户的个性域名
- `link`：用户主页链接，格式为：`https://www.zhihu.com/people/${uname}`
- `avatar`：用户头像
- `hash`：用户的唯一ID，是一个长度为32的字符串

### user(uname)

该方法用来创建一个User对象。参数可以是：

- 一个字符串，标示用户的`uname`
- 一个对象，其中必须有`uname`属性，其它属性可选

例如：

```javascript
var user1 = api.user('test')
var user2 = api.user({ uname: 'test' })
```