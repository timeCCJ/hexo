---
title: 用hexo新建博客
date: 2025-03-16 23:27:36
tags: hexo
categories: default
---

# 创建博客(macos)
1. brew install hexo
2. hexo init

# 本地部署
1. hexo c[lean]
2. hexo g[enerate]
3. hexo s[erver]

# 使用fluid主题
1. 下载主题
```
npm install --save hexo-theme-fluid
```
2. 在博客目录下创建`_config.fluid.yml`配置文件并将[这里](https://github.com/fluid-dev/hexo-theme-fluid/blob/master/_config.yml)的配置复制进去
3. 修改`_config.yml`
```
theme: fluid
language: zh-CN
```
4. 创建「关于页」
```
hexo new page about
```
5. 本地部署查看效果


# 支持评论
[基于fluid开启评论](https://hexo.fluid-dev.com/docs/guide/#%E8%AF%84%E8%AE%BA)
这里选择了[Gitalk](https://github.com/gitalk/gitalk/blob/master/readme-cn.md)支持评论
![](/comment_example.png)
Gitalk是基于Github issue实现的，每条评论对应一条Github issue，

1. 创建[Github Application](https://github.com/settings/applications/new)(如果没有的话)
Homepage URL 和 Authorization callback URL 都填博客的 URL

2. 修改`_config.fluid.yml`
```
  comments:
    enable: true
    # 指定的插件，需要同时设置对应插件的必要参数
    # The specified plugin needs to set the necessary parameters at the same time
    # Options: utterances | disqus | gitalk | valine | waline | changyan | livere | remark42 | twikoo | cusdis | giscus | discuss
    type: gitalk

gitalk:
  clientID: <上一步获取的clientID>
  clientSecret: <上一步获取的clientSecret>
  repo: <评论作为哪个仓库的issue>
  owner: <Github用户名>
  admin: ['<Github用户名>']
  language: zh-CN
  labels: ['Gitalk']
  perPage: 10
  pagerDirection: last
  distractionFreeMode: false
  createIssueManually: true
  # 默认 proxy 可能会失效，解决方法请见下方链接
  # The default proxy may be invalid, refer to the links for solutions
  # https://github.com/gitalk/gitalk/issues/429
  # https://github.com/Zibri/cloudflare-cors-anywhere
  proxy: https://cors-anywhere.azm.workers.dev/https://github.com/login/oauth/access_token
```

3. hero deploy
OAuth 需要校验请求 URL，本地部署无法进行评论，部署到远端之后才能评论

# 写文章
hexo new "title"

```
---
title: title
date: yyyy-mm-dd hh:mm:ss
tags: tag1, tag2
categories: category1, category2
---
Detail
```

# 插入图片
放在`source`目录下面，用绝对路径访问，如`/comment_example.png`
![](/dir_struct.png)
![](/generated_struct.png)

# 相关链接
[hexo](https://hexo.io/)
[fluid](https://hexo.fluid-dev.com/)
https://blog.csdn.net/clearloe/article/details/139879493

