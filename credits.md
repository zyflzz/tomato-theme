# 鸣谢 / Credits

- **作者**：Zhou Yifan（GitHub：[zyflzz](https://github.com/zyflzz)）
- **完成日期**：2026.12.30
- **开源协议**：MIT

---

## 设计灵感

本主题的完成离不开以下三个来源：

### 1. FunMathArticles —— Overleaf LaTeX 模板

- 链接：<https://www.overleaf.com/latex/templates/funmatharticles/zzrqygxfjtfq>
- 作者：shzaiz
- 协议：Creative Commons CC BY 4.0
- 简介：一个适用于活泼的中文数学文章的模板

> Tomato 主题中最具辨识度的「定理盒」——细实线框、浅色底、顶部左侧骑缝实心标题标签（注释 / 引理 / 定理 / 约定等）——正是对这一模板风格的致敬与 CSS 复刻。

### 2. 番茄小说 × 莫兰迪色系

> 主题的整体配色来自番茄小说：米黄色的阅读纸面、温暖而不刺眼的正文颜色、番茄红的强调色。提示框与点缀色则搭配莫兰迪低饱和色系（雾霾蓝、鼠尾草绿、灰藤紫、灰驼金、陶土红），让功能框在小说气质的版面里保持安静。

### 3. typora-latex-theme

- 链接：<https://github.com/Keldos-Li/typora-latex-theme>
- 作者：Keldos-Li 及社区贡献者
- 协议：GPL-3.0

> **本主题基于 typora-latex-theme 完成。** 该项目「让 Typora 拥有 LaTeX 论文级排版」的目标与诸多实现细节（页面设定、标题编号、导出适配等）是本主题的起点与地基，在此向该项目及其所有贡献者致谢。

---

## AI 辅助

本主题在开发过程中使用了大语言模型 **GLM-5.3-Flash**（智谱 Z.ai）辅助完成部分工作：

- 兼容性问题的定位与调试（例如行内公式缩进与 Typora 编辑器真实 DOM 结构的适配、提示框样式的选择器适配等）；
- 部分样式代码与插件补丁的辅助编写；
- 示例文档中的配图（`resources/assets/dead-reckoning.jpg`）亦由 GLM-5.3-Flash 生成；
- 部分文字的编写和翻译。

需求的定义、方案的取舍与最终验收均由作者本人完成。

---

## 字体

主题按以下优先级引用字体，全部缺失时会回退到系统无衬线字体：

| 用途 | 字体 |
| ---- | ---- |
| 正文（中文首选） | 方正兰亭黑简体（FZLanTingHeiS） |
| 正文（回退链） | PingFang SC / Hiragino Sans GB / Microsoft YaHei（微软雅黑）/ Source Han Sans SC / Noto Sans CJK SC |
| 代码 | SF Mono / JetBrains Mono / Fira Code / Consolas / Courier New |

> **字体版权提示**：方正兰亭黑为北京北大方正电子有限公司的商业字体，本主题仅在字体回退链中引用其名称，不随主题分发字体文件。若您在公开发布的出版物中使用该字体，请自行向方正字库取得相应授权。
