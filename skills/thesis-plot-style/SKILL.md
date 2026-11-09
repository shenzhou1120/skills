---
name: thesis-plot-style
description: "Use when creating, revising, auditing, or polishing plots for the user's PhD thesis, manuscript figures, scientific charts, Matplotlib scripts, or Python figure styling. Applies the user's default plot style: Times New Roman typography, light gray dashed grids, compact paper-friendly sizes, in-plot legends when possible, no plot titles in figure panels, and axis limits computed from the data range with lower bounds rounded down and upper bounds rounded up."
---

# Thesis Plot Style

Use this skill whenever making or revising a static scientific plot for the user's thesis,
paper, slides, or figure scripts. If another figure skill gives a different aesthetic
default, this user's local thesis style takes precedence unless the user says otherwise.

## Required Matplotlib Defaults

Set the font globally near the top of Python plotting scripts:

```python
import matplotlib.pyplot as plt

plt.rcParams["font.family"] = "Times New Roman"
```

For most axes, keep a light gray dashed grid:

```python
ax.grid(True, linestyle="--", alpha=0.5)
```

Keep a full box frame around the plot. Do not remove the top or right spines:

```python
for spine in ax.spines.values():
    spine.set_visible(True)
```

Use this grid by default for line plots, scatter plots, grouped bars, box plots, violin
plots, heatmaps with numeric axes, and most quantitative panels. Omit or reduce it only
when it makes the data harder to read, such as dense image panels, microscopy plates,
confusion matrices with strong cell borders, or already-grid-like heatmaps.

## Figure Sizes

Prefer compact single-panel sizes suitable for thesis or manuscript columns:

```python
(3, 2)
(3.5, 2.5)
(3.5, 3.5)
(4, 3)
(4.5, 3)
```

Use larger canvases for multi-panel figures:

```python
(6, 5.5)
(10, 2)
(12, 4)
(12, 8)
```

Choose the smallest size that keeps labels, ticks, legends, and statistical annotations
legible without crowding.

## Legend Rule

Place legends inside the plot area first when they do not obscure data:

```python
ax.legend(frameon=False, loc="best")
```

If an in-plot legend covers important data, place it below the axis instead:

```python
ax.legend(
    frameon=False,
    loc="upper center",
    bbox_to_anchor=(0.5, -0.18),
    ncol=2,
)
```

Avoid right-side legends unless the plot is unusually wide or the user asks for them.

## Axis Limit Rule

Axis ranges must be computed from the actual numeric range of all displayed data. Do not
crop data points, bars, fitted lines, error bars, confidence bands, text labels,
significance brackets, or reference markers.

When setting limits manually, first collect the x and y values that determine the visible
extent, then round the lower bound down and the upper bound up:

```python
import math

x_min, x_max = min(x_values), max(x_values)
y_min, y_max = min(y_values), max(y_values)
ax.set_xlim(math.floor(x_min), math.ceil(x_max))
ax.set_ylim(math.floor(y_min), math.ceil(y_max))
```

For bar plots or error-bar plots, include the bar bases and error extents in the computed
range before rounding. If all values on an axis are identical, expand the rounded limits
by a small whole-number step so the data remain visible, for example `value - 1` to
`value + 1`.

## Title Rule

Do not add a plot title inside the figure panel by default. Avoid:

```python
ax.set_title("...")
plt.title("...")
```

Put the explanation in the manuscript figure legend, slide text, caption, or surrounding
document instead. Use panel labels only when building multi-panel figures.

## Panel Label Rule

Use bold lowercase letters in parentheses: `(a)`, `(b)`, `(c)`, and so on, ordered
left to right and then top to bottom. Place each label outside the axes frame at the
upper-left of its subplot, not inside the plotting area. Keep labels clear of ticks,
axis labels, statistical annotations, and neighboring panels.

```python
# 坐标相对于子图边框；负 x 与大于 1 的 y 将标号放到框外左上方。
ax.text(
    -0.14, 1.045, f"({chr(97 + panel_index)})",
    transform=ax.transAxes,
    ha="left", va="bottom",
    fontsize=12, fontweight="bold",
    clip_on=False,
)
```

The offsets are a starting point; adjust them to the layout while keeping the labels
outside the upper-left corner. Reserve sufficient layout space and verify that labels
remain visible in both PNG and PDF exports (for example, with `bbox_inches="tight"`).

## Metric Label Rule

RMSE must include its physical unit everywhere it appears: axis labels, annotations,
legends, captions, tables, and text boxes. Use the same unit as the target variable.

Examples:

```python
ax.set_ylabel("RMSE (m)")
ax.text(x, y, "RMSE = 2.3 m")
```

Do not write unitless `RMSE = 2.3` unless the metric is explicitly dimensionless or
normalized, in which case label it clearly, such as `Normalized RMSE`.

## Quick QA Before Delivery

- Confirm `Times New Roman` is set globally in the script.
- Confirm most quantitative axes use `ax.grid(True, linestyle="--", alpha=0.5)`.
- Confirm all four plot spines are visible so the panel has a full surrounding frame.
- Confirm the legend is inside the plot unless it hides data; otherwise place it below.
- Confirm no ordinary single-panel plot title is present.
- Confirm multi-panel labels use bold lowercase parentheses, such as `(a)`, outside each subplot frame at the upper-left, without clipping or overlaps.
- Confirm every RMSE value includes the correct unit, unless it is explicitly normalized or dimensionless.
- Confirm x/y limits are computed from the full displayed data range, with lower bounds rounded down and upper bounds rounded up.
- Confirm the selected figure size is compact for single panels and enlarged only for multi-panel layouts.

