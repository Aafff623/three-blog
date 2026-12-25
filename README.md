# Three-Blog

基于 Hugo Extended + LoveIt 主题的静态博客，源码在 GitHub，GitHub Actions 构建后直接上传到 Cloudflare Pages。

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
├── assets/                        # Hugo Pipes 资源目录（目前为空，放 .gitkeep）
├── content/
│   └── posts/                     # 文章目录，Markdown + Front Matter
│       └── hello.md               # 示例文章
├── static/
│   └── images/                    # 图片目录，Front Matter CMS 上传到这里
├── themes/LoveIt/                 # 主题（git submodule）
├── frontmatter.json               # Front Matter CMS 配置
├── hugo.toml                      # 站点配置
└── .gitignore                     # 排除 public/、resources/_gen/ 等
```

## 版本与兼容性

| 组件 | 版本 / 信息 |
| --- | --- |
| Hugo Extended | `v0.167.0`（`hugo v0.167.0-3fff6fb5c267dacb26280c78dbe8c344054249c8+extended windows/amd64`） |
| LoveIt | `v0.4.5`，commit `2cba9763f87a95c7ad8743cc2a9d73d172df3aa7` |
| LoveIt `min_version` | `0.146.0`（见 `themes/LoveIt/theme.toml`） |

LoveIt 使用 SCSS / Hugo Pipes，必须用 **extended** 版 Hugo，普通版构建会失败。当前锁定的 `0.167.0` 高于 `min_version = "0.146.0"`，实测 `hugo --minify` 与 `hugo server -D` 均无报错、无配置弃用警告。

配置里的两处新版写法：

- Hugo 0.158+ 已弃用顶层 `languageCode`，改用 `locale = "zh-cn"`（保留 `defaultContentLanguage = "zh"`）。
- 分页用 `[pagination] pagerSize`，不再用已弃用的顶层 `paginate`。

升级 Hugo 前先对照 LoveIt 的 `theme.toml` 与仓库 issue，改完跑一遍 `hugo --minify` 确认没有新警告；升级后同步修改 `.github/workflows/deploy.yml` 里的 `hugo-version` 和本节的版本号。

## 安装 Hugo Extended

本机已安装到用户目录并写入用户 PATH，不依赖管理员权限，也不改系统环境：

```text
C:\Users\Lenovo\AppData\Local\Programs\hugo\0.167.0\hugo.exe
```

手动安装（Windows）：

1. 从 GitHub Releases 下载 `hugo_extended_0.167.0_windows-amd64.zip`（注意文件名带 `extended`）。
2. 解压到 `%LOCALAPPDATA%\Programs\hugo\0.167.0\`。
3. 把该目录加入用户级 `Path`，重开终端后执行 `hugo version`，输出里必须含 `+extended`。

也可以用包管理器，安装后同样检查版本号和 `extended`：

```powershell
scoop install hugo-extended
# 或
winget install Hugo.Hugo.Extended
```

Windows 上校验、解压、改 PATH 这类脚本优先用 PowerShell 7（`pwsh`）。本机的 Windows PowerShell 5.1 模块加载有问题（例如 `Get-FileHash` 不可用），在 5.1 里跑校验脚本会失败。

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

1. `actions/checkout@v4`，`submodules: recursive` 拉取 LoveIt
2. `peaceiris/actions-hugo@v3` 安装 Hugo Extended `0.167.0`
3. `hugo --minify --baseURL "https://blog.threetwoa.live/"`
4. `wrangler pages deploy public --project-name=three-blog --branch=main`

需要的仓库 secrets（已配置，不要提交到仓库）：

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

`public/`、`resources/_gen/`、`.hugo_build.lock` 都在 `.gitignore` 里，构建产物不入库。Cloudflare Pages 项目、自定义域、DNS 和 secrets 不在本仓库维护范围内。
