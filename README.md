# Gmeek（szwnba 自用版）

> 本仓库从 [Meekdai/Gmeek](https://github.com/Meekdai/Gmeek) **v2.25** 复制而来（MIT License，保留原作者版权），作为独立仓库自行维护，**不再同步上游**。
> 被 [szwnba/affweb](https://github.com/szwnba/affweb) 的 GitHub Actions 在构建时 clone 使用。
>
> **相对上游的改动**（原先是 affweb 工作流里的字符串猴子补丁，现已直接并入源码）：
> 1. `markdown2html`：GitHub Markdown API 返回 403/429 限流时退避重试 5 次。
> 2. `addOnePostJson`：没有标签的 issue 也作为文章发布，归入默认标签「随笔」。
> 3. **SEO 加固**（2027-01）：
>    - 每次构建生成 `docs/sitemap.xml` 和 `docs/robots.txt`（`createSitemap`）。
>    - 每个标签生成静态聚合页 `docs/tag/<拼音>.html`（`createLabelPages`，模板 `label.html`），搜索页 `tag.html` 顶部也输出静态标签链接。
>    - 全站 `<link rel="canonical">`、RSS 发现链接；分页第 N 页有独立 title / og:url；文章页有发布日期、面包屑、相关文章、JSON-LD（BlogPosting + BreadcrumbList）。
>    - 摘要智能提取（`makeDescription`）：跳过套话/转载声明/标题行，跨段累加到 60~155 字；多篇相同时自动跳过首段重提（`dedupeDescriptions`）。
>    - 文章正文里 `alt=""` 的图片自动填文章标题；`og:image` 默认取正文第一张图。
>    - `{{ blogBase['head'] }}` 移到 `base.html`，config.json 的 `head` 对所有页面生效（放 Google 站点验证、统计代码）。
>    - `static/` 目录放自托管资源（`primer.css`），affweb 的 config.json 用 `"primerCSS":"<link href=\"/primer.css\" rel=\"stylesheet\" />"` 引用。
>
> 改动后请保持与 affweb 工作流的 clone 方式一致（当前跟踪 `main` 分支）。

---

**简体中文** | **[English](README-en.md)** | **[Русский](README-ru.md)**
# Gmeek

一个博客框架，超轻量级个人博客模板。完全基于`Github Pages` 、 `Github Issues` 和 `Github Actions`。不需要本地部署，从搭建到写作，只需要18秒，2步搭建好博客，第3步就是写作。

- [Demo页面](http://meekdai.github.io/)
- [Gmeek更新日志](https://meekdai.github.io/post/Gmeek-geng-xin-ri-zhi.html)
- [Gmeek快速上手](https://blog.meekdai.com/post/Gmeek-kuai-su-shang-shou.html)

![light](img/light.jpg)

### 安装

1. 【创建仓库】点击[通过模板创建仓库](https://github.com/new?template_name=Gmeek-template&template_owner=Meekdai)，建议仓库名称为`XXX.github.io`，其中`XXX`为你的github用户名。

2. 【启用Pages】在仓库的`Settings`中`Pages->Build and deployment->Source`下面选择`Github Actions`。

3. 【开始写作】打开一篇issue，开始写作，并且**必须**添加一个`标签Label`（至少添加一个），再保存issue后会自动创建博客内容，片刻后可通过https://XXX.github.io 访问（可进入Actions页面查看构建进度）。

4. 【手动全局生成】这个步骤只有在修改`config.json`文件或者出现奇怪问题的时候，需要执行。
```
通过Actions->build Gmeek->Run workflow->里面的按钮全局重新生成一次
```

### 提交问题

1. 如果有问题可参考[Gmeek快速上手](https://blog.meekdai.com/post/Gmeek-kuai-su-shang-shou.html)   
2. 在本仓库提交[Issues](https://github.com/Meekdai/Gmeek/issues)之前，请手动全局生成一次。如果还有错误，提交`Issues`后，我会帮忙查看构建流程，定位问题出处。   

### 特性

- UI界面和Github同源，只引入了Github原生CSS：[primer.style](https://primer.style/css)
- 博客写作在Issues中完成后，自动触发Actions执行部署任务
- 评论系统引入[utteranc.es](https://utteranc.es/)
- 使用`jinja2`对html进行渲染，可通过模板自定义UI主题

### 赞赏

如果本项目对你有帮助，可以用微信赞赏一下作者，让项目有继续更新维护下去的动力，谢谢！

![赞赏码](img/赞赏码.jpg)

### 鸣谢
- [jinja2](https://jinja.palletsprojects.com/)
- [utteranc.es](https://utteranc.es/)
- [primer.style](https://primer.style/css)
- [gitblog](https://github.com/yihong0618/gitblog)

### License

请保留页面底部和console界面版权信息，谢谢！

