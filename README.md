# Ehco 的博客

[查看博客](https://ehco-code.github.io/)

博客通过 GitHub Pages 和 Jekyll 发布。添加文章时，在 `_posts/` 创建 `年-月-日-英文短名.md`，填写 `title`、`description`、`category` 后写正文。可以参考[首篇文章](_posts/2026-12-16-publishing-a-post.md)。

首页侧栏和文章分类页会自动读取文章的 `category`。一篇文章需要多个分类时，可以写成 `categories: [学习笔记, 项目实践]`。

文章评论通过 [giscus](https://giscus.app/zh-CN) 接入 GitHub Discussions。开启仓库的 Discussions 并只为本站仓库安装 giscus 后，在 `_config.yml` 的 `giscus` 配置中填写讨论分类的 `category` 和 `category_id`。评论与回复可以在仓库的 **Discussions** 中管理。

站名和简介在 `_config.yml`，关于页在 `about.html`，样式和首页配图在 `assets/`。提交到 `main` 后，在仓库的 **Actions** 查看部署状态。
