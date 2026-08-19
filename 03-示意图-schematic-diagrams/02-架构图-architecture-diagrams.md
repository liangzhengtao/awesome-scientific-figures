# 08-架构图 Architecture Diagrams

> System and method architecture visualization for scientific publications.

## When to Use | 适用场景

- System design overview (software, hardware, network)
- Deep learning model architecture (layer-by-layer)
- Experimental setup and instrument configuration
- Multi-component method overview
- Data flow between modules or subsystems

**Not ideal for:** Step-by-step procedures (use flowcharts), quantitative data (use charts), temporal sequences (use timeline diagrams).

---

## Code Templates | 代码模板

### Python — matplotlib (layered architecture)

```python
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
import numpy as np

plt.rcParams.update({
    'font.family': 'serif',
    'font.size': 10,
    'figure.dpi': 300,
    'savefig.dpi': 300,
    'savefig.bbox': 'tight',
})

fig, ax = plt.subplots(figsize=(6, 4))
ax.set_xlim(0, 12)
ax.set_ylim(0, 8)
ax.axis('off')

def draw_layer(ax, x, y, w, h, text, subtexts=None, color='#2166ac'):
    box = mpatches.FancyBboxPatch((x, y), w, h,
                                   boxstyle="round,pad=0.1",
                                   facecolor=color, edgecolor='black',
                                   linewidth=1.0, alpha=0.85)
    ax.add_patch(box)
    ax.text(x + w/2, y + h - 0.25, text, ha='center', va='top',
            fontsize=10, fontweight='bold', color='white')
    if subtexts:
        for i, st in enumerate(subtexts):
            ax.text(x + w/2, y + h - 0.6 - i*0.3, st, ha='center', va='top',
                    fontsize=7, color='white', alpha=0.9)

def draw_arrow(ax, x1, y1, x2, y2, label=None):
    ax.annotate('', xy=(x2, y2), xytext=(x1, y1),
                arrowprops=dict(arrowstyle='->', color='#333333', lw=1.5))
    if label:
        mx, my = (x1+x2)/2, (y1+y2)/2
        ax.text(mx + 0.15, my, label, fontsize=7, color='#333333')

# Layers (bottom to top)
colors = ['#1a5276', '#2166ac', '#3498db', '#85c1e9']
draw_layer(ax, 1, 0.3, 10, 1.2, 'Hardware Layer',
           ['Sensors', 'Actuators', 'Edge Devices'], colors[0])
draw_layer(ax, 1, 1.8, 10, 1.2, 'Data Layer',
           ['Database', 'Data Lake', 'Message Queue'], colors[1])
draw_layer(ax, 1, 3.3, 10, 1.2, 'Processing Layer',
           ['Feature Extraction', 'ML Pipeline', 'API Gateway'], colors[2])
draw_layer(ax, 1, 4.8, 10, 1.2, 'Application Layer',
           ['Dashboard', 'Visualization', 'Reporting'], colors[3])

# Arrows between layers
for y in [1.5, 3.0, 4.5]:
    ax.annotate('', xy=(6, y + 0.3), xytext=(6, y),
                arrowprops=dict(arrowstyle='->', color='black', lw=1.5))

# Side labels
ax.text(0.3, 3.5, 'Data\nFlow', fontsize=9, ha='center', va='center',
        rotation=90, fontweight='bold', color='#666666')

fig.savefig('architecture_layered.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — drawsvg / schemdraw (circuit-style)

```python
import schemdraw
import schemdraw.elements as elm

with schemdraw.Drawing(file='architecture_schemdraw.pdf') as d:
    d.config(fontsize=10, fontfamily='serif')

    # Input
    d += (inp := elm.Ic(pins=[elm.IcPin('In', side='left')]).label('Input'))

    # Processing blocks
    d += (pre := elm.Box().label('Preprocess').right().at(inp.out + [3, 0]))
    d += (model := elm.Box().label('Model').right().at(pre.out + [3, 0]))
    d += (post := elm.Box().label('Post-process').right().at(model.out + [3, 0]))

    # Output
    d += (out := elm.Ic(pins=[elm.IcPin('Out', side='right')]).right().at(post.out + [3, 0]))

    # Connections
    d += elm.Line().at(inp.out).to(pre.start)
    d += elm.Line().at(pre.end).to(model.start)
    d += elm.Line().at(model.end).to(post.start)
    d += elm.Line().at(post.end).to(out.start)
```

### R — DiagrammeR (modular architecture)

```r
library(DiagrammeR)

grViz("
digraph architecture {
  graph [layout = neato, overlap = false, dpi = 300,
         outputorder = edgesfirst]
  node [fontname = 'Times', fontsize = 10, style = filled]
  edge [fontname = 'Times', fontsize = 8, color = '#333333']

  subgraph cluster_input {
    label = 'Input Layer'; style = dashed; color = '#999999'
    node [fillcolor = '#85c1e9', shape = box, style = 'rounded,filled']
    sensor1 [label = 'Sensor A', pos = '1,3!']
    sensor2 [label = 'Sensor B', pos = '1,1!']
  }

  subgraph cluster_process {
    label = 'Processing'; style = dashed; color = '#999999'
    node [fillcolor = '#2166ac', fontcolor = 'white', shape = box,
          style = 'rounded,filled']
    feature [label = 'Feature\nExtraction', pos = '4,3!']
    ml [label = 'ML Model', pos = '4,1!']
  }

  subgraph cluster_output {
    label = 'Output'; style = dashed; color = '#999999'
    node [fillcolor = '#4daf4a', fontcolor = 'white', shape = box,
          style = 'rounded,filled']
    result [label = 'Result', pos = '7,2!']
  }

  sensor1 -> feature
  sensor2 -> ml
  feature -> ml
  ml -> result
  feature -> result [style = dashed, label = 'skip']
}
")
```

---

## Style Specifications | 样式规范

### Component Grouping

- Use **dashed borders** to group related components (subsystems)
- Color-code layers: darker = lower-level, lighter = higher-level
- Use consistent box sizes within each layer
- Add legend if using multiple colors/shapes

### Layout Strategies

| Strategy    | When to Use                | Tool Support        |
|------------|---------------------------|---------------------|
| Layered    | Clear hierarchy (3–6 levels)| matplotlib, pptx   |
| Block      | Modular components         | draw.io, pptx       |
| Network    | Irregular connections       | graphviz neato      |
| Circuit    | Signal flow / pipeline      | schemdraw           |

### Arrow Conventions

- Solid arrow: data flow / control flow
- Dashed arrow: optional / feedback connection
- Thick arrow: primary data path
- Thinner arrow: secondary / metadata path
- Double arrow: bidirectional communication

---

## Common Pitfalls | 常见错误

1. **Too much detail** — Architecture diagrams should be abstract; leave implementation to code
2. **Missing labels** — Every component and connection should be labeled
3. **No legend** — If using colors/shapes to encode meaning, include a legend
4. **Inconsistent abstraction level** — Don't mix high-level modules with low-level functions
5. **Arrows without meaning** — Every arrow should represent a clear data or control flow
6. **Not showing boundaries** — Use dashed boxes to delineate subsystems or teams

---

## 中文版本 | Chinese Summary

### 什么时候用架构图？

- 展示**系统的整体设计和模块关系**
- 深度学习模型的层级结构
- 实验装置和仪器配置
- 多组件方法的概览

### 核心要点

```python
# 分层架构图：从下到上颜色渐浅
colors = ['#1a5276', '#2166ac', '#3498db', '#85c1e9']  # 深→浅
for layer, color in zip(layers, colors):
    draw_layer(ax, *layer, color=color)
```

### 注意事项

- 架构图是**抽象**的，不要混入代码级细节
- 每个组件和连线都必须有标签
- 使用虚线框分组相关组件（子系统）
- 箭头样式编码含义：实线=数据流，虚线=可选/反馈
- 保持每层内部抽象级别一致
- 多色编码时必须提供图例
