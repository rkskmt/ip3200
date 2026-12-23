# Figures

Which tool draws a figure (no D2; a screenshot, a picture drawn in HTML/SVG): [slide-notation.md](slide-notation.md) §11.

## Matplotlib

- **Whenever using matplotlib, `import matplotlib_fontja`** — even if the current plot has no Japanese text, for consistency.
- **Do not use `rcParams['font.family']`** for Japanese — it never works reliably. `matplotlib_fontja` is the only reliable approach.
- The size and color limit of displayed figures (`tools/fig_cap.py`): [tools/README.md](../tools/README.md)

## Sizing

- **Figure/image sizing: `#| out-width` and pixel `width` attributes do NOT work.** Shrink figures with `#| classes: fig-small` (max-height 300px) / `fig-medium` (400px) on the cell, or wrap in `::: {.fig width="60%"}`. After resizing, check the rendered slide: a callout pushed below the fold by an oversized figure is the usual symptom. Why: [knowhow/figure-sizing.md](knowhow/figure-sizing.md).
