# User

`api.user`主要进行用户相关的一些信息获取。一个用户的最基本信息包括：

- `name`：用户名
- `uname`：用户的个性域名
- `link`：用户主页链接，格式为：`https://www.zhihu.com/people/${uname}`
- `avatar`：用户头像
- `hash`：用户的唯一ID，是一个长度为32的字符串

### User(uname)

该方法用来创建一个User对象。参数可以是：

- 一个字符串，标示用户的`uname`
- 一个对象，其中必须有`uname`属性，其它属性可选

例如：

```javascript
var user1 = api.user('test')
var user2 = api.user({ uname: 'test' })
```

### user.detail()

获取用户的详细信息。返回值包含如下字段：

- `name`
- `uname`
- `link`
- `biology`：一句话介绍
- `weibo`：微博地址
- `avatar`
- `location`：所在地
- `business`：从事行业
- `gender`：性别
- `company`：雇主信息
- `position`：职位
- `school`：学校
- `major`：专业
- `description`：个人描述
- `hash`
- `agrees`：获得的赞同数
- `thanks`：获得的感谢数
- `asks`：提问数
- `answers`：回答数
- `posts`：文章数
- `collections`：收藏夹的数量
- `logs`：公共编辑数
- `followees`：关注了多少人
- `followers`：粉丝数
- `crawltime`：抓取时间

### user.profile()

获取用户的简要信息。返回值包含如下字段：

- `name`
- `uname`
- `link`
- `avatar`
- `gender`
- `biology`
- `answers`
- `posts`
- `followers`
- `hash`
- `crawltime`

需要注意的是，`user.detail()`返回值中的`answers`，`posts`和`followers`都是数字，而`user.profile()`返回值中的这三个字段都是字符串，例如`32123`在这里会显示为`32K`。
