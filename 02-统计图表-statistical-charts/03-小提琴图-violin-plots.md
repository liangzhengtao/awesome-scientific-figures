# 06-小提琴图 Violin Plots

> Distribution shape visualization for scientific publications.

## When to Use | 适用场景

- Comparing distribution shapes across groups (unimodal, bimodal, skewed)
- Showing probability density alongside summary statistics
- Visualizing multimodal data where box plots hide the true shape
- Large sample comparisons (n > 100) where strip plots are overplotted
- Combining distribution shape with median/IQR summary

**Not ideal for:** Small samples n < 30 (show individual points), precise value reading (use box plots or tables), categorical comparisons with very different n.

---

## Code Templates | 代码模板

### Python — matplotlib (custom violin)

```python
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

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
    np.random.normal(10, 2, 200),
    np.concatenate([np.random.normal(8, 1, 100), np.random.normal(13, 1, 100)]),  # bimodal
    np.random.exponential(3, 200) + 5,  # skewed
]
labels = ['Unimodal', 'Bimodal', 'Right-skewed']

fig, ax = plt.subplots(figsize=(4, 3))

parts = ax.violinplot(data, positions=range(1, 4), showmeans=False,
                       showmedians=True, showextrema=True)

colors = ['#2166ac', '#b2182b', '#4daf4a']
for i, (pc, color) in enumerate(zip(parts['bodies'], colors)):
    pc.set_facecolor(color)
    pc.set_alpha(0.7)
    pc.set_linewidth(0.8)

parts['cmedians'].set_color('black')
parts['cmedians'].set_linewidth(1.5)
parts['cmins'].set_linewidth(0.8)
parts['cmaxes'].set_linewidth(0.8)
parts['cbars'].set_linewidth(0.8)

ax.set_xticks(range(1, 4))
ax.set_xticklabels(labels)
ax.set_ylabel('Value')
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.tick_params(direction='in')

fig.savefig('violin_plot.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — seaborn (violin + strip overlay)

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

np.random.seed(42)
df = pd.DataFrame({
    'value': np.concatenate([
        np.random.normal(10, 2, 200),
        np.random.normal(12, 3, 200),
        np.random.normal(9, 1.5, 200),
    ]),
    'group': np.repeat(['Control', 'Treatment A', 'Treatment B'], 200),
    'sex': np.tile(np.repeat(['M', 'F'], 100), 3),
})

fig, ax = plt.subplots(figsize=(5, 3.5))

# Inner='quartile' shows Q1, Q2, Q3 lines
sns.violinplot(data=df, x='group', y='value', hue='sex',
               split=True, inner='quartile', palette=['#2166ac', '#b2182b'],
               linewidth=0.8, ax=ax)

ax.set_xlabel('')
ax.set_ylabel('Value')
ax.legend(frameon=False, fontsize=8, title='Sex')
sns.despine(ax=ax)

fig.savefig('violin_split.pdf', bbox_inches='tight')
plt.close(fig)
```

### R — ggplot2 (half violin + jitter)

```r
library(ggplot2)
library(gghalves)

set.seed(42)
df <- data.frame(
  value = c(rnorm(200, 10, 2), rnorm(200, 12, 3), rnorm(200, 9, 1.5)),
  group = rep(c("Control", "Treatment A", "Treatment B"), each = 200)
)

p <- ggplot(df, aes(x = group, y = value, fill = group)) +
  geom_half_violin(side = "right", alpha = 0.7, linewidth = 0.5) +
  geom_half_point(side = "left", size = 0.8, alpha = 0.3) +
  geom_boxplot(width = 0.15, alpha = 0.8, outlier.shape = NA,
               linewidth = 0.5) +
  scale_fill_manual(values = c("#2166ac", "#b2182b", "#4daf4a")) +
  labs(x = NULL, y = "Value") +
  theme_classic(base_size = 10, base_family = "serif") +
  theme(legend.position = "none")

ggsave("half_violin.pdf", p, width = 4, height = 3, units = "in")
```

---

## Style Specifications | 样式规范

### Violin Anatomy

```
     ╭──────────╮        ← Max density (kernel bandwidth)
    ╭┤          ├╮
   ╭┤│          │├╮
   │││   ───    │││      ← Median line
   ╰┤│          │├╯
    ╰┤          ├╯
     ╰──────────╯        ← Mirrored KDE (kernel density estimate)
```

### Key Parameters

| Parameter       | Recommended          | Notes                              |
|----------------|---------------------|------------------------------------|
| Kernel         | Gaussian (default)   | Epanechnikov for less smoothing    |
| Bandwidth      | Silverman's rule     | Adjust if over/under-smoothing     |
| Width          | 0.6–0.8             | Proportional to category spacing   |
| Inner lines    | `quartile` or `point`| Show Q1/median/Q3 or raw data      |
| Alpha          | 0.5–0.7             | Allow see-through when overlapping |

### When to Use Violin vs Box vs Strip

| Scenario                   | Best Choice       | Why                            |
|---------------------------|-------------------|--------------------------------|
| n < 30                    | Strip/jitter      | Too few for KDE estimation     |
| 30 < n < 200              | Box + strip       | Summary + data overlay         |
| n > 200, shape matters    | Violin             | KDE reveals shape              |
| Comparing two subgroups   | Split violin       | Direct side-by-side density    |
| Multimodal data           | Violin or ridgeline| Box plot hides bimodality      |

---

## Common Pitfalls | 常见错误

1. **Small sample violin plots** — KDE requires enough data; n < 30 produces unreliable shapes
2. **Over-smoothing** — Bandwidth too large hides bimodality; check with histogram
3. **Under-smoothing** — Bandwidth too small creates spurious bumps
4. **Violin without summary stats** — Always show median or mean line inside the violin
5. **Comparing different n** — Violins show shape, not count; annotate sample sizes
6. **Truncating at zero** — For positive data, KDE may extend below zero; use clipping

---

## 中文版本 | Chinese Summary

### 什么时候用小提琴图？

- 需要展示**数据分布的完整形状**（双峰、偏态等）
- 箱线图隐藏了重要分布特征时
- 大样本（n > 100）的组间分布对比

### 核心要点

```python
# matplotlib 小提琴图
parts = ax.violinplot(data, showmedians=True)
for pc in parts['bodies']:
    pc.set_facecolor(color)
    pc.set_alpha(0.7)

# seaborn 分裂小提琴图
sns.violinplot(data=df, x='group', y='value', hue='sex',
               split=True, inner='quartile')
```

### 注意事项

- n < 30 不建议用小提琴图，核密度估计不可靠
- 必须在小提琴内部展示中位数或四分位线
- 带宽（bandwidth）需要调试：太大会过度平滑，太小会产生虚假峰值
- 标注每组样本量 n，小提琴只反映形状不反映数量
- 正值数据的 KDE 可能延伸到零以下，需要裁剪
- 分裂小提琴图（split violin）适合比较两个子组
