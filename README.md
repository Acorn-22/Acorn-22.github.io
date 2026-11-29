# Karlee‘s Web

这是一个 GitHub Pages + Jekyll 极简网站。无需安装程序即可在 GitHub 发布。

## 发布

1. 登录 GitHub，在 https://github.com/new 创建公开仓库，名称为 `Acorn-22.github.io`。
2. 解压 ZIP。将解压后的所有文件和子文件夹上传到仓库根目录（Add file → Upload files → Commit changes）。不要将 `personal-site` 整个文件夹作为外层目录上传；根目录应直接包含 `index.html`、`_config.yml` 等。
3. 打开 Settings → Pages，Source 选择 Deploy from a branch，Branch 选择 main 和 /(root)，然后 Save。
4. 部署成功后访问 `https://acorn-22.github.io`。首次发布可能需要几分钟；可在 Actions 或 Settings → Pages 查看状态。

## 修改名字

修改 `_config.yml` 的 title 和 description。主页介绍的中文在 `index.html` 的 intro 部分。

## 增加笔记

在 `_notes` 目录中创建英文文件名的 Markdown 文件，例如 `new-note.md`。复制以下内容并修改标题、日期、分类、摘要和正文。主页会自动显示并链接到这篇笔记，无需编辑主页。

```markdown
---
title: 新笔记标题
date: 2026-11-28
category: 学习
summary: 一句话简介。
---

## 第一节

这里是笔记正文。

- 支持列表
- 支持 **粗体** 和 [链接](https://example.com)
```

示例笔记均为占位内容，可以编辑或删除。网站公开，请勿上传敏感资料。
