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

## 发布助手 `blog`

仓库自带一个发布脚本 `scripts/blog`，并已软链到 `~/.local/bin/blog`，任意目录可用：

```bash
blog new "文章标题"          # 新建文章并用 nvim 打开（中文标题自动转拼音文件名）
blog push                    # 提交 + 推送 + 等待线上部署完成
blog push -c                 # 推送前先本地构建检查一遍
blog list                    # 列出所有文章
blog edit                    # fzf 选择文章并编辑
blog rm [关键字]             # 删除文章并推送（-f 跳过确认）
blog status                  # 仓库状态 + 最近提交 + 最近部署
blog doctor                  # 检查 git/node/gh/SSH 环境
```

等价写法：`npm run blog -- push`。
