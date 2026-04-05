---
name: mermaid-quadrant-chart-creator
description: Creates, modifies, or optimizes Mermaid quadrant charts with consistent two-dimension color crossing styling. Use when the user needs a quadrant chart, priority matrix, Eisenhower matrix, Gartner Magic Quadrant, SWOT analysis, or any 2x2 grid visualization in Mermaid.
---

# Mermaid Quadrant Chart

## Quick Start Template

Copy the block below and replace labels, data points, and styling:

```mermaid
---
config:
  themeVariables:
    quadrant1Fill: "#C6E5DF4F"
    quadrant2Fill: "#C6F2C04F"
    quadrant3Fill: "#EBF0EE4F"
    quadrant4Fill: "#C6D8FE4F"
---
quadrantChart
    title Chart Title
    x-axis Low X --> High X
    y-axis Low Y --> High Y
    quadrant-1 Q1 Label
    quadrant-2 Q2 Label
    quadrant-3 Q3 Label
    quadrant-4 Q4 Label
    Point A: [0.8, 0.7]
    Point B: [0.3, 0.2]
```

## Syntax Reference

### Title

```
quadrantChart
    title Your Chart Title
```

### Axes

X-axis (left --> right) and Y-axis (bottom --> top):

```
    x-axis Left Label --> Right Label
    y-axis Bottom Label --> Top Label
```

You can also specify only one side: `x-axis Left Label` or `y-axis Bottom Label`.

### Quadrant Labels

Quadrant numbering in Mermaid:

```
    quadrant-1 Top Right Label      (X high, Y high)
    quadrant-2 Top Left Label       (X low,  Y high)
    quadrant-3 Bottom Left Label    (X low,  Y low)
    quadrant-4 Bottom Right Label   (X high, Y low)
```

### Data Points

Points use `[x, y]` coordinates in the range 0.0 to 1.0:

```
    Point Name: [0.75, 0.80]
    Another Point: [0.25, 0.30]
```

### Quoting Non-ASCII Text

**Always wrap non-ASCII text (e.g., Chinese, Japanese, Korean) in double quotes.** Mermaid's lexer cannot reliably parse non-ASCII characters without quotes, which causes lexical errors. This applies to: `title`, `x-axis`/`y-axis` labels, `quadrant-*` labels, and data point names. ASCII-only text does not need quotes.

## Color Scheme: Two-Dimension Crossing

The four quadrant fills represent two crossing color dimensions:

- **X-axis dimension**: Blue (`#C6D8FE4F`) — visible in Q4 (X high, Y low)
- **Y-axis dimension**: Green (`#C6F2C04F`) — visible in Q2 (X low, Y high)
- **Both dimensions**: Teal (`#C6E5DF4F`) — visible in Q1 (X high, Y high)
- **Neither dimension**: Neutral (`#EBF0EE4F`) — visible in Q3 (X low, Y low)

```
              Y-axis (Green)
              |
              |    Q2              Q1
              |  #C6F2C04F     #C6E5DF4F
              |  (Green)        (Teal)
              |
   -----------+--------------------
              |
              |   Q3               Q4
              | #EBF0EE4F      #C6D8FE4F
              | (Neutral)        (Blue)
              |
              +--------------------> X-axis (Blue)
```

Blue and green are analogous colors (~114° apart on the color wheel), so their mix produces a natural teal rather than a muddy gray. All fills use `4F` (31% alpha) for dark mode compatibility.

### Custom Colors

When the user specifies two base colors (colorX for X-axis, colorY for Y-axis), derive the rest:

- Q4 (X only) = colorX + `"4F"`
- Q2 (Y only) = colorY + `"4F"`
- Q1 (both) = mix(colorX, colorY) + `"4F"`
- Q3 (neither) = mix(colorX, colorY, `#FFFFFF`) + `"4F"`

`mix` = average RGB channels. Do not set text colors — Mermaid's defaults adapt to light/dark mode automatically.

## Point Styling

### Direct Styling

Apply styles inline on each point:

```
    Point A: [0.8, 0.7] color: #ff3300, radius: 10
    Point B: [0.3, 0.2] color: #00ff33, stroke-color: #10f0f0, stroke-width: 3px
```

Available properties: `color`, `radius`, `stroke-color`, `stroke-width`.

### Class-Based Styling

Use `:::className` on points and `classDef`/`class` at the end:

```
    Point A:::high: [0.8, 0.7]
    Point B:::low: [0.3, 0.2]
    Point C:::high: [0.7, 0.9]

    classDef high color: #109060, radius: 10
    classDef low color: #908342, radius: 5
```

Priority: direct styles > class styles > theme styles.

## Theme Variables

Configure via YAML frontmatter `config.themeVariables`:

```yaml
---
config:
  themeVariables:
    quadrant1Fill: "#C6E5DF4F"       # Both dimensions
    quadrant2Fill: "#C6F2C04F"       # Y dimension
    quadrant3Fill: "#EBF0EE4F"       # Neither
    quadrant4Fill: "#C6D8FE4F"       # X dimension
---
```

## Optimization Guidelines

### When Modifying Existing Quadrant Charts

**Rule 1: Preserve data** — Only update styling, do not change points, labels, or axis text.
**Rule 2: Remove existing styles** — Delete old `config.themeVariables` before applying new ones.
**Rule 3: Keep coordinates valid** — All point coordinates must remain in range 0.0–1.0.

**Pre-optimization steps:**
1. Remove old `config.themeVariables` block
2. Verify all point coordinates are valid `[x, y]` in range 0.0–1.0
3. Add the standard theme variables (4 fills only) from the Quick Start Template
4. Optionally customize point styles with direct or class-based styling
