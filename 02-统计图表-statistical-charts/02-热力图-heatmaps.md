# 05-热力图 Heatmaps

> Correlation matrix and matrix data visualization for scientific publications.

## When to Use | 适用场景

- Correlation matrices between multiple variables
- Confusion matrices in classification tasks
- Gene expression heatmaps (transcriptomics)
- Cluster analysis dendrograms + heatmap combos
- Spatial or temporal patterns in gridded data
- Hyperparameter search results

**Not ideal for:** Two-variable relationships (use scatter), time series trends (use line charts), precise value reading (use tables).

---

## Code Templates | 代码模板

### Python — matplotlib (correlation matrix)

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

np.random.seed(42)
variables = ['Age', 'BMI', 'BP', 'Glucose', 'HbA1c', 'LDL']
data = np.random.randn(200, 6)
# Introduce correlations
data[:, 1] = 0.7 * data[:, 0] + 0.3 * np.random.randn(200)
data[:, 2] = 0.5 * data[:, 1] + 0.5 * np.random.randn(200)
data[:, 4] = 0.6 * data[:, 3] + 0.4 * np.random.randn(200)

corr = np.corrcoef(data.T)

fig, ax = plt.subplots(figsize=(4, 3.5))

# Diverging colormap centered at 0
im = ax.imshow(corr, cmap='RdBu_r', vmin=-1, vmax=1, aspect='equal')

# Add correlation values
for i in range(len(variables)):
    for j in range(len(variables)):
        color = 'white' if abs(corr[i, j]) > 0.6 else 'black'
        ax.text(j, i, f'{corr[i, j]:.2f}', ha='center', va='center',
                fontsize=7, color=color)

ax.set_xticks(range(len(variables)))
ax.set_yticks(range(len(variables)))
ax.set_xticklabels(variables, rotation=45, ha='right', fontsize=8)
ax.set_yticklabels(variables, fontsize=8)

cbar = fig.colorbar(im, ax=ax, fraction=0.046, pad=0.04)
cbar.set_label('Pearson r', fontsize=9)
cbar.ax.tick_params(labelsize=8)

fig.savefig('correlation_heatmap.pdf', bbox_inches='tight')
plt.close(fig)
```

### Python — seaborn (clustered heatmap)

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

np.random.seed(42)
genes = [f'Gene_{i}' for i in range(20)]
samples = [f'S{i}' for i in range(10)]
expression = pd.DataFrame(np.random.randn(20, 10), index=genes, columns=samples)

# Add block structure
expression.iloc[:10, :5] += 2
expression.iloc[10:, 5:] += 1.5

g = sns.clustermap(expression, cmap='YlOrRd', figsize=(5, 6),
                   standard_scale=1,  # scale rows
                   linewidths=0.3, linecolor='white',
                   cbar_kws={'label': 'Z-score'},
                   dendrogram_ratio=(0.15, 0.12),
                   figsize=(5, 6))

g.fig.savefig('clustered_heatmap.pdf', bbox_inches='tight')
plt.close(g.fig)
```

### R — pheatmap (gene expression)

```r
library(pheatmap)

set.seed(42)
mat <- matrix(rnorm(200), nrow = 20, ncol = 10)
rownames(mat) <- paste0("Gene_", 1:20)
colnames(mat) <- paste0("S", 1:10)

# Add block structure
mat[1:10, 1:5] <- mat[1:10, 1:5] + 2
mat[11:20, 6:10] <- mat[11:20, 6:10] + 1.5

# Annotation
annotation_col <- data.frame(
  Condition = factor(rep(c("Control", "Treatment"), each = 5)),
  row.names = colnames(mat)
)

pdf("clustered_heatmap.pdf", width = 5, height = 6)
pheatmap(mat,
         scale = "row",
         color = colorRampPalette(c("#2166ac", "white", "#b2182b"))(100),
         annotation_col = annotation_col,
         clustering_distance_rows = "euclidean",
         clustering_distance_cols = "euclidean",
         fontsize = 8,
         cellwidth = 20, cellheight = 15,
         border_color = "white",
         linewidths = 0.3)
dev.off()
```

---

## Style Specifications | 样式规范

### Colormap Selection

| Data Type              | Recommended Colormap | Why                          |
|-----------------------|---------------------|------------------------------|
| Correlation (-1 to 1) | `RdBu_r`           | Diverging, centered at 0     |
| Positive values       | `YlOrRd`, `viridis` | Sequential, intuitive        |
| Gene expression       | `YlOrRd` or custom  | Standard in genomics         |
| Confusion matrix      | `Blues`             | Sequential, clean            |
| Diverging (±)         | `coolwarm`, `bwr`   | Symmetric around midpoint    |

### Annotation and Labels

- Show values in cells when matrix < 15×15
- Use white text on dark cells, black on light cells
- Rotate x-axis labels 45° to avoid overlap
- Add colorbar with clear label and numeric scale

### Clustering

- Use hierarchical clustering for exploratory analysis
- Set `standard_scale=1` (row) or `0` (column) for comparability
- Distance metric: Euclidean (continuous), Jaccard (binary)
- Linkage: Ward's method for compact clusters

---

## Common Pitfalls | 常见错误

1. **Rainbow colormap** — Never use `jet`/`rainbow`; they create perceptual artifacts
2. **Not scaling rows** — Without scaling, high-expression genes dominate the color range
3. **Missing colorbar label** — Always label the colorbar with units or scale
4. **Too many cells** — Heatmaps > 100×100 become unreadable; aggregate or subset
5. **Misleading center** — Diverging colormaps must be centered at the logical midpoint
6. **Clustering without justification** — Random data still produces clusters; assess significance

---

## 中文版本 | Chinese Summary

### 什么时候用热力图？

- 展示**多变量之间的相关性矩阵**
- 基因表达谱的聚类分析
- 混淆矩阵的可视化
- 超参数搜索结果的对比

### 核心要点

```python
# 相关性热力图
im = ax.imshow(corr, cmap='RdBu_r', vmin=-1, vmax=1)
# 单元格内标注数值
ax.text(j, i, f'{corr[i,j]:.2f}', ha='center', va='center')

# 聚类热力图（seaborn）
sns.clustermap(data, cmap='YlOrRd', standard_scale=1)
```

### 注意事项

- **禁止使用彩虹色图**（jet/rainbow），改用感知均匀色图
- 相关性矩阵用发散色图 `RdBu_r`，以 0 为中心
- 矩阵超过 15×15 时不在格内标注数值
- 必须添加 colorbar 并标注刻度含义
- 聚类前考虑是否需要对行/列标准化
- 大矩阵（> 100×100）需聚合或筛选后再展示
