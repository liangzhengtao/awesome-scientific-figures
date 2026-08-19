# 09-神经网络图 Neural Network Diagrams

> Deep learning architecture visualization for scientific publications.

## When to Use | 适用场景

- Presenting novel model architectures in papers
- Comparing baseline vs. proposed model designs
- Explaining layer-by-layer transformations to reviewers
- Visualizing attention mechanisms and feature maps
- Creating graphical abstracts for deep learning papers

**Not ideal for:** Training curves (use line charts), hyperparameter tuning (use heatmaps), model performance comparison (use bar charts).

---

## Code Templates | 代码模板

### Python — matplotlib (simple MLP)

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

fig, ax = plt.subplots(figsize=(6, 3.5))
ax.set_xlim(-0.5, 10)
ax.set_ylim(-0.5, 5)
ax.axis('off')
ax.set_aspect('equal')

# Layer configuration: (x_center, neurons, label, color)
layers = [
    (1, [0, 1, 2, 3, 4], 'Input\n(5)', '#85c1e9'),
    (3.5, [0.5, 1.5, 2.5, 3.5], 'Hidden 1\n(4)', '#3498db'),
    (6, [0.5, 1.5, 2.5, 3.5], 'Hidden 2\n(4)', '#2166ac'),
    (8.5, [1, 2, 3], 'Output\n(3)', '#b2182b'),
]

# Draw connections first (behind neurons)
for i in range(len(layers) - 1):
    x1, neurons1, _, _ = layers[i]
    x2, neurons2, _, _ = layers[i + 1]
    for y1 in neurons1:
        for y2 in neurons2:
            ax.plot([x1, x2], [y1, y2], 'k-', linewidth=0.15, alpha=0.3)

# Draw neurons
for x, neurons, label, color in layers:
    for y in neurons:
        circle = plt.Circle((x, y), 0.25, facecolor=color,
                            edgecolor='black', linewidth=0.8, zorder=5)
        ax.add_patch(circle)
    ax.text(x, -0.7, label, ha='center', va='top', fontsize=8, fontweight='bold')

# Arrow showing data flow
ax.annotate('', xy=(8, 4.8), xytext=(1.5, 4.8),
            arrowprops=dict(arrowstyle='->', lw=1.5, color='#666666'))
ax.text(4.75, 5.0, 'Forward Pass', ha='center', fontsize=9, color='#666666')

fig.savefig('nn_mlp.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — matplotlib (CNN architecture blocks)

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

fig, ax = plt.subplots(figsize=(8, 2.5))
ax.set_xlim(0, 16)
ax.set_ylim(0, 4)
ax.axis('off')

def draw_block(ax, x, y, w, h, label, sublabel, color):
    block = mpatches.FancyBboxPatch((x, y), w, h,
                                     boxstyle="round,pad=0.08",
                                     facecolor=color, edgecolor='black',
                                     linewidth=0.8, alpha=0.85)
    ax.add_patch(block)
    ax.text(x + w/2, y + h/2 + 0.15, label, ha='center', va='center',
            fontsize=8, fontweight='bold', color='white')
    ax.text(x + w/2, y + h/2 - 0.2, sublabel, ha='center', va='center',
            fontsize=6, color='white', alpha=0.9)

def draw_arrow(ax, x1, y1, x2, y2):
    ax.annotate('', xy=(x2, y2), xytext=(x1, y1),
                arrowprops=dict(arrowstyle='->', color='black', lw=1.0))

# CNN blocks: decreasing height = feature map reduction
blocks = [
    (0.5, 0.5, 2, 3, 'Conv1', '64×32×32', '#1a5276'),
    (3, 0.7, 2, 2.6, 'Pool1', '64×16×16', '#2166ac'),
    (5.5, 0.9, 2, 2.2, 'Conv2', '128×16×16', '#1a5276'),
    (8, 1.1, 2, 1.8, 'Pool2', '128×8×8', '#2166ac'),
    (10.5, 1.3, 2, 1.4, 'FC', '256', '#b2182b'),
    (13, 1.5, 2, 1, 'Softmax', 'C', '#b2182b'),
]

for x, y, w, h, label, sub, color in blocks:
    draw_block(ax, x, y, w, h, label, sub, color)

for i in range(len(blocks) - 1):
    x1 = blocks[i][0] + blocks[i][2]
    y1 = blocks[i][1] + blocks[i][3] / 2
    x2 = blocks[i + 1][0]
    y2 = blocks[i + 1][1] + blocks[i + 1][3] / 2
    draw_arrow(ax, x1, y1, x2, y2)

# Input image
ax.text(0.5, 3.8, 'Input: 3×32×32', fontsize=7, ha='left', color='#666666')
ax.text(13.5, 2.8, 'Output:\nClass Prob.', fontsize=7, ha='center', color='#666666')

fig.savefig('nn_cnn_blocks.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — PyTorch + torchview (auto-generate)

```python
# Requires: pip install torchview torch
import torch
import torch.nn as nn
from torchview import draw_graph

class SimpleCNN(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 64, 3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
            nn.Conv2d(64, 128, 3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
        )
        self.classifier = nn.Sequential(
            nn.Linear(128 * 8 * 8, 256), nn.ReLU(),
            nn.Linear(256, num_classes),
        )

    def forward(self, x):
        x = self.features(x)
        x = x.view(x.size(0), -1)
        return self.classifier(x)

model = SimpleCNN()
graph = draw_graph(model, input_size=(1, 3, 32, 32),
                   expand_nested=True, save_graph=True,
                   filename='nn_torchview', directory='.')
```

### R — DiagrammeR (simple NN)

```r
library(DiagrammeR)

grViz("
digraph neuralnet {
  graph [layout = neato, dpi = 300, overlap = false]
  node [shape = circle, style = filled, fontname = 'Times',
        fontsize = 8, fixedsize = true, width = 0.4]

  // Input layer
  subgraph cluster_in { label = 'Input'; style = dashed
    node [fillcolor = '#85c1e9']
    i1 [pos = '0,4!'] i2 [pos = '0,3!'] i3 [pos = '0,2!']
  }
  // Hidden layer
  subgraph cluster_h { label = 'Hidden'; style = dashed
    node [fillcolor = '#2166ac', fontcolor = 'white']
    h1 [pos = '2,4.5!'] h2 [pos = '2,3!'] h3 [pos = '2,1.5!']
  }
  // Output layer
  subgraph cluster_o { label = 'Output'; style = dashed
    node [fillcolor = '#b2182b', fontcolor = 'white']
    o1 [pos = '4,3.5!'] o2 [pos = '4,2.5!']
  }

  // Connections
  edge [color = '#333333', penwidth = 0.5]
  {i1 i2 i3} -> {h1 h2 h3}
  {h1 h2 h3} -> {o1 o2}
}
")
```

---

## Style Specifications | 样式规范

### Layer Visualization Styles

| Style          | Best For               | Detail Level |
|---------------|------------------------|--------------|
| Neuron circles | MLP, simple networks  | Individual neurons |
| Block diagrams | CNN, complex models   | Layer types + dimensions |
| Tensor flow    | Feature map transforms | Shape annotations |
| Auto-generated | Any PyTorch/TF model  | Exact architecture |

### Block Diagram Conventions

- Block height proportional to spatial resolution (CNN)
- Block width proportional to feature depth
- Color-code: Conv (blue), Pool (light blue), FC (red), Norm (green)
- Always annotate tensor shapes: `channels × H × W`

### Connection Style

- Neuron diagrams: thin gray lines (linewidth 0.1–0.3), alpha 0.3
- Block diagrams: solid arrows between blocks
- Skip connections: dashed curved arrows
- Attention: wavy or bold arrows

---

## Common Pitfalls | 常见错误

1. **Drawing every connection** — For CNNs, showing every weight is unreadable; use block diagrams
2. **Missing tensor dimensions** — Always annotate input/output shapes at each layer
3. **Inconsistent scale** — Block sizes should reflect actual dimension changes
4. **Too many layers shown** — For ResNet-50, show a few representative blocks, not all 50
5. **No input/output annotation** — Always show what goes in and what comes out
6. **Unclear figure caption** — Describe the architecture in the caption, not just "The model architecture"

---

## 中文版本 | Chinese Summary

### 什么时候用神经网络图？

- 论文中展示**新颖的模型架构**
- 对比 baseline 和 proposed model 的设计差异
- 图形摘要（graphical abstract）中的模型概览

### 核心要点

```python
# 两种风格：
# 1. 神经元连线图 — 适合 MLP/小网络
for y1 in neurons1:
    for y2 in neurons2:
        ax.plot([x1, x2], [y1, y2], 'k-', linewidth=0.15, alpha=0.3)

# 2. 块状图 — 适合 CNN/大网络（推荐）
# 块高度 ∝ 空间分辨率，块宽度 ∝ 通道数
draw_block(ax, x, y, w, h, 'Conv', '64×32×32', '#2166ac')
```

### 注意事项

- CNN 不要画每个连接，用**块状图**表示层类型和维度
- 必须标注每层的输入输出 tensor 维度
- 深层网络（ResNet-50）只展示代表性模块，不要全部画出
- 块大小应反映实际维度变化
- 跳跃连接用虚线弧形箭头
- 图注中用文字描述架构，不要只写"模型架构"
