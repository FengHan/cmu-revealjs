# 如何使用清迈大学 Quarto Reveal.js 主题

## 快速开始

### 1. 复制主题文件
将 `_extensions` 文件夹复制到你的新 Quarto 项目根目录：
```bash
cp -r _extensions /path/to/your/new-project/
```

### 2. 创建演示文稿
创建新的 `.qmd` 文件，使用以下 YAML 头部：

```yaml
---
title: 你的演示标题
subtitle: 你的副标题
format:
  cmu-revealjs:
    transition: fade
    chalkboard: true
    toc: false
    multiplex: false
author:
  - name: 你的姓名
    email: your.email@cmu.ac.th
    affiliations: Chiang Mai University
date: last-modified
---
```

### 3. 使用简化的CSS类名
在内容中使用新的简化类名：
- `{.c1}` - 学院蓝 (#293B8D)
- `{.c2}` - 深紫色 (#6868AC) 
- `{.c3}` - 创新橙 (#FAAC1E)
- `{.red}` - 警示红 (#B10F2E)
- `{.black}` - 深炭色 (#2C2C2C)
- `{.gray}` - 中性灰 (#808080)

### 4. 渲染演示文稿
```bash
# 渲染演示文稿
quarto render your-presentation.qmd

# 或者实时预览（推荐）
quarto preview your-presentation.qmd
```

## 模板文件
- `template.qmd` - 英文模板
- `template_cn.qmd` - 中文模板

## 主题特色
- 清迈大学官方配色方案
- 支持中英文双语
- 简化的CSS类名系统
- 响应式设计
- 支持数学公式、代码高亮、图表等