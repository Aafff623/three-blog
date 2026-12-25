# Three-Blog

基于 Hugo Extended + LoveIt 主题的静态博客，源码在 GitHub，GitHub Actions 构建后直接上传到 Cloudflare Pages。

线上地址：

- 自定义域：https://blog.threetwoa.live
- Pages 默认域：https://three-blog.pages.dev

## 目录结构

```text
three-blog/
├── .github/workflows/deploy.yml   # push 到 main 后安装 Hugo + Dart Sass，构建并部署到 Cloudflare Pages
├── .vscode/
│   ├── extensions.json            # 推荐扩展
│   └── tasks.json                 # Hugo: server / Hugo: build 任务
├── assets/                        # Hugo Pipes 资源目录（含 LoveIt exampleSite 的 css/images/music）
├── content/                       # 多语言内容（en 默认 + zh-cn），含 LoveIt exampleSite 示例文章与分类/标签/关于页
│   └── posts/
│       └── hello.md               # 原初始示例文章（已设 draft: true，不影响首页基线顺序）
├── static/                        # 静态文件（favicon、manifest、_redirects、images/ 等）
├── themes/LoveIt/                 # 主题（git submodule）
├── frontmatter.json               # Front Matter CMS 配置
├── hugo.toml                      # 站点配置（同步自 LoveIt exampleSite，仅调整 baseURL 与移除 themesDir）
└── .gitignore                     # 排除 public/、resources/_gen/ 等
```

## 版本与兼容性

| 组件 | 版本 / 信息 |
| --- | --- |
| Hugo Extended | `v0.167.0`（`hugo v0.167.0-3fff6fb5c267dacb26280c78dbe8c344054249c8+extended windows/amd64`） |
| Dart Sass | `2.3.0`（嵌入式协议 `3.4.0`；Windows 本地位于 `D:\Tools\dart-sass`，CI 通过 `npm install -g sass-embedded@2.3.0` 安装） |
| LoveIt | `v0.4.5`，commit `2cba9763f87a95c7ad8743cc2a9d73d172df3aa7` |
| LoveIt `min_version` | `0.146.0`（见 `themes/LoveIt/theme.toml`） |
| 搜索 | Fuse.js（`type = "fuse"`，由 Hugo 直接生成 `index.json`；未启用 Pagefind） |

LoveIt 使用 SCSS / Hugo Pipes，必须用 **extended** 版 Hugo；此外官方 `exampleSite` 的 `Extended Shortcodes` 文章使用了 `style` shortcode，会调用 **Dart Sass**（`godartsass/v2` 通过 `sass --embedded` 通信），仅安装 Hugo Extended 或纯 JS 版 `sass` 会构建失败。

当前基线直接同步自 `themes/LoveIt/exampleSite/`，配置里的相对修改仅两处：

- `baseURL = "https://blog.threetwoa.live/"`（替换 `https://example.com`）
- 移除 `themesDir = "../.."`（因为主题已作为 submodule 放在 `themes/LoveIt`）
- 已清空上游 `exampleSite/hugo.toml` 的 Mapbox `accessToken = ""`（因 GitHub Push Protection 拦截；如需启用 Mapbox 短代码地图，自行填入自己的 token，建议通过环境变量或本地配置管理）
- `content/posts/hello.md` 保留但设为 `draft: true`，避免压在首页顶部打乱与官方演示站的顺序

`themes/LoveIt/exampleSite/config-legacy.toml` 与 `config-imaging-legacy.toml` 仅用于旧版 Hugo（`< 0.158` / `< 0.163`），当前 `v0.167.0` 无需引入。

升级 Hugo 前先对照 LoveIt 的 `theme.toml`、`package.json` 与仓库 issue，改完跑一遍 `hugo --minify` 确认没有新警告；升级后同步修改 `.github/workflows/deploy.yml` 里的 `hugo-version`、Dart Sass 版本和本节表格。

## 本地依赖安装（Hugo Extended + Dart Sass）

本机已将以下工具安装到用户目录 / `D:\Tools` 并写入用户级 `Path`，不依赖管理员权限：

```text
C:\Users\Lenovo\AppData\Local\Programs\hugo\0.167.0\hugo.exe
D:\Tools\dart-sass\sass.bat
```

手动安装 Hugo Extended（Windows）：

1. 从 GitHub Releases 下载 `hugo_extended_0.167.0_windows-amd64.zip`（注意文件名带 `extended`）。
2. 解压到 `%LOCALAPPDATA%\Programs\hugo\0.167.0\`。
3. 把该目录加入用户级 `Path`，重开终端后执行 `hugo version`，输出里必须含 `+extended`。

手动安装 Dart Sass（Windows）：

- 方式 A（推荐，与 LoveIt `package.json` 保持一致）：在临时目录执行 `npm install sass-embedded@2.3.0`，将 `node_modules\sass-embedded-win32-x64\dart-sass\` 复制到 `D:\Tools\dart-sass\`，再加入用户级 `Path`。
- 方式 B：直接全局安装 `npm install -g sass-embedded@2.3.0`（或从 GitHub Releases 下载官方 standalone `dart-sass`）。
- 重开终端后执行 `sass --embedded --version`，确认输出含 `"implementationName": "dart-sass"`。

> 注意：不要用纯 JS 版 `npm install sass` 代替，它不支持 `--embedded` 协议，Hugo 会报错 `got unexpected EOF when executing "sass"`。

也可以用包管理器安装 Hugo Extended，安装后同样检查版本号和 `extended`：

```powershell
scoop install hugo-extended
# 或
winget install Hugo.Hugo.Extended
```

Windows 上校验、解压、改 PATH 这类脚本优先用 PowerShell 7（`pwsh`）。本机的 Windows PowerShell 5.1 模块加载有问题（例如 `Get-FileHash` 不可用），在 5.1 里跑校验脚本会失败。

> 代理提示：本机如开启 Clash fake-IP，`hugo --minify` 时 `x` shortcode 的 `resources.GetRemote` 可能因解析到 `198.18.x.x` 被 Hugo `security.http.urls` 拦截并打印 WARN（非致命）；不要把 fake-IP / 内网网段写进仓库安全白名单，GitHub Actions 环境不会出现该问题。

## 克隆与初始化

```bash
git clone --recurse-submodules https://github.com/Aafff623/three-blog.git
cd three-blog
```

已经克隆但没拉子模块时：

```bash
git submodule update --init --recursive
```

主题是 git submodule，克隆时不带 `--recurse-submodules` 会得到空的 `themes/LoveIt/`，构建会失败。

## 本地预览与构建

```bash
hugo server -D          # 本地预览，含草稿，默认 http://localhost:1313/
hugo --minify           # 生产构建，输出到 public/
```

`-D` 会显示 `draft: true` 的文章；发布前把文章 Front Matter 里的 `draft` 改成 `false`。

## VS Code + Front Matter CMS

打开项目后 VS Code 会提示安装 `.vscode/extensions.json` 里的推荐扩展：

- 强烈推荐：`budparr.language-hugo-vscode`（Hugo 语法高亮）、`eliostruyf.vscode-front-matter`（Front Matter CMS）、`yzhang.markdown-all-in-one`（Markdown 快捷键与目录）
- 可选：`eamodio.gitlens`、`esbenp.prettier-vscode`、`shd101wyy.markdown-preview-enhanced`、`streetsidesoftware.code-spell-checker`

任务面板（`Terminal → Run Task`）里有：

- `Hugo: server`：后台运行 `hugo server -D`
- `Hugo: build`：运行 `hugo --minify`

Front Matter CMS 配置在根目录 `frontmatter.json`：

- 文章列表读取 `content/posts`，预览地址 `http://localhost:1313/posts/<slug>/`
- 字段：`title`、`date`、`draft`、`description`、`tags`、`categories`、`cover`、`featuredImage`、`featuredImagePreview`
- 图片上传目录是 `static/images`，上传后 Front Matter 里写 `/images/<文件名>`
- 封面图：LoveIt 实际读取 `featuredImage`（文章头图）和 `featuredImagePreview`（列表缩略图）；`cover` 是通用占位字段，主题不读取
- 草稿：在 Front Matter 面板切换 `draft`，或用列表里的 publish/unpublish 按钮
- 预览前先跑 `Hugo: server` 任务

## 部署

部署链路：GitHub Actions 构建 → `cloudflare/wrangler-action` 上传 `public/` 到 Cloudflare Pages 项目 `three-blog`（Direct Upload，不走 Cloudflare 的 Git 集成）。

`.github/workflows/deploy.yml` 在 push 到 `main` 或手动 `workflow_dispatch` 时触发：

1. `actions/checkout@v4`，`submodules: recursive` 拉取 LoveIt（`fetch-depth: 0` 以支持 `enableGitInfo = true`）
2. `peaceiris/actions-hugo@v3` 安装 Hugo Extended `0.167.0`
3. `actions/setup-node@v4`（Node 24）+ `npm install -g sass-embedded@2.3.0` 安装 Dart Sass
4. `hugo --minify --baseURL "https://blog.threetwoa.live/"`
5. `wrangler pages deploy public --project-name=three-blog --branch=main`

需要的仓库 secrets（已配置，不要提交到仓库）：

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

`public/`、`resources/_gen/`、`.hugo_build.lock` 都在 `.gitignore` 里，构建产物不入库。Cloudflare Pages 项目、自定义域、DNS 和 secrets 不在本仓库维护范围内。
