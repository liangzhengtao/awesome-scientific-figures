# 13-R绑图 R Plotting

> R visualization ecosystem for scientific figures.

## When to Use | 适用场景

- Statistical analysis workflows already in R
- Grammar of graphics approach to figure construction
- Bioinformatics and genomics visualizations
- Bayesian posterior visualization
- Elegant, layered statistical graphics

---

## Library Comparison Matrix | 库功能对比

| Feature              | ggplot2  | base R  | lattice  | plotly.R | patchwork |
|---------------------|---------|---------|---------|---------|----------|
| Publication quality | ★★★★★  | ★★★    | ★★★    | ★★      | ★★★★★   |
| Layered grammar     | ★★★★★  | ★       | ★★★    | ★★★    | N/A      |
| Customization       | ★★★★★  | ★★★★  | ★★★    | ★★★★   | ★★★     |
| Learning curve      | Medium  | Easy    | Medium  | Easy    | Easy     |
| Multi-panel         | Facets  | Manual  | Facets  | subplots| ★★★★★   |
| Interactive         | plotly  | shiny   | None    | ★★★★★  | None     |
| Themes              | ★★★★★  | Manual  | ★★★    | ★★★    | Inherits |
| Extensions          | 100+    | None    | Few     | Some    | ★★★     |

---

## Code Templates | 代码模板

### ggplot2 — Publication theme

```r
library(ggplot2)

# ---- Publication theme presets ----

# Nature style
theme_nature <- function(base_size = 7) {
  theme_classic(base_size = base_size, base_family = "Arial") %+replace%
    theme(
      # Axes
      axis.line = element_line(linewidth = 0.3, color = "black"),
      axis.ticks = element_line(linewidth = 0.3, color = "black"),
      axis.ticks.length = unit(1.5, "pt"),

      # Text
      axis.title = element_text(size = base_size + 1),
      axis.text = element_text(size = base_size, color = "black"),

      # Legend
      legend.background = element_blank(),
      legend.key = element_blank(),
      legend.key.size = unit(0.8, "lines"),
      legend.margin = margin(0, 0, 0, 0),

      # Panel
      panel.background = element_blank(),
      panel.border = element_blank(),
      strip.background = element_blank(),
      strip.text = element_text(size = base_size + 1, face = "bold"),

      # Plot
      plot.margin = margin(2, 4, 2, 2, "pt"),
      complete = TRUE
    )
}

# IEEE style (serif fonts)
theme_ieee <- function(base_size = 8) {
  theme_classic(base_size = base_size, base_family = "Times") %+replace%
    theme(
      axis.line = element_line(linewidth = 0.4),
      axis.ticks = element_line(linewidth = 0.4),
      axis.ticks.length = unit(2, "pt"),
      legend.background = element_blank(),
      plot.margin = margin(3, 5, 3, 3, "pt"),
      complete = TRUE
    )
}

# ACS style
theme_acs <- function(base_size = 8) {
  theme_classic(base_size = base_size, base_family = "Helvetica") %+replace%
    theme(
      axis.line = element_line(linewidth = 0.5),
      axis.ticks = element_line(linewidth = 0.5),
      legend.background = element_blank(),
      plot.margin = margin(3, 5, 3, 3, "pt"),
      complete = TRUE
    )
}
```

### ggplot2 — Colorblind-safe palettes

```r
# Wong palette (Nature Methods 2011)
cb_wong <- c("#0072B2", "#D55E00", "#009E73",
             "#CC79A7", "#56B4E9", "#E69F00",
             "#F0E442", "#999999")

# Okabe-Ito palette
cb_okabe <- c("#E69F00", "#56B4E9", "#009E73",
              "#F0E442", "#0072B2", "#D55E00",
              "#CC79A7", "#000000")

# Apply to ggplot
scale_color_cb <- function(palette = cb_wong) {
  scale_color_manual(values = palette)
}

scale_fill_cb <- function(palette = cb_wong) {
  scale_fill_manual(values = palette)
}

# Usage
ggplot(df, aes(x, y, color = group)) +
  geom_point() +
  scale_color_cb() +
  theme_nature()
```

### ggplot2 — Multi-panel with patchwork

```r
library(patchwork)

p1 <- ggplot(mtcars, aes(wt, mpg)) +
  geom_point(color = "#0072B2") +
  geom_smooth(method = "lm", color = "#D55E00") +
  theme_nature()

p2 <- ggplot(mtcars, aes(factor(cyl), mpg, fill = factor(cyl))) +
  geom_boxplot(show.legend = FALSE) +
  scale_fill_manual(values = cb_wong[1:3]) +
  theme_nature()

p3 <- ggplot(mtcars, aes(mpg, fill = factor(cyl))) +
  geom_density(alpha = 0.5) +
  scale_fill_manual(values = cb_wong[1:3]) +
  theme_nature()

# Layout: p1 spans top, p2 and p3 on bottom
combined <- p1 / (p2 | p3) +
  plot_layout(heights = c(1.2, 1)) +
  plot_annotation(
    tag_levels = 'a',
    tag_prefix = '(',
    tag_suffix = ')',
    theme = theme(plot.tag = element_text(face = 'bold', size = 10))
  )

ggsave("combined_figure.pdf", combined,
       width = 7, height = 5, units = "in")
```

### ggplot2 — Specialized scientific plots

```r
library(ggplot2)
library(ggridges)    # Ridgeline plots
library(ggbeeswarm)  # Beeswarm plots
library(ggrepel)     # Non-overlapping labels
library(ggforce)     # Advanced geometries

# Ridgeline plot (joy plot) — great for many distributions
ggplot(df, aes(x = value, y = group, fill = stat(x))) +
  geom_density_ridges_gradient(scale = 2, rel_min_height = 0.01) +
  scale_fill_viridis_c(option = "C") +
  theme_ridges() +
  theme_nature()

# Beeswarm plot — individual points without overlap
ggplot(df, aes(x = group, y = value, color = group)) +
  geom_beeswarm(size = 1.5, alpha = 0.6) +
  scale_color_manual(values = cb_wong) +
  theme_nature()

# Volcano plot (common in genomics)
ggplot(deg_results, aes(x = log2FC, y = -log10(pvalue))) +
  geom_point(aes(color = significance), size = 0.8, alpha = 0.5) +
  scale_color_manual(values = c("ns" = "gray", "up" = "#D55E00",
                                 "down" = "#0072B2")) +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed") +
  geom_vline(xintercept = c(-1, 1), linetype = "dashed") +
  geom_text_repel(data = subset(deg_results, label != ""),
                  aes(label = label), size = 3) +
  theme_nature()
```

### Bioconductor — Genomics visualization

```r
# ComplexHeatmap for expression heatmaps
library(ComplexHeatmap)

# Annotation
ha <- HeatmapAnnotation(
  Group = factor(rep(c("Control", "Treatment"), each = 5)),
  col = list(Group = c("Control" = "#0072B2", "Treatment" = "#D55E00"))
)

ht <- Heatmap(mat,
  name = "Expression",
  col = colorRamp2(c(-2, 0, 2), c("#2166ac", "white", "#b2182b")),
  top_annotation = ha,
  show_row_names = TRUE,
  row_names_gp = gpar(fontsize = 7),
  column_names_gp = gpar(fontsize = 8),
  cluster_rows = TRUE,
  cluster_columns = TRUE
)

pdf("expression_heatmap.pdf", width = 6, height = 8)
draw(ht)
dev.off()
```

---

## Export Best Practices | 导出最佳实践

```r
# Vector formats (preferred for publication)
ggsave("figure.pdf", plot = p, width = 3.5, height = 2.625, units = "in")
ggsave("figure.eps", plot = p, width = 3.5, height = 2.625, units = "in",
       device = cairo_ps)

# High-res raster (when vector not accepted)
ggsave("figure.tiff", plot = p, width = 3.5, height = 2.625, units = "in",
       dpi = 300, compression = "lzw")

# For Nature/Science: Arial font, 300 dpi
ggsave("figure_nature.pdf", plot = p + theme_nature(),
       width = 3.5, height = 2.625, units = "in")
```

---

## Common Pitfalls | 常见错误

1. **Using base R for publication** — ggplot2 provides consistent, layered approach
2. **Not installing fonts** — Journal fonts (Arial, Times) must be available on the system
3. **Factor ordering** — Use `factor(x, levels = c(...))` to control category order
4. **Legend clutter** — Use `guides(color = "none")` to remove redundant legends
5. **Facet label styling** — Customize `strip.text` for clean facet labels
6. **Ignoring `ggsave` units** — Always specify `units = "in"` (or "mm", "cm")

---

## 中文版本 | Chinese Summary

### R 可视化库选型

- **ggplot2**：首选，图层语法，高度可定制
- **patchwork**：多图组合，语法简洁
- **ComplexHeatmap**：基因表达热图
- **plotly.R**：交互式探索

### ggplot2 发表模板

```r
# 主题 + 色盲配色 + 导出
theme_nature <- function(base_size = 7) {
  theme_classic(base_size = base_size, base_family = "Arial")
}

cb_wong <- c("#0072B2", "#D55E00", "#009E73", "#CC79A7", "#56B4E9")

p <- ggplot(df, aes(x, y, color = group)) +
  geom_point() +
  scale_color_manual(values = cb_wong) +
  theme_nature()

ggsave("figure.pdf", p, width = 3.5, height = 2.625, units = "in")
```

### 核心建议

- ggplot2 是 R 科研绑图的事实标准
- patchwork 比 cowplot 更简洁地组合多图
- 导出优先 PDF/EPS，指定单位为英寸
- 字体需要系统安装（Arial、Times New Roman）
- 生物信息学用 ComplexHeatmap 替代普通 heatmap
