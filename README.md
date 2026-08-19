# Awesome Scientific Figures

> 让你的论文图表从"能看"变成"好看"。13 个科研绘图技能，覆盖 Python、R、LaTeX。

[English](#overview) | [中文](#中文概览)

---

## Overview

A curated collection of AI skills for creating **publication-quality scientific figures**. Each skill file contains complete code templates, style specifications, and best practices for a specific chart type or workflow.

### Why This Exists

Every researcher has faced the same frustration: the data is solid, the analysis is sound, but the figures look like they were made in Excel 2003. This repository distills years of visualization best practices into actionable, copy-paste-ready templates.

### What's Inside

| # | Skill | Description |
|---|-------|------------|
| 01 | [折线图 Line Charts](01-数据可视化-data-visualization/01-折线图-line-charts.md) | Time series and trend visualization |
| 02 | [柱状图 Bar Charts](01-数据可视化-data-visualization/02-柱状图-bar-charts.md) | Categorical comparison with error bars |
| 03 | [散点图 Scatter Plots](01-数据可视化-data-visualization/03-散点图-scatter-plots.md) | Correlation and regression visualization |
| 04 | [箱线图 Box Plots](02-统计图表-statistical-charts/01-箱线图-box-plots.md) | Distribution summary with outlier detection |
| 05 | [热力图 Heatmaps](02-统计图表-statistical-charts/02-热力图-heatmaps.md) | Correlation matrices and clustered heatmaps |
| 06 | [小提琴图 Violin Plots](02-统计图表-statistical-charts/03-小提琴图-violin-plots.md) | Full distribution shape visualization |
| 07 | [流程图 Flowcharts](03-示意图-schematic-diagrams/01-流程图-flowcharts.md) | Process and workflow diagrams |
| 08 | [架构图 Architecture Diagrams](03-示意图-schematic-diagrams/02-架构图-architecture-diagrams.md) | System and method architecture |
| 09 | [神经网络图 Neural Network Diagrams](03-示意图-schematic-diagrams/03-神经网络图-neural-network-diagrams.md) | Deep learning model visualization |
| 10 | [期刊规范 Journal Specs](04-期刊格式化-journal-formatting/01-期刊规范-journal-specs.md) | IEEE, Nature, Science, ACS figure requirements |
| 11 | [多图排版 Multi-Panel Layouts](04-期刊格式化-journal-formatting/02-多图排版-multi-panel-layouts.md) | Composite figure composition |
| 12 | [Python绑图 Python Plotting](05-工具对比-tool-comparison/01-Python绑图-python-plotting.md) | matplotlib, seaborn, plotly comparison |
| 13 | [R绑图 R Plotting](05-工具对比-tool-comparison/02-R绑图-r-plotting.md) | ggplot2 and R visualization ecosystem |

### Features

- **Bilingual** — Every skill file has English instructions + 中文版本
- **Copy-paste ready** — Complete, runnable code templates for Python and R
- **Journal-specific** — Presets for Nature, Science, IEEE, ACS, Cell, PNAS
- **Colorblind-safe** — Wong palette (Nature Methods 2011) used throughout
- **Best practices** — Common pitfalls and anti-patterns documented

---

## 中文概览

> 13 个科研绘图技能，让你的论文图表从"能看"变成"好看"。

### 包含内容

| 类别 | 技能数 | 内容 |
|------|-------|------|
| 数据可视化 | 3 | 折线图、柱状图、散点图 |
| 统计图表 | 3 | 箱线图、热力图、小提琴图 |
| 示意图 | 3 | 流程图、架构图、神经网络图 |
| 期刊格式化 | 2 | 期刊规范、多图排版 |
| 工具对比 | 2 | Python 绑图、R 绑图 |

### 特点

- **中英双语** — 每个技能文件都有英文说明和中文版本
- **即用代码** — Python 和 R 完整可运行模板
- **期刊规范** — Nature、Science、IEEE、ACS 预设
- **色盲友好** — 全文使用 Wong 配色方案
- **避坑指南** — 常见错误和反模式

### 快速开始

```python
# 1. 选择目标期刊
# 2. 打开对应的技能文件
# 3. 复制代码模板
# 4. 替换数据和标签
# 5. 导出 PDF/EPS

# 示例：Nature 单栏图
import matplotlib.pyplot as plt
plt.rcParams['font.sans-serif'] = ['Arial']
plt.rcParams['font.size'] = 7
plt.rcParams['figure.dpi'] = 300

fig, ax = plt.subplots(figsize=(3.5, 2.625))
ax.plot([1, 2, 3], [1, 4, 9])
fig.savefig('figure1.pdf', bbox_inches='tight')
```

---

## Getting Started

### Prerequisites

```bash
# Python
pip install matplotlib seaborn plotly numpy scipy pandas

# R
install.packages(c("ggplot2", "patchwork", "pheatmap", "ggrepel"))
```

### Usage

1. Browse the skill files above
2. Copy the code template for your chart type
3. Replace sample data with your data
4. Adjust style parameters for your target journal
5. Export as PDF (vector) or TIFF (raster, 300 dpi)

---

## Journal Quick Reference

| Journal | Width | Font | Format |
|---------|-------|------|--------|
| Nature | 89mm | Arial 6pt+ | PDF/EPS |
| Science | 85mm | Arial 6pt+ | PDF/EPS |
| IEEE | 88mm | Times 8pt+ | EPS/PDF |
| ACS | 83mm | Helvetica 6pt+ | PDF/EPS |
| Cell | 85mm | Helvetica 6pt+ | PDF/EPS |

---

## See Also

- [awesome-research-skills](https://github.com/anthropics/awesome-research-skills) — Research workflow skills
- [awesome-skills](https://github.com/anthropics/awesome-skills) — General-purpose AI skills
- [paper-grill](https://github.com/anthropics/paper-grill) — Paper review and critique
- [awesome-research-figures](https://github.com/anthropics/awesome-research-figures) — Figure templates

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

[MIT](LICENSE) © liangzhengtao

## Security

See [SECURITY.md](SECURITY.md) for reporting vulnerabilities.
