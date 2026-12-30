# Tomato · 番茄小说风格 Typora 主题

![License](https://img.shields.io/badge/License-MIT-green) ![Typora](https://img.shields.io/badge/Typora-%E2%89%A51.0-blue) ![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)

> 面向**中文长文阅读**与**理工科笔记**的 Typora 双主题：小说式排版 × 莫兰迪定理盒 × 完整数学公式支持。
> 日间版 `tomato.css`（米黄纸面）/ 夜间版 `tomato-dark.css`（深灰纸面），两版同构、配色对应。

[English](./README.en.md) | [中文](./README.md)

**作者**：[Zhou Yifan](https://github.com/zyflzz) · 2026.12.30

## 预览

| 日间 | 夜间 |
| :----: | :----: |
| ![日间预览](./预览/日间.png) | ![夜间预览](./预览/夜间.png) |

---

## 特性

- **📖 小说式排版**：16px 正文、1.8 倍行距、首行缩进 2em、两端对齐；米黄「纸张」悬浮于桌面底色之上，A4 版面所见即所得
- **🎨 五色莫兰迪提示框**：`> [!NOTE]` 等五种语法渲染为「定理盒」——细实线框 + 浅色底 + 顶部骑缝实心标题标签，盒名本地化为中文（提醒 / 建议 / 重要 / 警告 / 注意）
- **∑ 数学公式完整支持**：行内公式不参与首行缩进（修复 Typora `md-inline-math` inline-block 机制带来的 2em 偏移）；行间公式强制居中、完整显示、无滚动条；公式不继承正文字距
- **🖼 图片自动居中**：独立图片段落自动居中、不参与首行缩进；图文混排段落不受影响；与自动编号插件的 `Figure x-x` 图注对齐
- **🧾 全要素适配**：表格（不缩进、居中）、代码块、引用、脚注、目录、列表、源码模式、打印导出
- **🌙 夜间版同构**：同一套莫兰迪色相提亮适配深灰纸面，日夜间观感一致
- **✍️ 变量驱动**：全部关键外观由 `:root` CSS 变量控制，改几个变量就是你的主题

## 文件结构

```
tomato-theme/
├── tomato.css              # 日间主题
├── tomato-dark.css         # 夜间主题
├── README.md               # 中文说明（本文件）
├── README.en.md            # English README
├── LICENSE                 # MIT
├── credits.md              # 鸣谢与字体版权说明
└── resources/
    └── sample.md           # 示例文档（建议配合主题预览）
```

## 安装

安装很简单：把 `tomato.css` 与 `tomato-dark.css` 复制到 Typora 的主题文件夹（不知道在哪的话：Typora → **文件 → 偏好设置 → 外观 → 打开主题文件夹**），重启 Typora，然后在菜单栏 **主题** 下拉菜单中选择 `Tomato` 或 `Tomato Dark` 即可。

> 无需安装任何字体也可正常使用（自动回退到系统字体）。若希望获得完整设计观感，推荐安装**方正兰亭黑简体**（见 [credits.md](./credits.md) 的字体版权提示）。

## 示例

`resources` 目录中的 `sample.md` 展示了本主题下小说排版、提示框、数学公式、表格、代码块、图片图注等全部要素的效果，可直接用 Typora 打开预览。

## 提示框配色

| 语法 | 盒名 | 莫兰迪色 | 标签 / 框线（日间） | 底色（日间） |
| ---- | ---- | ---- | ---- | ---- |
| `> [!NOTE]` | 提醒 | 雾霾蓝 | `#7D95AD` | `#EEF3F7` |
| `> [!TIP]` | 建议 | 鼠尾草绿 | `#7E9A8B` | `#EDF3EE` |
| `> [!IMPORTANT]` | 重要 | 灰藤紫 | `#8D7F9E` | `#F1EFF4` |
| `> [!WARNING]` | 警告 | 灰驼金 | `#AE8C5E` | `#F5EFE3` |
| `> [!CAUTION]` | 注意 | 陶土红 | `#AD7263` | `#F6ECE8` |

夜间版使用同一色相的提亮变体与半透明底色。仅支持 Typora 原生识别的五种类型（解析器白名单限制，`[!THEOREM]` 等自定义类型无法识别）。

## 自定义

打开 CSS 文件顶部的 `:root` 区块，修改变量即可：

| 变量 | 说明 | 默认值（日间） |
| ---- | ---- | ---- |
| `--novel-font` | 正文字体回退链 | 方正兰亭黑 → 系统无衬线 |
| `--novel-font-size` | 正文字号 | `16px` |
| `--novel-line-height` | 行间距 | `1.8` |
| `--novel-para-gap` | 段落间距 | `12px` |
| `--novel-indent` | 首行缩进 | `2em` |
| `--novel-page-width` | 纸张宽度 | `21cm` |
| `--novel-page-margin` | 页边距 | `1.8cm 2cm 1.2cm 2cm` |
| `--novel-bg` | 纸张底色 | `#F7F3E9` |
| `--novel-text` / `--novel-title` / `--novel-sub` | 正文 / 标题 / 次要文字色 | `#33302B` / `#1F1C18` / `#6E675C` |
| `--novel-accent` | 强调色（番茄红） | `#C8553D` |

提示框配色由 `--alert-frame`（框线 / 标签）与 `--alert-bg`（底色）两个变量控制，可在对应类型的选择器中单独修改。

## 与插件配合

主题与 [obgnail/typora_plugin](https://github.com/obgnail/typora_plugin) 的「自动编号」功能兼容：图片 / 表格图注（`Figure x-x` 等）已适配为居中显示、不参与首行缩进。图注的编号规则与文案由该插件控制，不属于本主题范畴。

## 已知限制

- Typora 提示框类型由解析器白名单决定，仅支持上述五种语法；
- 数学公式按「完整显示」策略渲染，超宽公式会探出纸面边缘而不出现滚动条；
- 图片采用 CSS 居中方案，编辑器内不做 LaTeX 式图文环绕。

## 授权

本项目以 [MIT License](./LICENSE) 发布，Copyright (c) 2026 Zhou Yifan（[zyflzz](https://github.com/zyflzz)）。设计灵感与上游项目见 [credits.md](./credits.md)。
