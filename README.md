# 山邱HillQiu 的个人网站

用 [Hugo](https://gohugo.io) 生成的静态站点，没有任何主题或前端框架依赖。

## 开始

Hugo 二进制已经放在 `bin/hugo`（0.169.0 extended，Linux amd64）。换机器的话从
[releases](https://github.com/gohugoio/hugo/releases) 重新下一个，或者 `apt install hugo`。

```bash
make serve     # 本地预览 http://127.0.0.1:1313
make build     # 生成到 public/
```

## 写东西

```bash
make new NAME=my-new-post     # 生成 content/blog/my-new-post.md
```

**文件名可以随便起**，Hugo 不会从文件名里读日期（`2026-03-12-` 这种前缀没有任何作用，
留着也不影响）。但有三件事要清楚：

- **必须是 `.md`**。Hugo 不认 `.mdx`，文件会被直接忽略，不报错。
  迁过来的 4 篇 `.mdx` 已经转成 `.md` 了。
- **`slug` 决定 URL**。没写就用文件名：中文文件名会变成一串 `%E9%9A%8F...`。
- **`date` 必须自己写**。不写会回退到文件修改时间（本地看着正常，但 CI 上一 clone，
  所有没写日期的文章会全变成构建当天，排序就乱了）。

`make new` 用的模板在 `archetypes/blog.md`，会把这些字段都填好。

文章就是 `content/blog/` 里的一个 Markdown 文件：

```markdown
---
title: 标题
date: 2026-11-07T15:00:00+08:00
tags: [建站]
description: 可选的摘要
---

正文，支持 Markdown 和直接写 HTML。
```

页面（不是文章）放 `content/<名字>/index.md`，比如 `content/about/index.md`。

代码块可以带属性：

- ```` ```python {file="test.py"} ```` 会渲染成一张默认折叠的文件卡片：显示语言图标和文件名，
  右侧有下载按钮，点卡片展开成限高滚动的代码窗口。
- ```` ```markdown {title="说明"} ```` 会在代码块上方显示说明文字（原有行为）。

正文里想要鼠标悬浮显示提示，可以写成一个带 `hover` 目标的链接，标题位置放 Markdown：

```markdown
[这段文字](hover "这里写 **Markdown**，还可以放 ![图片](/favicon.png)")
```

文字会显示成虚线下划线样式，鼠标移上去出现自适应大小的悬浮窗，点击没有反应。
提示内容要写在一行里（Markdown 链接标题不能跨行）。

## 目录结构

```
hugo.toml            全站配置（导航、giscus、代码高亮）
content/             内容：blog/ 是文章，about/ 是页面
data/projects.yaml   作品列表，首页和关于页都从这里读
layouts/             模板，没有用主题
  baseof.html        页面骨架
  home.html          首页
  section.html       文章列表
  single.html        文章正文
  _partials/         头尾、卡片、giscus 等片段
  _shortcodes/       {{< projects >}} 这类 Markdown 内嵌组件
assets/css/main.css  全部样式（一个文件，约 400 行）
assets/giscus/       giscus 主题：light/dark 配色 + 三套字体片段，构建时拼成 6 份
static/              原样复制的文件（favicon 等）
  fonts/             内置字体（woff2，见下面“字体”）
```

## 要改的地方

- **顶部公告**：在 `data/announcements.yaml` 里按列表写，每条有唯一的 `id` 和 Markdown 格式的
  `text`。关闭状态按公告存在 localStorage 里（`announcement-dismissed-<id>=1`），
  全站所有页面和标签页共享，并监听 `storage` 事件实时同步；多条公告会按顺序一起显示，
  新公告换一个 `id` 就是一条全新的公告，不受旧公告关闭状态影响。旧版存在 cookie 里的
  关闭状态会在首次访问时自动迁移过来。

- **评论区**：已接好（giscus，仓库 `Zhichii/zhichii.github.io`，分类 `General`），配置在
  `hugo.toml` 的 `[params.giscus]`。

  默认映射是 `specific`，term 取文章的 `slug`。这样中英文两个版本（`/blog/x/` 与
  `/en/blog/x/`）共用同一个讨论串，URL 结构变了、尾斜杠有没有，都不会分叉。

  想让某篇文章继承旧站的讨论串，在那篇文章的 front matter 写：

  ```yaml
  giscusMapping: number   # 按讨论编号取，而不是按标题匹配
  giscusTerm: "5"         # 讨论编号，#5 = blog/h-alpha
  ```

  `number` 里的 term 是**讨论编号**（GitHub Discussions 里的 #5、#7 那种），
  和 `specific` 的标题匹配是两回事，别混。迁移过来的 4 篇旧文章就是这样接回去的。

  两个不同栏目的文章如果 slug 撞名，也可以用 `giscusTerm` 区分（配合 `specific`）。
- **字体**：右上角“字体”按钮在 黑体（默认，Noto Sans）/ 宋体（Noto Serif）/
  像素（Unifont）之间循环，选择存在 localStorage。没有 `data-font` 属性就是黑体，
  内置字体在 `static/fonts/`，由 `@font-face` 引入，对应的 CSS 变量是
  `--font-reading` 和 `--font-code`。Noto 只收了 GB2312 一级字 + 站内用到的字
  （每个字重约 600–780K），Noto 里没有的字会落到 Unifont（点阵）；代码默认用
  JetBrains Mono，Unifont 模式整页包括代码都用点阵字体。

  Unifont 是 [GNU Unifont](https://unifoundry.com/unifont/) 18.0.02 的完整字形，
  两个 woff2：

  - `unifont-400.woff2`：Plane 0（BMP，含全部 CJK 基本区），约 890K
  - `unifont-upper-400.woff2`：Unifont Upper（Plane 1–3：emoji、CJK 扩展区），约 775K

  Upper 是兜底字体，`unicode-range` 限定 U+10000 以上，页面里没有非 BMP 字符
  就不会下载它。两个文件的 `url()` 都带 `?v=18.0.02` 做缓存钥匙，升级版本时
  改数字，文件名不用动。换新版本的做法：把 GNU 的 `unifont-x.y.zz.otf` 和
  `unifont_upper-x.y.zz.otf` 用 fontTools 转成 woff2（`TTFont(otf).save(woff2)`
  并把 `flavor` 设为 `woff2`）覆盖这两个文件，再改 `?v=` 和上面的版本号。

  评论区是 giscus 的跨域 iframe，父页面的 `@font-face` 传不进去，所以字体靠
  换主题 CSS 实现：`assets/giscus/` 下有配色（`light.css` / `dark.css`）、
  `@font-face`（`font-faces.css`）和三套字体栈（`font-sans/serif/unifont.css`），
  由 `layouts/_partials/giscus-themes.html` 拼成 3 字体 × 2 配色 = 6 份，
  fingerprint 后带哈希。切换深浅色或字体档时，`giscus.html` 用 postMessage
  的 `setConfig` 把新主题推给 iframe，所以评论区会跟着字体模式一起变。
  本地 http 预览会退回 giscus 官方主题（自定义主题必须是 https），看不到效果。

- **作品列表**：`data/projects.yaml`。
- **导航**：`hugo.toml` 的 `[[menus.main]]`。
- **配色**：`assets/css/main.css` 顶部的 CSS 变量。

## 部署

推到 `main` 分支后，`.github/workflows/hugo.yml` 会自动构建并发布到 GitHub Pages。
仓库的 Settings → Pages → Source 需要选 "GitHub Actions"。
