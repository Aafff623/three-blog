---
title: "Hello, Three-Blog"
date: 2026-12-25T11:02:42+08:00
lastmod: 2026-12-25T11:02:42+08:00
draft: false
author: "Three"
description: "Three-Blog 的第一篇文章：验证 Hugo + LoveIt 的渲染、代码高亮、目录和部署链路。"
# 封面图：图片放到 static/images/ 下，然后填写路径，例如 "/images/hello.jpg"
# 说明：LoveIt 主题实际读取 featuredImage（文章头图）和 featuredImagePreview（列表缩略图），cover 为通用占位字段
cover: ""
featuredImage: ""
featuredImagePreview: ""
tags: ["Hugo", "LoveIt", "博客"]
categories: ["建站"]
toc:
  enable: true
  auto: true
---

这是 Three-Blog 的第一篇文章，用来确认站点从本地构建到线上部署的整条链路都能正常工作。

## 为什么写这篇

- 确认 Hugo Extended 能正常编译 LoveIt 的 SCSS 资源
- 确认文章列表、标签、分类和归档页面都能生成
- 确认 Markdown 的标题、列表、代码块、引用和链接渲染正常

## 一段代码

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Three-Blog")
}
```

## 一段引用

> 先把路走通，再谈写什么。

## 链接

- [Hugo 官方文档](https://gohugo.io/documentation/)
- [LoveIt 主题仓库](https://github.com/dillonzq/LoveIt)

## 下一步

1. 在 `content/posts/` 下新建文章
2. 用 `hugo server -D` 本地预览
3. 推送到 `main`，由 GitHub Actions 自动部署到 Cloudflare Pages
