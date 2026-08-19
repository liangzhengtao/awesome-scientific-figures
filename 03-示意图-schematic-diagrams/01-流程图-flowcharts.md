# 07-流程图 Flowcharts

> Process and workflow visualization for scientific publications.

## When to Use | 适用场景

- Experimental methodology and protocol description
- Algorithm flow and decision logic
- Data processing pipeline visualization
- Study design (CONSORT flow diagrams)
- Multi-step analysis workflow documentation

**Not ideal for:** System architecture (use architecture diagrams), data relationships (use network graphs), quantitative comparisons (use bar/line charts).

---

## Code Templates | 代码模板

### Python — matplotlib (simple flowchart)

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

fig, ax = plt.subplots(figsize=(4, 6))
ax.set_xlim(0, 10)
ax.set_ylim(0, 12)
ax.axis('off')

def draw_box(ax, x, y, w, h, text, style='round', color='#2166ac', text_color='white'):
    if style == 'round':
        box = mpatches.FancyBboxPatch((x - w/2, y - h/2), w, h,
                                       boxstyle="round,pad=0.15",
                                       facecolor=color, edgecolor='black',
                                       linewidth=0.8)
    elif style == 'diamond':
        diamond = plt.Polygon([(x, y + h/2), (x + w/2, y),
                               (x, y - h/2), (x - w/2, y)],
                              facecolor='#ff7f00', edgecolor='black', linewidth=0.8)
        ax.add_patch(diamond)
        ax.text(x, y, text, ha='center', va='center', fontsize=8, color='black')
        return
    elif style == 'oval':
        box = mpatches.FancyBboxPatch((x - w/2, y - h/2), w, h,
                                       boxstyle="round,pad=0.3",
                                       facecolor='#4daf4a', edgecolor='black',
                                       linewidth=0.8)
    ax.add_patch(box)
    ax.text(x, y, text, ha='center', va='center', fontsize=8,
            color=text_color, fontweight='bold')

def draw_arrow(ax, x1, y1, x2, y2):
    ax.annotate('', xy=(x2, y2), xytext=(x1, y1),
                arrowprops=dict(arrowstyle='->', color='black', lw=1.2))

# Flow: Start → Process → Decision → End
draw_box(ax, 5, 11, 3, 0.7, 'Start', style='oval')
draw_arrow(ax, 5, 10.65, 5, 9.85)

draw_box(ax, 5, 9.5, 3.5, 0.7, 'Load Data', style='round')
draw_arrow(ax, 5, 9.15, 5, 8.35)

draw_box(ax, 5, 7.9, 3.5, 0.9, 'Quality\nCheck', style='diamond')
draw_arrow(ax, 5, 7.45, 5, 6.65)
ax.text(5.5, 7.1, 'Pass', fontsize=7, color='green')

draw_box(ax, 5, 6.3, 3.5, 0.7, 'Preprocess', style='round')
draw_arrow(ax, 5, 5.95, 5, 5.15)

draw_box(ax, 5, 4.8, 3.5, 0.7, 'Analysis', style='round')
draw_arrow(ax, 5, 4.45, 5, 3.65)

draw_box(ax, 5, 3.3, 3.5, 0.7, 'Visualization', style='round')
draw_arrow(ax, 5, 2.95, 5, 2.15)

draw_box(ax, 5, 1.8, 3, 0.7, 'End', style='oval')

# Branch: failed QC
draw_arrow(ax, 6.75, 7.9, 8.5, 7.9)
draw_box(ax, 8.5, 7.9, 2.5, 0.6, 'Reject', style='round', color='#b2182b')
ax.text(7.2, 8.15, 'Fail', fontsize=7, color='red')

fig.savefig('flowchart.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — graphviz (recommended for complex flows)

```python
from graphviz import Digraph

dot = Digraph(comment='Analysis Pipeline', format='pdf')
dot.attr(rankdir='TB', dpi='300', size='4,6', ratio='compress')
dot.attr('node', fontname='Times-Roman', fontsize='10', style='filled')

# Define nodes
dot.node('start', 'Start', shape='oval', fillcolor='#4daf4a', fontcolor='white')
dot.node('load', 'Load Raw Data', shape='box', style='rounded,filled',
         fillcolor='#2166ac', fontcolor='white')
dot.node('qc', 'QC Pass?', shape='diamond', fillcolor='#ff7f00', fontcolor='black')
dot.node('reject', 'Reject\nSamples', shape='box', style='rounded,filled',
         fillcolor='#b2182b', fontcolor='white')
dot.node('preprocess', 'Normalize &\nFilter', shape='box', style='rounded,filled',
         fillcolor='#2166ac', fontcolor='white')
dot.node('analyze', 'Statistical\nAnalysis', shape='box', style='rounded,filled',
         fillcolor='#2166ac', fontcolor='white')
dot.node('plot', 'Generate\nFigures', shape='box', style='rounded,filled',
         fillcolor='#2166ac', fontcolor='white')
dot.node('end', 'End', shape='oval', fillcolor='#4daf4a', fontcolor='white')

# Define edges
dot.edges([('start', 'load'), ('load', 'qc')])
dot.edge('qc', 'preprocess', label=' Yes', fontcolor='green')
dot.edge('qc', 'reject', label=' No', fontcolor='red')
dot.edge('reject', 'end')
dot.edges([('preprocess', 'analyze'), ('analyze', 'plot'), ('plot', 'end')])

dot.render('flowchart_graphviz', cleanup=True)
```

### R — DiagrammeR (flowchart)

```r
library(DiagrammeR)

grViz("
digraph flowchart {
  graph [layout = dot, rankdir = TB, dpi = 300]
  node [shape = box, style = rounded, fontname = 'Times', fontsize = 10,
        fillcolor = '#2166ac', fontcolor = 'white', color = 'black']
  edge [fontname = 'Times', fontsize = 8]

  start [label = 'Start', shape = oval, fillcolor = '#4daf4a']
  load  [label = 'Load Data']
  qc    [label = 'QC Pass?', shape = diamond, fillcolor = '#ff7f00',
         fontcolor = 'black']
  reject [label = 'Reject', fillcolor = '#b2182b']
  preprocess [label = 'Preprocess']
  analyze [label = 'Analysis']
  plot  [label = 'Visualization']
  end   [label = 'End', shape = oval, fillcolor = '#4daf4a']

  start -> load -> qc
  qc -> preprocess [label = 'Yes', fontcolor = 'green']
  qc -> reject [label = 'No', fontcolor = 'red']
  reject -> end
  preprocess -> analyze -> plot -> end
}
") |> htmlwidgets::saveWidget("flowchart.html")
```

---

## Style Specifications | 样式规范

### Node Shapes Convention

| Shape    | Meaning              | Color Suggestion       |
|---------|----------------------|------------------------|
| Oval    | Start / End          | Green (#4daf4a)        |
| Rectangle| Process step        | Blue (#2166ac)         |
| Diamond | Decision / branch    | Orange (#ff7f00)       |
| Parallelogram | Input/Output   | Gray (#999999)         |
| Rounded rect | Subroutine      | Purple (#984ea3)       |

### Layout Guidelines

- Top-to-bottom for linear processes (< 8 steps)
- Left-to-right for wide processes or comparison flows
- Align nodes on a grid; avoid diagonal arrows
- Minimum node size: readable at 8pt font when printed
- Arrow style: solid for main flow, dashed for alternative paths

### CONSORT Diagrams

For clinical trial flowcharts, follow the CONSORT template:
- Enrollment → Randomization → Allocation → Follow-up → Analysis
- Use exact numbers at each stage
- Reasons for exclusion must be listed

---

## Common Pitfalls | 常见错误

1. **Too many nodes** — More than 12 steps becomes unreadable; group into sub-processes
2. **Crossing arrows** — Rearrange layout to minimize crossings
3. **Inconsistent shapes** — Stick to the convention above
4. **Missing decision labels** — Always label branches (Yes/No, Pass/Fail)
5. **No start/end nodes** — Every flow needs explicit start and end
6. **Unreadable font** — Print at final size to check legibility

---

## 中文版本 | Chinese Summary

### 什么时候用流程图？

- 描述**实验方法和操作步骤**
- 展示算法逻辑和决策分支
- 数据处理流程的可视化
- 临床试验设计（CONSORT 流程图）

### 核心要点

```python
# 节点形状约定
# 椭圆 = 开始/结束，矩形 = 处理步骤，菱形 = 决策
# 配色：蓝(#2166ac) = 步骤，绿(#4daf4a) = 起止，橙(#ff7f00) = 决策

# 推荐使用 graphviz 自动布局
from graphviz import Digraph
dot = Digraph(format='pdf')
dot.node('load', 'Load Data', shape='box', style='rounded,filled')
```

### 注意事项

- 步骤不超过 12 个，过多时归组为子流程
- 箭头尽量不交叉，用工具自动布局
- 节点形状必须符合惯例（椭圆=起止、菱形=决策）
- 决策分支必须标注条件（是/否、通过/失败）
- 打印到最终尺寸后检查字体可读性
