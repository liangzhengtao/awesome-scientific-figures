# 02-柱状图 Bar Charts

> Categorical comparison visualization for scientific publications.

## When to Use | 适用场景

- Comparing means/medians across discrete categories
- Showing counts or frequencies of categorical data
- Presenting before-after or control-treatment differences
- Displaying proportions (stacked or grouped bars)
- Presenting ranked metrics or scores

**Not ideal for:** Continuous trends (use line charts), distribution shape (use violin/box), correlation (use scatter).

---

## Code Templates | 代码模板

### Python — matplotlib (grouped bars)

```python
import matplotlib.pyplot as plt
import numpy as np

plt.rcParams.update({
    'font.family': 'serif',
    'font.size': 10,
    'axes.linewidth': 0.8,
    'figure.dpi': 300,
    'savefig.dpi': 300,
    'savefig.bbox': 'tight',
})

categories = ['Method A', 'Method B', 'Method C', 'Method D']
metrics = {
    'Accuracy':  [0.85, 0.78, 0.92, 0.88],
    'Precision': [0.82, 0.75, 0.89, 0.86],
    'Recall':    [0.87, 0.80, 0.94, 0.83],
}
errors = {
    'Accuracy':  [0.03, 0.04, 0.02, 0.03],
    'Precision': [0.04, 0.05, 0.03, 0.04],
    'Recall':    [0.03, 0.04, 0.02, 0.05],
}

x = np.arange(len(categories))
width = 0.25
colors = ['#2166ac', '#b2182b', '#4daf4a']

fig, ax = plt.subplots(figsize=(3.5, 2.625))

for i, (metric, vals) in enumerate(metrics.items()):
    offset = (i - 1) * width
    bars = ax.bar(x + offset, vals, width, label=metric,
                  color=colors[i], edgecolor='black', linewidth=0.5,
                  yerr=errors[metric], capsize=3, error_kw={'linewidth': 0.8})

ax.set_ylabel('Score')
ax.set_xticks(x)
ax.set_xticklabels(categories)
ax.set_ylim(0, 1.05)
ax.legend(frameon=False, fontsize=8)
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.tick_params(direction='in')

fig.savefig('grouped_bar.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — horizontal bar (ranking)

```python
import matplotlib.pyplot as plt
import numpy as np

methods = ['Transformer', 'CNN', 'RNN', 'SVM', 'Random Forest']
scores = [0.95, 0.91, 0.87, 0.82, 0.79]
ci_low = [0.93, 0.89, 0.84, 0.79, 0.76]
ci_high = [0.97, 0.93, 0.90, 0.85, 0.82]

fig, ax = plt.subplots(figsize=(3.5, 3))
y_pos = np.arange(len(methods))

ax.barh(y_pos, scores, height=0.6, color='#2166ac',
        edgecolor='black', linewidth=0.5)
ax.errorbar(scores, y_pos,
            xerr=[np.array(scores) - np.array(ci_low),
                  np.array(ci_high) - np.array(scores)],
            fmt='none', ecolor='black', capsize=3, linewidth=0.8)

ax.set_yticks(y_pos)
ax.set_yticklabels(methods)
ax.set_xlabel('Accuracy')
ax.invert_yaxis()
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.tick_params(direction='in')
ax.set_xlim(0.7, 1.0)

fig.savefig('horizontal_bar.pdf', bbox_inches='tight')
plt.close(fig)
```

### R — ggplot2 (grouped bars)

```r
library(ggplot2)

df <- data.frame(
  method = rep(c("Method A", "Method B", "Method C", "Method D"), 3),
  metric = rep(c("Accuracy", "Precision", "Recall"), each = 4),
  value  = c(0.85, 0.78, 0.92, 0.88,
             0.82, 0.75, 0.89, 0.86,
             0.87, 0.80, 0.94, 0.83),
  se     = c(0.03, 0.04, 0.02, 0.03,
             0.04, 0.05, 0.03, 0.04,
             0.03, 0.04, 0.02, 0.05)
)

p <- ggplot(df, aes(x = method, y = value, fill = metric)) +
  geom_col(position = position_dodge(0.75), width = 0.65,
           color = "black", linewidth = 0.3) +
  geom_errorbar(aes(ymin = value - se, ymax = value + se),
                position = position_dodge(0.75), width = 0.2,
                linewidth = 0.5) +
  scale_fill_manual(values = c("#2166ac", "#b2182b", "#4daf4a")) +
  labs(x = NULL, y = "Score") +
  coord_cartesian(ylim = c(0, 1.05)) +
  theme_classic(base_size = 10, base_family = "serif") +
  theme(legend.position = "top",
        legend.title = element_blank(),
        axis.ticks = element_line(linewidth = 0.5))

ggsave("grouped_bar.pdf", p, width = 3.5, height = 2.625, units = "in")
```

---

## Style Specifications | 样式规范

### Bar Width and Spacing

- Single bars: bar width 60–80% of category spacing
- Grouped bars: bar width 25–35% per group, gap between groups 15–20%
- Stacked bars: full width, thin gap between segments

### Error Bars

- Always show error bars for means (SD, SE, or 95% CI)
- Label which measure is used: "error bars = ±1 SD"
- Cap size: 3–4 pt
- Error bar line width: 0.8 pt

### Baseline Rules

- Bar charts **must start at zero** — truncating the y-axis exaggerates differences
- If values are very similar, consider a dot plot instead
- For log-scale data, use a dot plot with log axis, not bars

### Color Guidance

- Different colors for different categories (not different shades of same hue)
- Use pattern fills (hatching) for grayscale journals
- Limit to 3–4 categories per group; use faceting for more

---

## Common Pitfalls | 常见错误

1. **Y-axis not starting at zero** — This is the #1 misleading chart mistake
2. **No error bars** — Bars without uncertainty imply false precision
3. **Too many grouped bars** — More than 4 groups becomes unreadable; facet instead
4. **Pie charts disguised as bars** — Stacked bars with many segments are hard to compare
5. **Using bars for continuous data** — Line charts are better for continuous x-axes
6. **Decorative 3D bars** — 3D distorts perception of bar heights; always use 2D
7. **Inconsistent color meaning** — Same category must always have same color across figures

---

## 中文版本 | Chinese Summary

### 什么时候用柱状图？

- 比较**离散类别**之间的数值差异（方法对比、组间比较）
- 展示计数、频率或百分比
- 呈现排序后的结果或评分

### 核心要点

```python
# 关键原则：Y轴必须从零开始！
ax.set_ylim(0, max_value * 1.1)

# 误差线必不可少
ax.bar(x, values, yerr=errors, capsize=3)

# 分组柱状图间距
width = 0.25  # 每根柱子的宽度
offset = (i - 1) * width  # 组内偏移
```

### 注意事项

- **Y轴必须从零开始**，否则会夸大差异
- 必须加误差线（标准差/标准误/置信区间），并注明是哪种
- 分组不超过 4 个，过多时改用分面图
- 使用色盲友好配色，灰度下也要可区分
- 禁用 3D 效果，只用 2D
- 相似数值建议用点图（dot plot）代替柱状图
