---
title: 用 Markdown 发布一篇博客文章
description: 从创建文件到确认上线，记录这个博客的发文流程。
category: 建站笔记
---

这个博客把文章保存在 GitHub 仓库里。以后要更新内容，只需在 `_posts` 文件夹里添加一篇 Markdown 文件。GitHub Pages 会生成文章页面，并把新文章放进首页和归档。

## 创建文章文件

打开[博客仓库](https://github.com/Ehco-code/Ehco-code.github.io)，点 **Add file → Create new file**。文件名按 `_posts/年-月-日-英文短名.md` 命名，例如 `_posts/2026-12-16-my-first-post.md`，日期换成实际发布日期。

在文件开头填标题、摘要和分类，再写正文。

```markdown
---
title: 我的第一篇文章
description: 用一句话介绍这篇文章。
category: 学习笔记
---

从这里开始写正文。
```

站点会自动把这篇文章归入「学习笔记」，并更新首页侧栏和[文章分类]({{ '/categories/' | relative_url }})。

## 提交并确认上线

写完后点 **Commit changes**，提交到 `main`。打开仓库的 **Actions** 查看部署状态，部署成功后刷新[文章归档]({{ '/archives/' | relative_url }})，再点开文章检查标题、正文和链接。
