# 12-Python绑图 Python Plotting

> Comparison of Python visualization libraries for scientific figures.

## When to Use | 适用场景

- Choosing the right Python library for a specific figure type
- Understanding library strengths and limitations
- Setting up publication-quality defaults
- Migrating from one library to another
- Building a plotting pipeline for a research project

---

## Library Comparison Matrix | 库功能对比

| Feature              | matplotlib | seaborn  | plotly    | altair   | bokeh    |
|---------------------|-----------|---------|----------|---------|---------|
| Static output       | ★★★★★    | ★★★★★  | ★★★      | ★★★     | ★★★     |
| Interactive         | ★★        | ★       | ★★★★★   | ★★★★★  | ★★★★   |
| Publication quality | ★★★★★    | ★★★★   | ★★       | ★★      | ★★      |
| Customization       | ★★★★★    | ★★★    | ★★★★    | ★★★    | ★★★    |
| Learning curve      | Steep     | Easy    | Medium   | Easy    | Medium  |
| Statistical plots   | Manual    | ★★★★★  | ★★★     | ★★★★   | ★★     |
| 3D support          | ★★★★     | ★       | ★★★★★   | ★       | ★★     |
| Large data (1M+)    | ★★★      | ★★     | ★★★★    | ★★★    | ★★★★   |
| Vector PDF/EPS      | ★★★★★    | ★★★★★  | ★★       | ★       | ★       |
| Journal presets     | Manual    | Themes  | None     | None    | None    |

---

## Code Templates | 代码模板

### matplotlib — Full publication setup

```python
import matplotlib.pyplot as plt
import matplotlib as mpl

# Global publication defaults
PUB_DEFAULTS = {
    # Font
    'font.family': 'serif',
    'font.serif': ['Times New Roman', 'DejaVu Serif'],
    'mathtext.fontset': 'dejavuserif',
    'font.size': 10,

    # Axes
    'axes.labelsize': 11,
    'axes.titlesize': 12,
    'axes.linewidth': 0.8,
    'axes.spines.top': False,
    'axes.spines.right': False,

    # Ticks
    'xtick.labelsize': 9,
    'ytick.labelsize': 9,
    'xtick.direction': 'in',
    'ytick.direction': 'in',
    'xtick.major.width': 0.8,
    'ytick.major.width': 0.8,
    'xtick.major.size': 4,
    'ytick.major.size': 4,

    # Lines
    'lines.linewidth': 1.5,
    'lines.markersize': 6,

    # Legend
    'legend.fontsize': 9,
    'legend.frameon': False,
    'legend.borderpad': 0.3,

    # Figure
    'figure.dpi': 300,
    'savefig.dpi': 300,
    'savefig.bbox': 'tight',
    'savefig.pad_inches': 0.05,

    # Grid
    'axes.grid': False,
}

plt.rcParams.update(PUB_DEFAULTS)

# Colorblind-safe palette (Wong, Nature Methods 2011)
CB_PALETTE = ['#0072B2', '#D55E00', '#009E73',
              '#CC79A7', '#56B4E9', '#E69F00',
              '#F0E442', '#999999']

def pub_figure(width='single', ratio=0.75, style='serif'):
    """Create a publication-ready figure.
    width: 'single' (3.5in) or 'double' (7.16in)
    ratio: height/width aspect ratio
    """
    w = 3.5 if width == 'single' else 7.16
    h = w * ratio
    fig, ax = plt.subplots(figsize=(w, h))
    return fig, ax
```

### seaborn — Statistical visualization

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt

# Seaborn themes for publication
def sns_nature():
    sns.set_theme(style='ticks', font='Arial', font_scale=1.0,
                  rc={'axes.linewidth': 0.5, 'axes.spines.top': False,
                      'axes.spines.right': False})

def sns_ieee():
    sns.set_theme(style='ticks', font='Times New Roman', font_scale=1.0,
                  rc={'axes.linewidth': 0.6})

# Quick statistical plots
def compare_distributions(df, x, y, hue=None):
    """Compare distributions across groups."""
    fig, axes = plt.subplots(1, 3, figsize=(10, 3))

    sns.boxplot(data=df, x=x, y=y, hue=hue, ax=axes[0],
                palette=CB_PALETTE[:df[x].nunique()])
    sns.violinplot(data=df, x=x, y=y, hue=hue, ax=axes[1],
                   palette=CB_PALETTE[:df[x].nunique()], inner='quartile')
    sns.stripplot(data=df, x=x, y=y, hue=hue, ax=axes[2],
                  palette=CB_PALETTE[:df[x].nunique()], alpha=0.4, size=3)

    titles = ['Box Plot', 'Violin Plot', 'Strip Plot']
    for ax, title in zip(axes, titles):
        ax.set_title(title, fontsize=9)
        sns.despine(ax=ax)

    fig.tight_layout()
    return fig

# Regression with CI
def regression_plot(df, x, y, hue=None):
    g = sns.lmplot(data=df, x=x, y=y, hue=hue,
                   palette=CB_PALETTE, height=3, aspect=1.3,
                   scatter_kws={'s': 15, 'alpha': 0.5},
                   line_kws={'linewidth': 1.2})
    return g
```

### plotly — Interactive exploration

```python
import plotly.graph_objects as go
import plotly.express as px
from plotly.subplots import make_subplots

# Quick interactive scatter
fig = px.scatter(df, x='x_col', y='y_col', color='group',
                 trendline='ols', opacity=0.6)
fig.update_layout(
    template='simple_white',
    font=dict(family='Times New Roman', size=12),
    width=600, height=450,
    legend=dict(x=0.02, y=0.98, bgcolor='rgba(0,0,0,0)'),
)
fig.write_image('scatter.pdf')  # Static export (requires kaleido)

# Interactive dashboard (exploratory, not for publication)
fig = make_subplots(rows=1, cols=2,
                    subplot_titles=['Distribution', 'Correlation'])
fig.add_trace(go.Box(y=df['value'], name='Groups'), row=1, col=1)
fig.add_trace(go.Scatter(x=df['x'], y=df['y'], mode='markers',
                         marker=dict(size=5, opacity=0.5)), row=1, col=2)
fig.update_layout(height=400, showlegend=False)
fig.show()
```

---

## Decision Guide | 选型指南

### Quick Decision Tree

```
Need publication figure?
├─ Yes → matplotlib (+ seaborn for stats)
│   ├─ Simple bar/line → matplotlib
│   ├─ Statistical (violin/box) → seaborn
│   └─ Complex layout → matplotlib GridSpec
│
└─ No (exploration/dashboard)
    ├─ Statistical exploration → seaborn
    ├─ Interactive web → plotly
    ├─ Declarative grammar → altair
    └─ Real-time streaming → bokeh
```

### Library Selection by Figure Type

| Figure Type       | Best Library     | Why                          |
|------------------|-----------------|------------------------------|
| Line chart       | matplotlib       | Full control over style      |
| Bar chart        | matplotlib       | Publication defaults         |
| Scatter + reg    | seaborn          | One-line `lmplot`            |
| Box/violin       | seaborn          | Built-in statistical plots   |
| Heatmap          | seaborn          | `clustermap` with dendrogram |
| 3D surface       | plotly           | Best interactive 3D          |
| Network graph    | networkx + plt   | Integration with matplotlib  |
| Geographic       | geopandas + plt  | Matplotlib-based mapping     |

---

## Common Pitfalls | 常见错误

1. **Mixing library styles** — Don't combine plotly interactivity with matplotlib static in the same paper
2. **Not setting DPI** — Default 100dpi is too low; always set 300dpi for print
3. **Using default colors** — Default matplotlib colors are not colorblind-safe
4. **plotly for print** — plotly outputs are interactive by default; static export needs kaleido
5. **seaborn over-customization** — If you're spending more time fighting seaborn defaults than building plots, switch to matplotlib
6. **Ignoring `tight_layout()`** — Always use it to prevent label clipping

---

## 中文版本 | Chinese Summary

### Python 可视化库选型

```
需要发表级图表？
├─ 是 → matplotlib（基础）+ seaborn（统计图）
│   ├─ 折线/柱状 → matplotlib
│   ├─ 小提琴/箱线图 → seaborn
│   └─ 复杂排版 → matplotlib GridSpec
│
└─ 否（探索/交互）
    ├─ 交互式网页 → plotly
    ├─ 声明式语法 → altair
    └─ 统计探索 → seaborn
```

### 发表质量必备设置

```python
# 三件套：字体、DPI、tight layout
plt.rcParams['font.family'] = 'serif'
plt.rcParams['figure.dpi'] = 300
plt.rcParams['savefig.bbox'] = 'tight'

# 色盲友好配色（Wong, Nature Methods 2011）
CB = ['#0072B2', '#D55E00', '#009E73', '#CC79A7', '#56B4E9']
```

### 核心建议

- 发表级图表首选 matplotlib + seaborn
- 默认配色不够好，必须换成色盲友好色板
- 输出格式优先 PDF/EPS 矢量格式
- plotly 适合探索，不适合直接用于论文
