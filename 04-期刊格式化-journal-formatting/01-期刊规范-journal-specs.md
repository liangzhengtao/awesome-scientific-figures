# 10-期刊规范 Journal Specifications

> Figure formatting requirements for major scientific journals.

## When to Use | 适用场景

- Preparing figures for a specific journal submission
- Checking existing figures against journal requirements
- Converting figures between journal formats
- Setting up matplotlib/ggplot2 defaults for a target journal
- Understanding resolution, font, and color requirements

**Not ideal for:** Creating the figure itself (use other skill files), layout composition (use multi-panel layouts).

---

## Journal Specification Tables | 期刊规范表

### Dimensions & Format

| Journal    | Single Width | Double Width | Max Height | Format      | Resolution     |
|-----------|-------------|-------------|-----------|-------------|----------------|
| **Nature** | 89 mm (3.5 in) | 183 mm (7.2 in) | 247 mm | PDF, EPS, AI | 300 dpi min    |
| **Science** | 85 mm (3.3 in) | 178 mm (7.0 in) | 230 mm | PDF, EPS, TIFF | 300 dpi min  |
| **IEEE**   | 88 mm (3.5 in) | 181 mm (7.16 in) | 241 mm | EPS, PDF, TIFF | 300 dpi (600 preferred) |
| **ACS**    | 83 mm (3.25 in) | 178 mm (7.0 in) | 235 mm | PDF, EPS, TIFF | 300 dpi min  |
| **Cell**   | 85 mm (3.35 in) | 178 mm (7.0 in) | 230 mm | PDF, EPS, TIFF | 300 dpi min  |
| **PNAS**   | 87 mm (3.42 in) | 178 mm (7.0 in) | 228 mm | EPS, PDF, TIFF | 300 dpi min  |
| **Elsevier** | 90 mm (3.54 in) | 190 mm (7.48 in) | 240 mm | EPS, PDF, TIFF | 300 dpi min  |
| **Springer** | 84 mm (3.3 in) | 174 mm (6.85 in) | 234 mm | EPS, PDF, TIFF | 300 dpi min  |

### Typography

| Journal    | Font Family    | Min Font Size | Title Size | Label Size |
|-----------|---------------|--------------|-----------|-----------|
| **Nature** | Arial/Helvetica | 5pt (6pt preferred) | 8–10pt | 7–8pt    |
| **Science** | Arial/Helvetica | 6pt         | 8–10pt   | 7–8pt    |
| **IEEE**   | Times New Roman | 8pt         | 10pt     | 8–9pt    |
| **ACS**    | Helvetica/Arial | 6pt (8pt preferred) | 9–10pt | 7–8pt  |
| **Cell**   | Helvetica/Arial | 6pt         | 8–10pt   | 7–8pt    |
| **PNAS**   | Arial/Helvetica | 6pt         | 9pt      | 8pt      |

### Color Mode

| Journal    | Color Mode    | Grayscale Required? | Notes                  |
|-----------|--------------|--------------------|-----------------------|
| **Nature** | CMYK for print | Yes (supplementary) | RGB for online only   |
| **Science** | CMYK for print | Recommended       | Authors pay for color  |
| **IEEE**   | RGB (online)  | Required for print | CMYK for print edition|
| **ACS**    | CMYK preferred | Recommended       | RGB accepted for web   |
| **Cell**   | CMYK for print | Required for print | Separate web & print   |

---

## Code Templates | 代码模板

### Python — Nature preset

```python
import matplotlib.pyplot as plt

NATURE_STYLE = {
    'font.family': 'sans-serif',
    'font.sans-serif': ['Arial', 'Helvetica', 'DejaVu Sans'],
    'font.size': 7,
    'axes.labelsize': 8,
    'axes.titlesize': 9,
    'xtick.labelsize': 7,
    'ytick.labelsize': 7,
    'legend.fontsize': 7,
    'figure.dpi': 300,
    'savefig.dpi': 300,
    'savefig.bbox': 'tight',
    'savefig.pad_inches': 0.05,
    'axes.linewidth': 0.5,
    'lines.linewidth': 0.8,
    'xtick.major.width': 0.5,
    'ytick.major.width': 0.5,
    'xtick.major.size': 3,
    'ytick.major.size': 3,
    'axes.spines.top': False,
    'axes.spines.right': False,
}

def nature_figure(width='single', ratio=0.75):
    """Create a Nature-sized figure.
    width: 'single' (89mm) or 'double' (183mm)
    ratio: height/width ratio
    """
    plt.rcParams.update(NATURE_STYLE)
    w_mm = 89 if width == 'single' else 183
    w_in = w_mm / 25.4
    h_in = w_in * ratio
    fig, ax = plt.subplots(figsize=(w_in, h_in))
    return fig, ax

# Usage
fig, ax = nature_figure('single')
ax.plot([1, 2, 3], [1, 4, 9])
fig.savefig('nature_fig.pdf')  # Vector format
fig.savefig('nature_fig.tif', dpi=300)  # Raster format
plt.close(fig)
```

### Python — IEEE preset

```python
import matplotlib.pyplot as plt

IEEE_STYLE = {
    'font.family': 'serif',
    'font.serif': ['Times New Roman', 'DejaVu Serif'],
    'font.size': 8,
    'axes.labelsize': 9,
    'axes.titlesize': 10,
    'xtick.labelsize': 8,
    'ytick.labelsize': 8,
    'legend.fontsize': 8,
    'figure.dpi': 600,
    'savefig.dpi': 600,
    'savefig.bbox': 'tight',
    'axes.linewidth': 0.6,
    'lines.linewidth': 1.0,
    'xtick.major.width': 0.6,
    'ytick.major.width': 0.6,
    'xtick.major.size': 3,
    'ytick.major.size': 3,
}

def ieee_figure(width='single', ratio=0.75):
    plt.rcParams.update(IEEE_STYLE)
    w_in = 3.5 if width == 'single' else 7.16
    h_in = w_in * ratio
    fig, ax = plt.subplots(figsize=(w_in, h_in))
    return fig, ax
```

### R — ggplot2 journal themes

```r
library(ggplot2)

# Nature theme
theme_nature <- function(base_size = 7) {
  theme_classic(base_size = base_size, base_family = "Arial") +
    theme(
      axis.line = element_line(linewidth = 0.3),
      axis.ticks = element_line(linewidth = 0.3),
      axis.ticks.length = unit(1.5, "pt"),
      legend.background = element_blank(),
      legend.key.size = unit(0.8, "lines"),
      strip.background = element_blank(),
      strip.text = element_text(size = base_size + 1, face = "bold"),
      plot.margin = margin(2, 4, 2, 2, "pt")
    )
}

# IEEE theme
theme_ieee <- function(base_size = 8) {
  theme_classic(base_size = base_size, base_family = "Times") +
    theme(
      axis.line = element_line(linewidth = 0.4),
      axis.ticks = element_line(linewidth = 0.4),
      axis.ticks.length = unit(2, "pt"),
      legend.background = element_blank(),
      plot.margin = margin(3, 5, 3, 3, "pt")
    )
}

# Usage
p <- ggplot(data, aes(x, y)) +
  geom_point() +
  theme_nature()

ggsave("nature_fig.pdf", p, width = 3.5, height = 2.625, units = "in")
```

---

## Style Specifications | 样式规范

### Pre-submission Checklist

- [ ] Figure width matches journal single/double column spec
- [ ] Font family matches journal requirement (serif vs sans-serif)
- [ ] Font size ≥ journal minimum (typically 6–8pt)
- [ ] Resolution ≥ 300 dpi for raster elements
- [ ] Vector format (PDF/EPS) preferred over raster (TIFF/PNG)
- [ ] Color mode correct (RGB for online, CMYK for print)
- [ ] Grayscale printout is legible
- [ ] No text in figure is rasterized (all text should be vector)
- [ ] File size under journal limit (typically 10 MB)
- [ ] Panel labels (a, b, c...) in bold, positioned consistently
- [ ] All abbreviations defined in figure caption
- [ ] Scale bars present where applicable

### Panel Label Convention

```python
# Position: upper-left corner of each panel
ax.text(-0.1, 1.05, '(a)', transform=ax.transAxes,
        fontsize=10, fontweight='bold', va='top')
```

### Export Best Practices

```python
# Vector (preferred)
fig.savefig('fig.pdf', bbox_inches='tight', pad_inches=0.05)
fig.savefig('fig.eps', bbox_inches='tight')

# High-res raster (if vector not accepted)
fig.savefig('fig.tif', dpi=300, bbox_inches='tight',
            pil_kwargs={'compression': 'tiff_lzw'})

# Convert CMYK for print journals (requires Pillow + ICC profile)
from PIL import Image
img = Image.open('fig.tif')
img_cmyk = img.convert('CMYK')
img_cmyk.save('fig_cmyk.tif')
```

---

## Common Pitfalls | 常见错误

1. **Wrong font family** — IEEE requires serif (Times); Nature/Science require sans-serif (Arial)
2. **Font too small** — Minimum 6pt; journals will reject figures with unreadable text
3. **Low resolution** — 72 dpi screenshots are rejected; always use 300+ dpi
4. **Rasterized text** — Saving as PNG rasterizes text; always use PDF/EPS
5. **Wrong color mode** — Print journals need CMYK; sending RGB causes color shifts
6. **Overcrowded figures** — Leave white space; don't crowd panels
7. **Missing panel labels** — Multi-panel figures must be labeled (a), (b), (c)...

---

## 中文版本 | Chinese Summary

### 核心尺寸速查

| 期刊    | 单栏宽度  | 双栏宽度  | 字体       |
|--------|---------|---------|-----------|
| Nature | 89mm    | 183mm   | Arial 6pt+ |
| Science| 85mm    | 178mm   | Arial 6pt+ |
| IEEE   | 88mm    | 181mm   | Times 8pt+ |
| ACS    | 83mm    | 178mm   | Helvetica 6pt+ |

### 投稿前检查清单

```python
# 设置期刊预设（以 Nature 为例）
plt.rcParams['font.sans-serif'] = ['Arial', 'Helvetica']
plt.rcParams['font.size'] = 7
plt.rcParams['figure.dpi'] = 300

# 单栏图尺寸
fig, ax = plt.subplots(figsize=(3.5, 2.625))  # 89mm / 25.4 = 3.5in
```

### 关键注意

- 字体：IEEE 用 Times（衬线），Nature/Science 用 Arial（无衬线）
- 分辨率：≥ 300 dpi，推荐 600 dpi
- 格式：优先 PDF/EPS 矢量格式，避免 PNG
- 色彩：印刷版需要 CMYK，在线版用 RGB
- 必须确保灰度打印可读
