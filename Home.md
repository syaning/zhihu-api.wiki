# 简介

> **注意：** 这是一个**非官方**的项目，旨在提供基础的知乎数据接口，从而方便对知乎数据的抓取和研究。

目前功能分为以下几部分：

- Action：用户行为相关，例如：关注/取消关注用户、发私信。
- Question：问题相关，例如：获取某个问题的答案。
- Topic：话题相关，例如：获取话题结构、动态。
- User：用户相关，例如：获取用户的回答、关注者。

所有数据请求相关的接口，返回值均是一个[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)对象。

# 例子

使用该项目需要用cookie来模拟登陆。

```javascript
const fs = require('fs')
const api = require('zhihu-api')

api.cookie(fs.readFileSync('./cookie'))

api.user('excited-vczh').detail()
    .then(console.log.bind(console))
    .catch(console.trace.bind(console))
```

上面代码的返回值为：

```javascript
{
  name: '知乎小管家',
  uname: 'zhihuadmin',
  link: 'https://www.zhihu.com/people/zhihuadmin',
  biology: '欢迎反馈问题和建议！',
  weibo: 'http://weibo.com/zhihuadmin',
  avatar: 'https://pic3.zhimg.com/34bf96bf5584ac4b5264bd7ed4fdbc5a_l.jpg',
  location: '北京',
  business: '互联网',
  gender: 'female',
  company: '知乎',
  position: '社区管理',
  school: '',
  major: '',
  description: '',
  hash: '3d198a56310c02c4a83efb9f4a4c027e',
  agrees: 39107,
  thanks: 2342,
  asks: 3,
  answers: 20,
  posts: 9,
  collections: 0,
  logs: 69,
  followees: 3,
  followers: 24735,
  crawltime: 1459481018254
}
```