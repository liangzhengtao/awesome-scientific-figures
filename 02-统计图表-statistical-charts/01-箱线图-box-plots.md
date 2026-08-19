# 04-箱线图 Box Plots

> Distribution and outlier visualization for scientific publications.

## When to Use | 适用场景

- Comparing distributions across multiple groups
- Identifying outliers and extreme values
- Summarizing median, quartiles, and range
- Showing data spread with minimal assumptions about distribution shape
- Quality control and experimental consistency assessment

**Not ideal for:** Showing exact distribution shape (use violin plots), continuous trends (use line charts), small samples n < 5 (show individual points instead).

---

## Code Templates | 代码模板

### Python — matplotlib (box + strip overlay)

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

np.random.seed(42)
data = [
    np.random.normal(10, 2, 50),
    np.random.normal(12, 3, 50),
    np.random.normal(9, 1.5, 50),
    np.random.normal(14, 4, 50),
]
labels = ['Group A', 'Group B', 'Group C', 'Group D']

fig, ax = plt.subplots(figsize=(3.5, 3))

bp = ax.boxplot(data, labels=labels, widths=0.5, patch_artist=True,
                boxprops=dict(linewidth=0.8),
                whiskerprops=dict(linewidth=0.8),
                capprops=dict(linewidth=0.8),
                medianprops=dict(color='black', linewidth=1.2),
                flierprops=dict(marker='o', markersize=3, markerfacecolor='gray',
                                markeredgecolor='gray', alpha=0.5))

colors = ['#2166ac', '#b2182b', '#4daf4a', '#ff7f00']
for patch, color in zip(bp['boxes'], colors):
    patch.set_facecolor(color)
    patch.set_alpha(0.7)

# Overlay individual points (strip plot)
for i, (d, label) in enumerate(zip(data, labels)):
    jitter = np.random.normal(0, 0.04, size=len(d))
    ax.scatter(np.full_like(d, i + 1) + jitter, d, s=8, alpha=0.4,
               color='black', zorder=3, linewidth=0)

ax.set_ylabel('Measurement (units)')
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.tick_params(direction='in')

fig.savefig('box_plot.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — seaborn (horizontal grouped)

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

np.random.seed(42)
df = pd.DataFrame({
    'value': np.concatenate([
        np.random.normal(10, 2, 50),
        np.random.normal(12, 3, 50),
        np.random.normal(9, 1.5, 50),
        np.random.normal(14, 4, 50),
    ]),
    'group': np.repeat(['A', 'B', 'C', 'D'], 50),
    'condition': np.tile(np.repeat(['Ctrl', 'Treat'], 25), 4),
})

fig, ax = plt.subplots(figsize=(4, 3.5))
sns.boxplot(data=df, x='group', y='value', hue='condition',
            palette=['#2166ac', '#b2182b'], width=0.6,
            linewidth=0.8, fliersize=3, ax=ax)
sns.stripplot(data=df, x='group', y='value', hue='condition',
              dodge=True, size=2, alpha=0.3, color='black',
              legend=False, ax=ax)

ax.set_xlabel('Group')
ax.set_ylabel('Measurement (units)')
ax.legend(frameon=False, fontsize=8, title=None)
sns.despine(ax=ax)
fig.savefig('box_grouped.pdf', bbox_inches='tight')
plt.close(fig)
```

### R — ggplot2 (violin + box combo)

```r
library(ggplot2)

set.seed(42)
df <- data.frame(
  value = c(rnorm(50, 10, 2), rnorm(50, 12, 3),
            rnorm(50, 9, 1.5), rnorm(50, 14, 4)),
  group = rep(c("A", "B", "C", "D"), each = 50)
)

p <- ggplot(df, aes(x = group, y = value, fill = group)) +
  geom_violin(alpha = 0.4, linewidth = 0.5, width = 0.8) +
  geom_boxplot(width = 0.2, alpha = 0.8, outlier.shape = NA,
               linewidth = 0.5) +
  geom_jitter(width = 0.05, size = 0.8, alpha = 0.3) +
  scale_fill_manual(values = c("#2166ac", "#b2182b", "#4daf4a", "#ff7f00")) +
  labs(x = "Group", y = "Measurement (units)") +
  theme_classic(base_size = 10, base_family = "serif") +
  theme(legend.position = "none")

ggsave("violin_box.pdf", p, width = 3.5, height = 3, units = "in")
```

---

## Style Specifications | 样式规范

### Box Plot Anatomy

```
 whisker (1.5×IQR)    ┌─── 75th percentile (Q3)
         │            │
    ─────┼────────────┤
         │     ─── ───├─── Median (Q2)
    ─────┼────────────┤
         │            │
         │            └─── 25th percentile (Q1)
         │
      outlier          whisker (1.5×IQR)
```

### Key Parameters

| Element     | Setting                   | Purpose                          |
|------------|--------------------------|----------------------------------|
| Width      | 0.4–0.6                  | Not too wide, not too thin       |
| Whiskers   | 1.5 × IQR (default)     | Standard outlier threshold       |
| Median line| Black, 1.2pt             | Stand out from box fill          |
| Outliers   | Small circles, 50% alpha | Visible but not dominant         |
| Jitter     | width = 0.04–0.06        | Prevents point overlap           |

### Overlay Strategies

- **Strip plot**: Individual points with jitter (best for n < 100)
- **Violin + box**: Show shape + summary (best for n > 100)
- **Sina plot**: Beeswarm-style point arrangement (n < 200)

---

## Common Pitfalls | 常见错误

1. **Box plots hide bimodality** — A symmetric box can hide two peaks; check with violin or histogram
2. **Small sample box plots** — n < 10: just show individual points; box stats are unreliable
3. **Not showing individual points** — Always overlay points when n < 50
4. **Confusing whiskers with min/max** — Whiskers extend to 1.5×IQR, not min/max (by default)
5. **Too many categories** — More than 6–8 groups becomes cluttered; consider faceting
6. **Comparing means with box plots** — Boxes show medians by default; if comparing means, annotate explicitly

---

## 中文版本 | Chinese Summary

### 什么时候用箱线图？

- 比较**多个组别的数据分布**
- 快速识别中位数、四分位数和异常值
- 评估数据的离散程度和对称性

### 核心要点

```python
# 基础箱线图 + 散点叠加
bp = ax.boxplot(data, labels=labels, widths=0.5, patch_artist=True)
# 叠加原始数据点
ax.scatter(jittered_x, y, s=8, alpha=0.4, color='black')
```

### 注意事项

- n < 10 时不要用箱线图，直接展示原始数据点
- 箱线图会隐藏双峰分布，配合小提琴图检查
- 须线（whisker）默认是 1.5×IQR，不是最大最小值
- 始终叠加原始数据点（strip plot/jitter），尤其是 n < 50
- 中位线用黑色加粗，与箱体颜色区分
- 超过 6-8 个组别时改用分面图
