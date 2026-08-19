# 11-多图排版 Multi-Panel Layouts

> Composing multi-panel figures for scientific publications.

## When to Use | 适用场景

- Combining multiple sub-figures into a single figure
- Creating composite figures with (a), (b), (c) panels
- Mixing different chart types in one figure
- Designing graphical abstracts and summary figures
- Meeting journal requirements for figure limits

**Not ideal for:** Single standalone charts, supplementary/exploratory figures (individual files are fine).

---

## Code Templates | 代码模板

### Python — matplotlib GridSpec (complex layout)

```python
import matplotlib.pyplot as plt
import matplotlib.gridspec as gridspec
import numpy as np

plt.rcParams.update({
    'font.family': 'serif',
    'font.size': 10,
    'axes.linewidth': 0.8,
    'figure.dpi': 300,
    'savefig.dpi': 300,
    'savefig.bbox': 'tight',
})

fig = plt.figure(figsize=(7, 5))  # double-column width

# Complex layout: 2x3 grid with one spanning panel
gs = gridspec.GridSpec(2, 3, figure=fig,
                       hspace=0.35, wspace=0.3,
                       left=0.08, right=0.95, top=0.92, bottom=0.08)

# (a) Large panel spanning top row
ax_a = fig.add_subplot(gs[0, :])
x = np.linspace(0, 10, 100)
ax_a.plot(x, np.sin(x), 'b-', label='sin(x)')
ax_a.plot(x, np.cos(x), 'r--', label='cos(x)')
ax_a.legend(frameon=False)
ax_a.set_title('Time Series')
ax_a.text(-0.05, 1.05, '(a)', transform=ax_a.transAxes,
          fontsize=12, fontweight='bold', va='top')

# (b) Bottom-left
ax_b = fig.add_subplot(gs[1, 0])
ax_b.bar(['A', 'B', 'C', 'D'], [3, 7, 2, 5], color='#2166ac')
ax_b.set_title('Bar Chart')
ax_b.text(-0.15, 1.05, '(b)', transform=ax_b.transAxes,
          fontsize=12, fontweight='bold', va='top')

# (c) Bottom-center
ax_c = fig.add_subplot(gs[1, 1])
np.random.seed(42)
ax_c.scatter(np.random.randn(50), np.random.randn(50), s=15, alpha=0.6,
             c='#b2182b')
ax_c.set_title('Scatter')
ax_c.text(-0.15, 1.05, '(c)', transform=ax_c.transAxes,
          fontsize=12, fontweight='bold', va='top')

# (d) Bottom-right
ax_d = fig.add_subplot(gs[1, 2])
data = [np.random.normal(0, std, 100) for std in [1, 2, 1.5, 0.8]]
ax_d.boxplot(data, labels=['G1', 'G2', 'G3', 'G4'])
ax_d.set_title('Box Plot')
ax_d.text(-0.15, 1.05, '(d)', transform=ax_d.transAxes,
          fontsize=12, fontweight='bold', va='top')

fig.savefig('multipanel_gridspec.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — matplotlib subplot_mosaic (modern API)

```python
import matplotlib.pyplot as plt
import numpy as np

plt.rcParams.update({
    'font.family': 'serif',
    'font.size': 10,
    'figure.dpi': 300,
    'savefig.dpi': 300,
    'savefig.bbox': 'tight',
})

# ASCII art layout — much more readable than GridSpec
layout = [
    ['A', 'A', 'B'],
    ['C', 'D', 'E'],
]
fig, axes = plt.subplot_mosaic(layout, figsize=(7.16, 5),
                                gridspec_kw={'hspace': 0.35, 'wspace': 0.3})

np.random.seed(42)

# (a) Wide panel
axes['A'].plot(np.linspace(0, 10, 100), np.sin(np.linspace(0, 10, 100)))
axes['A'].set_title('Time Series')

# (b) Tall panel
axes['B'].barh(['A', 'B', 'C', 'D'], [3, 7, 2, 5], color='#b2182b')

# (c), (d), (e) Small panels
for key, color in zip(['C', 'D', 'E'], ['#2166ac', '#4daf4a', '#ff7f00']):
    axes[key].scatter(np.random.randn(30), np.random.randn(30),
                      s=15, alpha=0.6, c=color)
    axes[key].set_title(f'Panel {key}')

# Add panel labels
for label, ax in axes.items():
    ax.text(-0.1, 1.08, f'({label.lower()})', transform=ax.transAxes,
            fontsize=11, fontweight='bold', va='top')

fig.savefig('multipanel_mosaic.pdf', bbox_inches='tight')
plt.close(fig)
```

### R — patchwork (elegant composition)

```r
library(ggplot2)
library(patchwork)

set.seed(42)

# Individual plots
p1 <- ggplot(data.frame(x = 1:100, y = sin(seq(0, 2*pi, length.out = 100))),
             aes(x, y)) +
  geom_line(color = "#2166ac") +
  labs(title = "Time Series") +
  theme_classic(base_size = 9, base_family = "serif")

p2 <- ggplot(data.frame(x = letters[1:4], y = c(3, 7, 2, 5)),
             aes(x, y)) +
  geom_col(fill = "#b2182b") +
  labs(title = "Bar Chart") +
  theme_classic(base_size = 9, base_family = "serif")

p3 <- ggplot(data.frame(x = rnorm(30), y = rnorm(30)), aes(x, y)) +
  geom_point(size = 1.5, alpha = 0.6, color = "#4daf4a") +
  labs(title = "Scatter") +
  theme_classic(base_size = 9, base_family = "serif")

p4 <- ggplot(data.frame(x = rnorm(50)), aes(x = 1, y = x)) +
  geom_boxplot(fill = "#ff7f00", alpha = 0.7) +
  labs(title = "Box Plot") +
  theme_classic(base_size = 9, base_family = "serif")

# Compose with patchwork
combined <- (p1 | p1) /  # p1 spans full width
            (p2 | p3 | p4) +
  plot_layout(heights = c(1, 1)) +
  plot_annotation(tag_levels = 'a',
                  tag_prefix = '(',
                  tag_suffix = ')',
                  theme = theme(
                    plot.tag = element_text(face = 'bold', size = 11)
                  ))

ggsave("multipanel_patchwork.pdf", combined,
       width = 7.16, height = 5, units = "in")
```

---

## Style Specifications | 样式规范

### Layout Patterns

```
Pattern 1: Equal grid           Pattern 2: Hero + detail
┌─────┬─────┬─────┐            ┌──────────────┬─────┐
│ (a) │ (b) │ (c) │            │     (a)      │ (b) │
├─────┼─────┼─────┤            │              ├─────┤
│ (d) │ (e) │ (f) │            │              │ (c) │
└─────┴─────┴─────┘            └──────────────┴─────┘

Pattern 3: Stacked              Pattern 4: Mixed
┌───────────────┐              ┌─────┬─────────────┐
│     (a)       │              │ (a) │     (b)     │
├───────┬───────┤              │     ├──────┬──────┤
│  (b)  │  (c)  │              ├─────┤ (c)  │ (d)  │
└───────┴───────┘              │ (e) │      │      │
                               └─────┴──────┴──────┘
```

### Panel Label Rules

- Position: upper-left of each panel, outside the plot area
- Font: bold, 2pt larger than axis labels
- Format: `(a)`, `(b)`, `(c)` — lowercase, in parentheses
- Consistent offset from panel edge across all panels

### Spacing Guidelines

- Inner gap (between panels): 0.2–0.4 inches (5–10 mm)
- Outer margin: 0.1–0.2 inches (3–5 mm)
- Use `tight_layout()` or `constrained_layout=True` for auto-spacing
- Adjust `hspace` and `wspace` manually when auto-layout fails

### Figure Width Reference

| Journal Type      | Single Column | Double Column |
|------------------|-------------|-------------|
| IEEE, Nature      | 3.5 in      | 7.16 in     |
| ACS, Science      | 3.3 in      | 7.0 in      |
| Generic           | 3.5 in      | 7.0 in      |

Height: typically 60–80% of width for single panel; multi-panel can be taller.

---

## Common Pitfalls | 常见错误

1. **Inconsistent font sizes** — All panels must use the same font size for labels and text
2. **Unequal panel sizes** — Intentional asymmetry must be justified; otherwise align to grid
3. **Missing panel labels** — Every panel needs (a), (b), (c)... labels
4. **Misaligned axes** — Panels sharing an axis should be aligned
5. **Too many panels** — More than 6 panels becomes hard to read; consider supplementary figures
6. **Color inconsistency** — Same data across panels must use the same color
7. **Inconsistent margins** — Use GridSpec/subplot_mosaic to control spacing precisely

---

## 中文版本 | Chinese Summary

### 什么时候用多图排版？

- 将多个子图**组合成一个完整的图**（Figure 1）
- 满足期刊的图表数量限制
- 设计图形摘要（graphical abstract）

### 核心要点

```python
# 现代 API：subplot_mosaic（推荐）
layout = [
    ['A', 'A', 'B'],  # A 占 2/3 宽度
    ['C', 'D', 'E'],  # 底部三个等宽面板
]
fig, axes = plt.subplot_mosaic(layout, figsize=(7.16, 5))

# 面板标签
for label, ax in axes.items():
    ax.text(-0.1, 1.08, f'({label.lower()})', transform=ax.transAxes,
            fontsize=11, fontweight='bold')
```

### 排版规则

- 面板标签：左上角，`(a)` 格式，加粗，比坐标轴标签大 2pt
- 间距：面板间 5-10mm，外边距 3-5mm
- 共享轴的面板必须对齐
- 同一数据在不同面板中颜色必须一致
- 面板不超过 6 个，超过的放补充材料
- 所有面板使用相同的字体大小
