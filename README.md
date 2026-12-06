# Crow的博客

White-Crow 的个人博客，基于 [Astro](https://astro.build) + [Fuwari](https://github.com/saicaca/fuwari) 构建，部署在 GitHub Pages。

- 站点：https://pingkai-hun.github.io
- 作者：White-Crow

## 本地开发

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # 产物在 dist/
npm run preview  # 预览构建结果
```

## 写文章

文章放在 `src/content/posts/`，支持子目录：

```bash
npm run new-post -- my-new-post
```

或手动创建 `src/content/posts/my-new-post.md`：

```yaml
---
title: 文章标题
published: 2026-12-06
description: 一句话摘要
image: ''
tags: [标签1, 标签2]
category: 分类
draft: false
lang: zh_CN
---
```

## 部署

推送到 `main` 分支后，GitHub Actions 会自动构建并发布到 GitHub Pages，工作流见 `.github/workflows/deploy.yml`。
