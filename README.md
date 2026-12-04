# Chen Sirui (Oscar) — Personal Homepage

Personal academic homepage and portfolio of **Chen Sirui (Oscar)**, an undergraduate Computer Science student at **Harbin Institute of Technology, Shenzhen**.

- **Live Site**: [https://cv.os0681.top](https://cv.os0681.top)
- **Repository**: [Oscar-Chen06/Oscar-Chen06.github.io](https://github.com/Oscar-Chen06/Oscar-Chen06.github.io)

## 主页介绍

本站基于 Jekyll 与 [AcademicPages](https://github.com/academicpages/academicpages.github.io) 模板定制美化，采用编辑感双栏排版，支持**浅色 / 深色双主题切换**与桌面 / 移动端自适应，目前包含以下页面：

- **About (`/`)**：个人简介、兴趣方向（Computer Science / Music & Violin / Sailing & Outdoors）、自动同步的精选作品集预览与教育经历概览。
- **Portfolio (`/portfolio/`)**：双列卡片网格展示演出、项目与实践记录，支持封面构图微调、详情页展示与外部视频/项目链接。
- **CV (`/cv/`)**：时间轴卡片式个人简历，展示教育背景，并预留了实习经历、技能、论文、报告等扩展区块。

---

## 修改接口与自定义指南

### 1. 核心内容与配置入口

| 用途 | 文件路径 | 说明 |
| --- | --- | --- |
| 站点与个人信息 | [`_config.yml`](_config.yml) | 修改站点标题、描述、头像（`images/` 下文件名）、`name`、`nickname`、`bio`、`location`、`employer`、`email` 及各类社交/学术主页链接 |
| 顶部导航菜单 | [`_data/navigation.yml`](_data/navigation.yml) | 控制顶栏显示的导航项（取消注释即可启用 `Publications`、`Talks`、`Teaching`、`Blog Posts` 等页面） |
| 首页内容 | [`_pages/about.md`](_pages/about.md) | 修改 Hero 介绍文案、CTA 按钮、`Beyond the Classroom` 兴趣卡片与教育经历概览（作品集预览自动读取 `_portfolio/`） |
| 作品集列表与条目 | [`_pages/portfolio.html`](_pages/portfolio.html)<br>[`_portfolio/*.md`](_portfolio/) | 在 `_portfolio/` 下新增或编辑 `.md` 文件即可自动出现在 `/portfolio/` 与首页精选区 |
| 个人简历 | [`_pages/cv.md`](_pages/cv.md) | 修改教育与经历时间轴（`.cv-timeline` / `.cv-entry`），文件底部保留了 Work Experience、Skills、Publications 等注释模板 |
| 静态资源与附件 | `images/`、`files/` | 头像与作品封面放在 `images/`；PDF 简历、论文等附件放在 `files/`，可通过 `/files/<filename>` 访问 |

### 2. 新增 / 修改 Portfolio 条目接口

在 `_portfolio/` 目录下新建或修改 Markdown 文件（例如 `_portfolio/my-project.md`），卡片组件 [`_includes/portfolio-card.html`](_includes/portfolio-card.html) 支持以下 Front Matter 字段：

```yaml
---
title: "项目或演出标题"
category: "Project"                    # 可选：卡片顶部小标签（如 Performance · Violin / Robotics）
image: "/images/your-cover.jpg"        # 封面图路径
image_position: "center 50%"           # 可选：封面裁切焦点（CSS object-position）
summary: "一句话简介，显示在卡片中。"
video_url: "https://..."               # 可选：卡片右下角外部跳转链接（视频/Demo/仓库等）
video_label: "Watch"                   # 可选：外链显示文案
excerpt: "用于 SEO 与摘要的简短描述。"
collection: portfolio
---

正文内容支持标准 Markdown 与 HTML（可使用 `<figure class="portfolio-figure">` 展示带图注的大图）。
```

### 3. 主题与样式定制接口

| 用途 | 文件路径 | 说明 |
| --- | --- | --- |
| 浅色主题配色 | [`_sass/theme/_default_light.scss`](_sass/theme/_default_light.scss) | 浅色模式 CSS 变量（背景、卡片表面、边框、主强调色、阴影等） |
| 深色主题配色 | [`_sass/theme/_default_dark.scss`](_sass/theme/_default_dark.scss) | `html[data-theme="dark"]` 下的深色模式 CSS 变量 |
| 字体与字号配置 | [`_sass/_themes.scss`](_sass/_themes.scss)<br>[`_includes/head/custom.html`](_includes/head/custom.html) | Google Fonts 引入与 `$serif` / `$sans-serif` / `$monospace` 字体栈设置 |
| 整体版式与自定义组件 | [`_sass/layout/_custom_editorial.scss`](_sass/layout/_custom_editorial.scss) | 顶栏、双栏网格、侧边栏卡片、首页模块、作品集卡片、CV 时间轴、底栏样式（由 [`assets/css/main.scss`](assets/css/main.scss) 引入） |
| 布局与公共组件 | [`_includes/masthead.html`](_includes/masthead.html)、[`_includes/author-profile.html`](_includes/author-profile.html)、[`_includes/portfolio-card.html`](_includes/portfolio-card.html)、[`_includes/footer.html`](_includes/footer.html)、[`_layouts/single.html`](_layouts/single.html) | 顶栏、侧边栏、作品卡片、底栏与单页模板结构 |

---

## 本地预览

### 使用 Ruby / Bundler（推荐）

确保已安装 `ruby`、`bundler` 与 `nodejs`，在仓库根目录执行：

```bash
bundle config set --local path 'vendor/bundle'
bundle install
bundle exec jekyll serve -l -H localhost
```

启动后在本地浏览器访问 `http://localhost:4000` 即可实时预览（修改 `_config.yml` 后需重启服务）。

### 使用 Docker

如果本机已安装 [Docker](https://www.docker.com/)，也可直接运行：

```bash
docker compose up
```

---

## 原项目指向与致谢

本站点基于开源项目 **[AcademicPages](https://github.com/academicpages/academicpages.github.io)** 构建：

- **模板官网与文档**：[https://academicpages.github.io/](https://academicpages.github.io/)
- **问题反馈与讨论**：[GitHub Issues](https://github.com/academicpages/academicpages.github.io/issues/new/choose) · [GitHub Discussions](https://github.com/academicpages/academicpages.github.io/discussions)
- **参考教程**：[Building an Academic Website with AcademicPages](https://jayrobwilliams.com/posts/2020/06/academic-website/)

AcademicPages 最初由 [Stuart Geiger](https://github.com/staeiou) 基于 Michael Rose 的 [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/)（© 2016 Michael Rose）派生，目前由 [Robert Zupko](https://github.com/rjzupkoii) 维护，遵循 MIT License（详见 [`LICENSE`](LICENSE)）。
