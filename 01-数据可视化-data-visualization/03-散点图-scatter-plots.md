# 03-散点图 Scatter Plots

> Correlation and relationship visualization for scientific publications.

## When to Use | 适用场景

- Correlation between two continuous variables
- Regression model fit visualization and residuals
- Cluster identification in multivariate data
- Outlier detection and data quality assessment
- Bland-Altman analysis (method comparison)

**Not ideal for:** Time series trends (use line charts), categorical comparisons (use bar charts), distributions of single variables (use histograms).

---

## Code Templates | 代码模板

### Python — matplotlib (basic scatter with regression)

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
x = np.random.randn(100) * 2 + 5
y = 0.8 * x + np.random.randn(100) * 1.5 + 1

fig, ax = plt.subplots(figsize=(3.5, 3.2))

ax.scatter(x, y, s=20, alpha=0.6, c='#2166ac', edgecolors='white',
           linewidth=0.3, zorder=3)

# Regression line with CI
slope, intercept, r_value, p_value, std_err = stats.linregress(x, y)
x_line = np.linspace(x.min(), x.max(), 100)
y_line = slope * x_line + intercept
ax.plot(x_line, y_line, 'r-', linewidth=1.2, zorder=4)

# Confidence interval
n = len(x)
y_pred = slope * x + intercept
se_line = np.sqrt(np.sum((y - y_pred)**2) / (n - 2))
ci = 1.96 * se_line * np.sqrt(1/n + (x_line - x.mean())**2 / np.sum((x - x.mean())**2))
ax.fill_between(x_line, y_line - ci, y_line + ci, alpha=0.15, color='red', zorder=2)

# Statistics annotation
text = f'$R^2 = {r_value**2:.3f}$\n$p = {p_value:.2e}$\nslope = {slope:.2f} ± {std_err:.2f}'
ax.text(0.05, 0.95, text, transform=ax.transAxes, fontsize=8,
        verticalalignment='top', bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.5))

ax.set_xlabel('Predicted Value')
ax.set_ylabel('Observed Value')
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.tick_params(direction='in')

fig.savefig('scatter_regression.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — scatter with density (hexbin for large n)

```python
import matplotlib.pyplot as plt
import numpy as np

np.random.seed(42)
n = 5000
x = np.concatenate([np.random.randn(n//2) * 1.5 + 2, np.random.randn(n//2) * 0.8 + 5])
y = 0.6 * x + np.random.randn(n) * 2

fig, axes = plt.subplots(1, 2, figsize=(7, 3))

# Left: regular scatter (overplotted)
axes[0].scatter(x, y, s=3, alpha=0.1, c='#2166ac')
axes[0].set_title('Standard (overplotted)', fontsize=9)

# Right: hexbin (density)
hb = axes[1].hexbin(x, y, gridsize=30, cmap='YlGnBu', mincnt=1)
fig.colorbar(hb, ax=axes[1], label='Count')
axes[1].set_title('Hexbin (density)', fontsize=9)

for ax in axes:
    ax.set_xlabel('X')
    ax.set_ylabel('Y')
    ax.spines['top'].set_visible(False)
    ax.spines['right'].set_visible(False)
    ax.tick_params(direction='in')

fig.savefig('scatter_density.pdf', bbox_inches='tight')
plt.close(fig)
```

### R — ggplot2 (scatter with regression)

```r
library(ggplot2)

set.seed(42)
n <- 100
df <- data.frame(
  x = rnorm(n, 5, 2),
  y = 0.8 * rnorm(n, 5, 2) + rnorm(n, 1, 1.5)
)

p <- ggplot(df, aes(x = x, y = y)) +
  geom_point(size = 1.5, alpha = 0.6, color = "#2166ac",
             shape = 16, stroke = 0.3) +
  geom_smooth(method = "lm", se = TRUE, color = "red",
              linewidth = 0.8, alpha = 0.15) +
  stat_regline_equation(
    aes(label = paste(..rr.label.., sep = "~`,`~")),
    label.x = 0.05, label.y = 0.95, size = 3
  ) +
  labs(x = "Predicted Value", y = "Observed Value") +
  theme_classic(base_size = 10, base_family = "serif") +
  theme(plot.margin = margin(5, 10, 5, 5))

ggsave("scatter_regression.pdf", p, width = 3.5, height = 3.2, units = "in")
```

---

## Style Specifications | 样式规范

### Marker Design

| Property     | Recommended          | Notes                              |
|-------------|---------------------|------------------------------------|
| Marker size | 10–30 (matplotlib)  | Decrease with more points          |
| Edge color  | White, 0.3 width    | Separates overlapping points       |
| Alpha       | 0.4–0.7             | Reveals density via overlap        |
| Shape       | Circle (default)    | Use triangles/squares for groups   |

### Regression Line Guidelines

- Show confidence band (95% CI) as shaded region
- Report R², p-value, and slope ± SE in annotation box
- Use `zorder` to layer: CI band → points → regression line
- For non-linear fits, show the model equation

### Density Handling

- n < 500: standard scatter with alpha
- 500 < n < 5000: reduce point size, increase transparency
- n > 5000: use hexbin or 2D kernel density (KDE) contours

### Axes

- Equal aspect ratio when comparing same variable on both axes
- Add y = x reference line for method comparison (Bland-Altman)
- Use log scale for power-law relationships; label ticks as 10^n

---

## Common Pitfalls | 常见错误

1. **Overplotting** — Thousands of points become a blob; use alpha, hexbin, or contours
2. **Missing regression stats** — Always report R², p-value, and sample size n
3. **Correlation ≠ causation** — Annotate carefully; don't imply causal direction
4. **Ignoring outliers** — A single outlier can dominate R²; show robust stats too
5. **No sample size annotation** — Always show n on the plot
6. **Wrong aspect ratio** — Equal axes matter when both variables share the same unit
7. **Regression extrapolation** — Don't extend the line beyond the data range

---

## 中文版本 | Chinese Summary

### 什么时候用散点图？

- 展示两个连续变量之间的**相关关系**
- 评估回归模型的拟合效果
- 识别数据中的聚类和离群值
- 方法对比分析（Bland-Altman 图）

### 核心要点

```python
# 基础散点 + 回归线 + 置信区间
ax.scatter(x, y, s=20, alpha=0.6)
ax.plot(x_line, y_line, 'r-')
ax.fill_between(x_line, y_line - ci, y_line + ci, alpha=0.15)

# 统计标注
ax.text(0.05, 0.95, f'R² = {r_value**2:.3f}\np = {p_value:.2e}',
        transform=ax.transAxes)
```

### 注意事项

- **过绘制**是最大问题：n > 500 时降低透明度或用 hexbin
- 必须标注 R²、p 值和样本量 n
- 相关不等于因果，标注时注意措辞
- 离群值可能主导 R²，考虑同时展示稳健统计量
- 轴变量单位相同时保持等比例（`aspect='equal'`）
