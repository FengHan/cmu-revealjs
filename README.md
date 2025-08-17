# 清迈大学 Quarto Reveal.js 主题

基于 Quarto 的 reveal.js 演示文稿主题，专为清迈大学定制，包含官方品牌配色和中英文双语支持。

![清迈大学配色方案](https://img.shields.io/badge/学院蓝-293B8D-293B8D) ![深紫色](https://img.shields.io/badge/深紫色-6868AC-6868AC) ![创新橙](https://img.shields.io/badge/创新橙-FAAC1E-FAAC1E)

## ✨ 主题特色

- 🎨 **清迈大学官方配色方案** - 学院蓝、深紫色、创新橙等品牌色彩
- 🌐 **中英文双语支持** - 包含完整的中文本地化模板
- 🎯 **简化CSS类名** - 使用 `.c1`, `.c2`, `.c3` 等简洁类名
- 📱 **响应式设计** - 支持多种设备尺寸
- 🧮 **完整功能支持** - 数学公式、代码高亮、图表、动画等
- 🔧 **高度可定制** - 支持多种reveal.js配置选项

## 🚀 使用方式

### 方式一：新项目（推荐）

最简单的使用方式是复制整个项目作为模板：

```bash
# 复制整个项目文件夹
cp -r "quarto-revealjs-cmu" "我的新演示"
cd "我的新演示"

# 编辑模板文件
# - 英文模板：template.qmd
# - 中文模板：template_cn.qmd

# 渲染演示文稿
quarto render template_cn.qmd

# 或者实时预览（推荐）
quarto preview template_cn.qmd
```

### 方式二：已有项目

如果你已经有一个 Quarto 项目，只需要添加主题：

#### 1. 复制主题文件

```bash
# 在你的项目根目录
cp -r "path/to/quarto-revealjs-cmu/_extensions" .
```

#### 2. 修改现有 QMD 文件

将你的 QMD 文件 YAML 头部从：

```yaml
---
title: 我的演示
format: revealjs
author: 张三
---
```

改为：

```yaml
---
title: 我的演示
format:
  cmu-revealjs:
    transition: fade
    chalkboard: true
    toc: false
author:
  - name: 张三
    email: zhang.san@cmu.ac.th
    affiliations: Chiang Mai University
---
```

#### 3. 渲染演示文稿

```bash
# 渲染演示文稿
quarto render your-presentation.qmd

# 或者实时预览（推荐）
quarto preview your-presentation.qmd
```

## 🎨 配色方案和CSS类名

### 主要色彩

| 颜色名称 | 十六进制 | CSS类名 | 用途 |
|---------|---------|--------|------|
| 学院蓝 | #293B8D | `.c1` | 主色调 |
| 深紫色 | #6868AC | `.c2` | 辅助强调色 |
| 创新橙 | #FAAC1E | `.c3` | 创新精神色 |
| 警示红 | #B10F2E | `.red` | 警告提示色 |
| 深炭色 | #2C2C2C | `.black` | 正文文本 |
| 中性灰 | #808080 | `.gray` | 辅助灰色 |

### 使用示例

```markdown
## 标题示例

这是 [重要文本]{.c1}，这是 [强调文本]{.red}。

- [学院蓝文本]{.c1}
- [深紫色文本]{.c2}  
- [创新橙文本]{.c3}
- [警示红文本]{.red}
- [灰色文本]{.gray}

## 链接预览

默认所有链接都开启预览功能：
[访问清迈大学官网](https://www.cmu.ac.th/)

如需禁用特定链接的预览：
[普通链接](https://example.com){preview-link="false"}
```

## 📁 文件结构

```
quarto-revealjs-cmu/
├── _extensions/cmu/          # 主题扩展文件
│   ├── _extension.yml        # 扩展配置
│   ├── cmu.scss             # 样式文件
│   ├── brand_logo_*.png     # CMU 标志
│   └── bg*.png              # 背景图片
├── template.qmd             # 英文模板
├── template_cn.qmd          # 中文模板
├── HOW_TO_USE.md           # 详细使用说明
└── README.md               # 本文件
```

## ⚙️ 配置选项

主题支持所有标准的 reveal.js 配置选项：

```yaml
format:
  cmu-revealjs:
    # 基本设置
    transition: fade           # 切换动画：none, fade, slide, convex, concave, zoom
    chalkboard: true          # 启用黑板功能
    toc: false               # 目录
    multiplex: false         # 多路传输
    
    # 尺寸设置
    width: 1250              # 幻灯片宽度
    height: 760              # 幻灯片高度
    
    # 代码设置
    code-block-height: 700px # 代码块高度
    
    # 其他功能
    slide-number: true       # 显示幻灯片编号
    preview-links: true      # 链接预览（默认开启）
```

## 📖 模板文件

项目包含两个完整的模板文件：

- **`template.qmd`** - 英文模板，展示所有功能特性
- **`template_cn.qmd`** - 中文模板，完整的本地化版本

两个模板都包含：
- 配色方案展示
- 列表和引用样式
- 数学公式渲染
- 代码高亮
- 图表和动画
- reveal.js 各种功能演示

## 🛠️ 开发和定制

如需定制主题，主要修改以下文件：

- **`_extensions/cmu/_extension.yml`** - 扩展配置
- **`_extensions/cmu/cmu.scss`** - 样式定义
- **`_extensions/cmu/brand_logo_*.png`** - 替换标志文件
- **`_extensions/cmu/bg*.png`** - 替换背景图片

## 📄 许可证

基于原始 UBD 主题开发，适用相同的开源许可证。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request 来改进这个主题。

---

**作者：** Feng Han 
**机构：** Chiang Mai University  
**基于：** [Quarto Clean Theme](https://github.com/grantmcdermott/quarto-revealjs-clean) by Grant McDermott
