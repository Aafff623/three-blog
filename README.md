# Three-Blog

基于 Hugo Extended + LoveIt 主题的静态双语个人博客（**threeblog** / **threetwoa**），默认中文（`/`）、英文在 `/en/`。源码托管在 GitHub，经 GitHub Actions 构建后直接部署到 Cloudflare Pages。

线上地址：

- 自定义域：https://blog.threetwoa.live
- Pages 默认域：https://three-blog.pages.dev

## 目录结构

```text
three-blog/
├── .github/workflows/deploy.yml   # push 到 main 后构建并部署到 Cloudflare Pages
├── .vscode/
│   ├── extensions.json            # 推荐扩展
│   └── tasks.json                 # Hugo: server / Hugo: build 任务
├── archetypes/
│   └── default.md                 # 新建文章默认模板（author: threetwoa, draft: true）
├── assets/
│   ├── css/                       # _custom.scss / _override.scss（空注释占位，保留）
│   └── images/                    # avatar.png / social-preview.png
├── content/
│   ├── about/                     # 关于页（index.zh-cn.md / index.en.md）
│   ├── categories/documentation/  # 预留的「文档 / Docs」空分类页，确保导航不 404
│   └── posts/
│       └── basic-markdown-syntax/ # 保留的 Markdown 基础语法参考（双语 + featured-image.png）
├── static/                        # favicon 系列、site.webmanifest、images/.gitkeep
├── themes/LoveIt/                 # 主题（git submodule）
├── frontmatter.json               # Front Matter CMS 配置（Page Bundle 模式）
├── hugo.toml                      # 站点配置（zh-cn 默认，threeblog / threetwoa）
└── .gitignore                     # 排除 public/、resources/_gen/ 等
```

## 版本与兼容性

| 组件 | 版本 / 信息 |
| --- | --- |
| Hugo Extended | `v0.167.0`（`+extended`） |
| Dart Sass | `2.3.0`（Windows 本地位于 `D:\Tools\dart-sass`，CI 通过 `npm install -g sass-embedded@2.3.0` 安装） |
| LoveIt | `v0.4.5`，commit `2cba9763f87a95c7ad8743cc2a9d73d172df3aa7` |
| LoveIt `min_version` | `0.146.0` |
| 默认语言 / 副语言 | `zh-cn`（`/`，无子目录前缀）/ `en`（`/en/`） |
| 永久链接 | `posts = ":contentbasename"`（如 `/basic-markdown-syntax/`、`/en/basic-markdown-syntax/`） |
| 搜索 | Fuse.js（`type = "fuse"`，由 Hugo 生成 `/index.json`、`/en/index.json`） |

### 关于 CI 中的 Dart Sass

阶段 3+4 实测在**清除 `resources/_gen/` 缓存且 PATH 不含 `dart-sass`** 的环境下执行 `hugo --minify --cleanDestinationDir`，会因 `content/posts/basic-markdown-syntax/index.zh-cn.md` 和 `index.en.md` 中仍使用 `{{< style "text-align: right;" >}}` 短代码而触发 `TOCSS-DART` 构建失败。

因此当前 `.github/workflows/deploy.yml` **暂时保留**了 `Setup Node.js` 与 `Install Dart Sass` 步骤；本机 `D:\Tools\dart-sass` 也保持不动。

> 如果日后不再使用 `style` 短代码（并将 `basic-markdown-syntax` 第 51 行改为普通 HTML 如 `<div style="text-align: right;">`），可安全移除 `deploy.yml` 中的 `Setup Node.js` 和 `Install Dart Sass` 步骤。相反，若后续新增文章需要 `style` 短代码或修改 `_custom.scss` / `_override.scss`，按当前步骤保留 Dart Sass 即可。

## 本地依赖与克隆

```bash
git clone --recurse-submodules https://github.com/Aafff623/three-blog.git
cd three-blog
# 若克隆时漏了子模块：
git submodule update --init --recursive
```

本机（Windows）工具位置：

```text
C:\Users\Lenovo\AppData\Local\Programs\hugo\0.167.0\hugo.exe
D:\Tools\dart-sass\sass.bat
```

不要用纯 JS 版 `npm install sass` 代替 `sass-embedded`，它不支持 `--embedded` 协议。

## 双语文章写作工作流（Page Bundle）

每篇文章使用独立文件夹（Page Bundle），中英文和配图放在一起：

```text
content/posts/<slug>/
├── index.zh-cn.md      # 中文正文（对应 /<slug>/）
├── index.en.md         # 英文正文（对应 /en/<slug>/，可选）
└── cover.png           # 同目录配图，front matter 直接写相对文件名
```

### 1. 新建文章

```bash
hugo new content posts/my-first-post/index.zh-cn.md
# 需要英文版时：
hugo new content posts/my-first-post/index.en.md
```

默认模板位于 `archetypes/default.md`，自动生成：

- `author: "threetwoa"`
- `draft: true`
- 常用字段：`title`、`date`、`description`、`tags`、`categories`、`featuredImage`、`featuredImagePreview`

### 2. 本地预览与发布

```bash
hugo server -D          # 本地预览，包含 draft: true 草稿（http://localhost:1313/）
hugo --minify           # 生产构建，输出到 public/
```

确认无误后将 `draft` 改为 `false`，提交并推送到 `main`，GitHub Actions 会自动构建部署。

### 3. VS Code + Front Matter CMS

`.vscode/extensions.json` 与 `.vscode/tasks.json` 提供推荐扩展与 `Hugo: server` / `Hugo: build` 任务。

`frontmatter.json` 已对齐 Page Bundle 模式：

- 内容目录：`content/posts`（`pageBundle: true`）
- 预览地址：`http://localhost:1313/{{slug}}/`（与 `hugo.toml` 的 `[permalinks] posts = ":contentbasename"` 一致）
- 字段：`title`、`date`、`draft`（默认 `true`）、`author`（默认 `threetwoa`）、`description`、`tags`、`categories`、`featuredImage`（头图）、`featuredImagePreview`（列表缩略图）
- 已移除无效占位字段 `cover`

## 部署

GitHub Actions（`.github/workflows/deploy.yml`）在 push 到 `main` 或手动 `workflow_dispatch` 时运行：

1. `actions/checkout@v4`（`submodules: recursive`、`fetch-depth: 0`）
2. `peaceiris/actions-hugo@v3`（Hugo Extended `0.167.0`）
3. `actions/setup-node@v4`（Node 24）+ `npm install -g sass-embedded@2.3.0`（Dart Sass）
4. `hugo --minify --baseURL "https://blog.threetwoa.live/"`
5. `cloudflare/wrangler-action@v3` 上传 `public/` 到 Cloudflare Pages 项目 `three-blog`（`--branch=main`）

仓库 Secrets（已配置，切勿提交到仓库）：`CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID`。
