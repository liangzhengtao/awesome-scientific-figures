# 01-折线图 Line Charts

> Time series visualization and trend analysis for scientific publications.

## When to Use | 适用场景

- Time series data (温度变化、股价走势、实验监测)
- Trend comparison across multiple groups/conditions
- Before-after intervention analysis
- Continuous variable tracking over ordered categories
- Rate of change visualization (derivatives, slopes)

**Not ideal for:** Discrete categorical comparisons (use bar charts), distribution analysis (use violin/box plots).

---

## Code Templates | 代码模板

### Python — matplotlib

```python
import matplotlib.pyplot as plt
import numpy as np

# Publication-quality defaults
plt.rcParams.update({
    'font.family': 'serif',
    'font.serif': ['Times New Roman', 'DejaVu Serif'],
    'font.size': 10,
    'axes.labelsize': 11,
    'axes.titlesize': 12,
    'legend.fontsize': 9,
    'xtick.labelsize': 9,
    'ytick.labelsize': 9,
    'figure.dpi': 300,
    'savefig.dpi': 300,
    'savefig.bbox': 'tight',
    'axes.linewidth': 0.8,
    'lines.linewidth': 1.5,
})

fig, ax = plt.subplots(figsize=(3.5, 2.625))  # single-column width

x = np.linspace(0, 10, 100)
for i, (label, color) in enumerate(zip(
    ['Control', 'Treatment A', 'Treatment B'],
    ['#2166ac', '#b2182b', '#4daf4a']
)):
    y = np.sin(x + i * 0.5) + np.random.normal(0, 0.1, 100)
    ax.plot(x, y, label=label, color=color, linewidth=1.2)
    ax.fill_between(x, y - 0.2, y + 0.2, alpha=0.15, color=color)

ax.set_xlabel('Time (h)')
ax.set_ylabel('Signal Intensity (a.u.)')
ax.legend(frameon=False, loc='upper right')
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.tick_params(direction='in', which='both')

fig.savefig('line_chart.pdf', bbox_inches='tight')
fig.savefig('line_chart.png', dpi=300, bbox_inches='tight')
plt.close(fig)
```

### Python — seaborn

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt

# Long-format data
df = pd.DataFrame({
    'time': np.tile(np.linspace(0, 10, 50), 3),
    'value': np.concatenate([np.sin(np.linspace(0, 10, 50) + i) for i in range(3)]),
    'group': np.repeat(['Control', 'Treatment A', 'Treatment B'], 50)
})

fig, ax = plt.subplots(figsize=(3.5, 2.625))
sns.lineplot(data=df, x='time', y='value', hue='group',
             palette=['#2166ac', '#b2182b', '#4daf4a'],
             linewidth=1.2, ax=ax)
ax.legend(frameon=False)
sns.despine(ax=ax)
fig.savefig('line_chart_seaborn.pdf', bbox_inches='tight')
plt.close(fig)
```

### R — ggplot2

```r
library(ggplot2)

df <- data.frame(
  time = rep(seq(0, 10, length.out = 50), 3),
  value = c(sin(seq(0, 10, length.out = 50)),
            sin(seq(0, 10, length.out = 50) + 0.5),
            sin(seq(0, 10, length.out = 50) + 1.0)),
  group = rep(c("Control", "Treatment A", "Treatment B"), each = 50)
)

p <- ggplot(df, aes(x = time, y = value, color = group, fill = group)) +
  geom_line(linewidth = 0.8) +
  geom_ribbon(aes(ymin = value - 0.2, ymax = value + 0.2),
              alpha = 0.15, colour = NA) +
  scale_color_manual(values = c("#2166ac", "#b2182b", "#4daf4a")) +
  scale_fill_manual(values = c("#2166ac", "#b2182b", "#4daf4a")) +
  labs(x = "Time (h)", y = "Signal Intensity (a.u.)") +
  theme_classic(base_size = 10, base_family = "serif") +
  theme(legend.position = c(0.85, 0.85),
        legend.title = element_blank(),
        legend.background = element_blank())

ggsave("line_chart.pdf", p, width = 3.5, height = 2.625, units = "in")
```

---

## Style Specifications | 样式规范

### Journal Requirements

| Journal      | Width (single) | Width (double) | Font        | Format   |
|-------------|---------------|---------------|-------------|----------|
| Nature      | 89 mm         | 183 mm        | Arial 8pt  | PDF/EPS  |
| Science     | 3.3 in        | 7 in          | Arial 8pt  | PDF/EPS  |
| IEEE        | 3.5 in        | 7.16 in       | Times 8pt  | EPS/PDF  |
| ACS         | 3.25 in       | 7 in          | Helvetica  | PDF/EPS  |

### Color Recommendations

- Use colorblind-safe palettes: `viridis`, `cividis`, or ColorBrewer `Set2`
- Avoid red-green combinations (~8% of males are colorblind)
- Ensure grayscale legibility (print journals may not use color)
- Use line style (dashed/dotted) as secondary encoding

### Tick and Grid Guidelines

- Ticks point inward (`direction='in'`)
- Remove top and right spines for 2D plots
- No grid lines unless reading exact values matters
- Tick density: 4–6 ticks per axis

---

## Common Pitfalls | 常见错误

1. **Too many lines** — Limit to 4–5 groups; use faceted subplots for more
2. **Missing uncertainty bands** — Always show CI/SD/SE when replicates exist
3. **Inappropriate smoothing** — Smoothing can hide bimodal distributions; show raw data when n < 20
4. **3D line charts** — Almost never appropriate; use color or faceting instead
5. **Log axis without label** — Always label log axes with `10^n` notation
6. **Legend inside data** — Place legend where it does not obscure trends

---

## 中文版本 | Chinese Summary

### 什么时候用折线图？

- 展示数据随时间的**连续变化趋势**
- 比较多个组别在同一时间轴上的表现
- 观察增长率、下降速率等变化率信息

### 核心要点

```python
# 期刊三件套：宋体/Times、300dpi、tight layout
plt.rcParams['font.family'] = 'serif'
plt.rcParams['figure.dpi'] = 300
plt.rcParams['savefig.bbox'] = 'tight'

# 单栏图宽度：3.5英寸 (89mm)
fig, ax = plt.subplots(figsize=(3.5, 2.625))
```

### 注意事项

- 线条不超过 4-5 条，过多时改用分面图（facet）
- 必须展示误差带（置信区间/标准差）
- 使用色盲友好配色，兼顾灰度打印
- 去掉上边框和右边框（despine）
- 刻度朝内（tick direction = in）
