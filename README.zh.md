# Awesome Scientific Figures — 中文版

> 让你的论文图表从"能看"变成"好看"。13 个科研绘图技能，覆盖 Python、R、LaTeX。

[English](README.md) | 中文

---

## 简介

这是一个**科研绑图技能合集**，专为需要在论文中制作高质量图表的研究者设计。每个技能文件包含完整的代码模板、样式规范和最佳实践，覆盖从基础数据图表到期刊格式化的全流程。

## 技能目录

### 📊 01-数据可视化 Data Visualization

| 编号 | 文件 | 说明 |
|------|------|------|
| 01 | [折线图 Line Charts](01-数据可视化-data-visualization/01-折线图-line-charts.md) | 时间序列和趋势可视化 |
| 02 | [柱状图 Bar Charts](01-数据可视化-data-visualization/02-柱状图-bar-charts.md) | 分类比较和误差线 |
| 03 | [散点图 Scatter Plots](01-数据可视化-data-visualization/03-散点图-scatter-plots.md) | 相关性分析和回归可视化 |

### 📈 02-统计图表 Statistical Charts

| 编号 | 文件 | 说明 |
|------|------|------|
| 04 | [箱线图 Box Plots](02-统计图表-statistical-charts/01-箱线图-box-plots.md) | 数据分布和异常值检测 |
| 05 | [热力图 Heatmaps](02-统计图表-statistical-charts/02-热力图-heatmaps.md) | 相关性矩阵和聚类热图 |
| 06 | [小提琴图 Violin Plots](02-统计图表-statistical-charts/03-小提琴图-violin-plots.md) | 完整分布形状可视化 |

### 🔧 03-示意图 Schematic Diagrams

| 编号 | 文件 | 说明 |
|------|------|------|
| 07 | [流程图 Flowcharts](03-示意图-schematic-diagrams/01-流程图-flowcharts.md) | 流程和工作流图 |
| 08 | [架构图 Architecture Diagrams](03-示意图-schematic-diagrams/02-架构图-architecture-diagrams.md) | 系统和方法架构图 |
| 09 | [神经网络图 Neural Network Diagrams](03-示意图-schematic-diagrams/03-神经网络图-neural-network-diagrams.md) | 深度学习模型可视化 |

### 📐 04-期刊格式化 Journal Formatting

| 编号 | 文件 | 说明 |
|------|------|------|
| 10 | [期刊规范 Journal Specs](04-期刊格式化-journal-formatting/01-期刊规范-journal-specs.md) | IEEE、Nature、Science、ACS 图表规范 |
| 11 | [多图排版 Multi-Panel Layouts](04-期刊格式化-journal-formatting/02-多图排版-multi-panel-layouts.md) | 多面板图组合排版 |

### 🛠 05-工具对比 Tool Comparison

| 编号 | 文件 | 说明 |
|------|------|------|
| 12 | [Python绑图 Python Plotting](05-工具对比-tool-comparison/01-Python绑图-python-plotting.md) | matplotlib、seaborn、plotly 对比 |
| 13 | [R绑图 R Plotting](05-工具对比-tool-comparison/02-R绑图-r-plotting.md) | ggplot2 和 R 可视化生态 |

---

## 快速开始

### 安装依赖

```bash
# Python 依赖
pip install matplotlib seaborn plotly numpy scipy pandas

# R 依赖
install.packages(c("ggplot2", "patchwork", "pheatmap", "ggrepel"))
```

### 使用流程

1. **确定图表类型** — 根据数据特点选择合适的图表
2. **打开技能文件** — 从上面的目录进入对应文件
3. **复制代码模板** — Python 或 R 版本
4. **替换数据** — 将示例数据替换为你的数据
5. **调整样式** — 根据目标期刊修改参数
6. **导出图表** — PDF（矢量）或 TIFF（300 dpi 光栅）

### 示例：Nature 单栏图

```python
import matplotlib.pyplot as plt

# Nature 预设
plt.rcParams.update({
    'font.sans-serif': ['Arial', 'Helvetica'],
    'font.size': 7,
    'axes.linewidth': 0.5,
    'figure.dpi': 300,
    'savefig.bbox': 'tight',
})

# 创建单栏图（89mm = 3.5in）
fig, ax = plt.subplots(figsize=(3.5, 2.625))

# 你的数据和绘图代码
ax.plot([1, 2, 3, 4], [1, 4, 2, 8], color='#0072B2', linewidth=1.2)
ax.set_xlabel('Time (h)')
ax.set_ylabel('Response')
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)

# 导出矢量格式
fig.savefig('figure1.pdf', bbox_inches='tight')
```

---

## 期刊尺寸速查表

| 期刊 | 单栏宽度 | 双栏宽度 | 字体 | 最小字号 | 格式 |
|------|---------|---------|------|---------|------|
| Nature | 89mm | 183mm | Arial | 6pt | PDF/EPS |
| Science | 85mm | 178mm | Arial | 6pt | PDF/EPS |
| IEEE | 88mm | 181mm | Times | 8pt | EPS/PDF |
| ACS | 83mm | 178mm | Helvetica | 6pt | PDF/EPS |
| Cell | 85mm | 178mm | Helvetica | 6pt | PDF/EPS |

---

## 设计原则

1. **色盲友好** — 全文使用 Wong 色板（Nature Methods 2011）
2. **矢量优先** — PDF/EPS 格式，字体不栅格化
3. **简洁克制** — 去掉不必要的装饰，让数据说话
4. **规范统一** — 同一论文中颜色、字体、标注风格一致
5. **可复现** — 所有代码可直接运行，数据可替换

---

## 参与贡献

请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

[MIT](LICENSE) © liangzhengtao

## 安全

请参阅 [SECURITY.md](SECURITY.md)。
