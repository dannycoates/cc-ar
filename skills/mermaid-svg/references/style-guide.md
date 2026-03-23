# Style Guide

Complete visual design system for Mermaid-to-SVG diagrams. Light, professional aesthetic with muted cool colors and warm accents.

## Color Palette

### Node Fill Colors

Use these muted cool tones for node backgrounds. Assign colors by semantic role or cycle through them for visual variety within a diagram.

| Name | Fill | Border (2px) | Use |
|---|---|---|---|
| Slate | `#f1f5f9` | `#94a3b8` | Default nodes, generic steps |
| Sky | `#e0f2fe` | `#7dd3fc` → `#38bdf8` | Input/output, data nodes |
| Blue | `#dbeafe` | `#93c5fd` → `#60a5fa` | Process steps, actions |
| Indigo | `#e0e7ff` | `#a5b4fc` → `#818cf8` | Services, modules, classes |
| Violet | `#ede9fe` | `#c4b5fd` → `#a78bfa` | Abstract concepts, interfaces |
| Teal | `#ccfbf1` | `#5eead4` → `#2dd4bf` | Success states, valid paths |
| Emerald | `#d1fae5` | `#6ee7b7` → `#34d399` | Completion, end states |

### Warm Accent Colors

Use sparingly — for decision points, errors, warnings, or elements needing visual emphasis.

| Name | Fill | Border (2px) | Use |
|---|---|---|---|
| Amber | `#fef3c7` | `#fcd34d` → `#f59e0b` | Decisions, conditionals, warnings |
| Orange | `#ffedd5` | `#fdba74` → `#f97316` | Important highlights |
| Rose | `#ffe4e6` | `#fda4af` → `#f43f5e` | Error states, exceptions |

### Structural Colors

| Element | Color | Notes |
|---|---|---|
| Edge lines | `#94a3b8` (slate-400) | Default edge stroke |
| Edge labels | `#64748b` (slate-500) | Slightly darker than edges |
| Arrowheads | `#94a3b8` (slate-400) | Match edge stroke |
| Subgraph fill | `#f8fafc` (slate-50) | Very light background |
| Subgraph border | `#cbd5e1` (slate-300) | Dashed, 1.5px |
| Subgraph title | `#475569` (slate-600) | 13px, semi-bold |
| Background | transparent | No diagram background |
| Grid/guides | Not rendered | Layout-only concept |

### Special State Colors

| State | Fill | Border | Icon/Marker |
|---|---|---|---|
| Start (state diagram) | `#334155` | none | Filled circle |
| End (state diagram) | `#334155` | `#1e293b` | Filled circle + ring |
| Fork/Join bar | `#334155` | none | Narrow filled rect |
| Destroyed (sequence) | `#ef4444` | none | X marker |

## Typography

### Font Stack

```xml
font-family="Inter, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
```

Declare on the root `<svg>` element. All text inherits.

### Type Scale

| Role | Size | Weight | Color | Letter Spacing |
|---|---|---|---|---|
| Diagram title | 18px | 600 | `#1e293b` (slate-800) | -0.01em |
| Node label | 14px | 500 | `#334155` (slate-700) | 0 |
| Class/Entity name | 14px | 600 | `#1e293b` (slate-800) | 0 |
| Attribute/member | 12px | 400 | `#475569` (slate-600) | 0 |
| Edge label | 12px | 400 | `#64748b` (slate-500) | 0 |
| Subgraph title | 13px | 600 | `#475569` (slate-600) | 0.02em |
| Annotation/note | 12px | 400 | `#64748b` (slate-500) | 0 |
| Stereotype (<<...>>) | 11px | 400 | `#94a3b8` (slate-400) | 0.04em |

### Text Alignment

- **Node labels** — `text-anchor="middle"` + `dominant-baseline="central"` (centered in node)
- **Edge labels** — `text-anchor="middle"` + placed above edge midpoint, offset 6px
- **Class members** — `text-anchor="start"` + 12px left padding within the section
- **Subgraph titles** — `text-anchor="start"` + positioned at top-left with 12px inset

### Multi-line Text

For labels that exceed node width minus padding:

```xml
<text x="100" y="50" text-anchor="middle">
  <tspan x="100" dy="0">First line</tspan>
  <tspan x="100" dy="1.3em">Second line</tspan>
</text>
```

Increase node height by `line_count * (font_size * 1.3)` to accommodate.

## Node Styling

### Default Node

```xml
<rect x="10" y="10" width="120" height="44"
      rx="6" ry="6"
      fill="#f1f5f9" stroke="#94a3b8" stroke-width="2"/>
<text x="70" y="32"
      text-anchor="middle" dominant-baseline="central"
      fill="#334155" font-size="14" font-weight="500">
  Label
</text>
```

### Border Radius by Shape

| Shape | rx/ry |
|---|---|
| Rectangle (`[text]`) | 6px |
| Rounded rect (`(text)`) | 16px |
| Stadium/pill (`([text])`) | node_height / 2 |
| Diamond | N/A (polygon) |
| Circle | N/A (circle element) |

### Color Assignment Strategy

For flowcharts and general diagrams:

1. **By Mermaid class** — If `classDef` styles are defined, map them to palette colors
2. **By semantic role** — Decision nodes get amber, error paths get rose, start/end get teal/emerald
3. **By subgraph** — All nodes in a subgraph share a color family
4. **Default cycling** — Cycle through slate, sky, blue, indigo for visual variety without semantic meaning

For class/ER diagrams: use a single consistent color (blue or indigo) for all entities unless semantic grouping is evident.

For sequence diagrams: all actor boxes use the same color (sky or blue). Activation boxes use the same color at 40% opacity.

For state diagrams: states use a single color (indigo or violet). Special states (start, end, fork) use the dark structural colors.

## Edge Styling

### Default Edge

```xml
<path d="M 130 32 L 130 90 L 250 90 L 250 132"
      fill="none" stroke="#94a3b8" stroke-width="1.5"
      stroke-linejoin="round" stroke-linecap="round"/>
```

Always set `stroke-linejoin="round"` and `stroke-linecap="round"` for clean corners and endpoints.

### Edge Variations

| Style | SVG Attributes |
|---|---|
| Solid | (default) |
| Dashed | `stroke-dasharray="6 4"` |
| Dotted | `stroke-dasharray="2 3"` |
| Thick | `stroke-width="3"` |
| Back-edge (cycle) | `stroke-dasharray="6 4"` + `stroke="#b0b8c4"` (lighter) |

### Edge Label Background

Place a semi-transparent background behind edge labels for readability:

```xml
<rect x="{label_x - 4}" y="{label_y - 10}" width="{label_w + 8}" height="16"
      rx="3" fill="white" opacity="0.9"/>
<text x="{label_x + label_w/2}" y="{label_y}"
      text-anchor="middle" dominant-baseline="central"
      fill="#64748b" font-size="12">
  label text
</text>
```

## Arrowhead Markers

### Standard Arrow (filled)

```xml
<defs>
  <marker id="arrow" viewBox="0 0 10 10" refX="10" refY="5"
          markerWidth="8" markerHeight="8" orient="auto-start-reverse">
    <path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8"/>
  </marker>
</defs>
```

### Open Arrow (async)

```xml
<marker id="arrow-open" viewBox="0 0 10 10" refX="10" refY="5"
        markerWidth="8" markerHeight="8" orient="auto-start-reverse">
  <path d="M 0 1 L 10 5 L 0 9" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
</marker>
```

### Diamond (composition)

```xml
<marker id="diamond-filled" viewBox="0 0 12 8" refX="12" refY="4"
        markerWidth="10" markerHeight="8" orient="auto-start-reverse">
  <path d="M 0 4 L 6 0 L 12 4 L 6 8 z" fill="#94a3b8"/>
</marker>
```

### Diamond Hollow (aggregation)

```xml
<marker id="diamond-hollow" viewBox="0 0 12 8" refX="12" refY="4"
        markerWidth="10" markerHeight="8" orient="auto-start-reverse">
  <path d="M 0 4 L 6 0 L 12 4 L 6 8 z" fill="white" stroke="#94a3b8" stroke-width="1.5"/>
</marker>
```

### Triangle Hollow (inheritance)

```xml
<marker id="triangle-hollow" viewBox="0 0 10 10" refX="10" refY="5"
        markerWidth="10" markerHeight="10" orient="auto-start-reverse">
  <path d="M 0 0 L 10 5 L 0 10 z" fill="white" stroke="#94a3b8" stroke-width="1.5"/>
</marker>
```

### Crow's Foot (ER many)

```xml
<marker id="crowsfoot" viewBox="0 0 12 12" refX="12" refY="6"
        markerWidth="12" markerHeight="12" orient="auto-start-reverse">
  <path d="M 0 0 L 12 6 M 0 12 L 12 6 M 12 0 L 12 12"
        fill="none" stroke="#94a3b8" stroke-width="1.5"/>
</marker>
```

## Shadows and Effects

### Subtle Drop Shadow (optional)

Apply to nodes for depth. Use sparingly — only when the diagram benefits from visual hierarchy.

```xml
<defs>
  <filter id="shadow" x="-4%" y="-4%" width="108%" height="112%">
    <feDropShadow dx="0" dy="1" stdDeviation="2" flood-color="#94a3b8" flood-opacity="0.15"/>
  </filter>
</defs>
```

Apply with `filter="url(#shadow)"` on node `<rect>` or `<g>` elements.

### When to Use Shadows

- Subgraph containers — helps distinguish layers
- Key decision nodes — adds emphasis
- Floating note boxes — separates from diagram flow

### When NOT to Use Shadows

- Every node (visual noise)
- Edges or labels
- Simple diagrams with few nodes

## Accessibility

### Color Contrast

All text meets WCAG AA contrast ratios against their backgrounds:

| Text | Background | Ratio | Status |
|---|---|---|---|
| `#334155` on `#f1f5f9` | Slate node | 8.4:1 | AAA |
| `#334155` on `#dbeafe` | Blue node | 7.8:1 | AAA |
| `#334155` on `#fef3c7` | Amber node | 8.1:1 | AAA |
| `#64748b` on white | Edge label | 5.4:1 | AA |

### Semantic Markup

- Use `<title>` as first child of `<svg>` for the diagram title
- Use `role="img"` on the root `<svg>` element
- Use `aria-label` on interactive or semantically important groups

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600"
     role="img" aria-label="User authentication flow diagram"
     font-family="Inter, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif">
  <title>User Authentication Flow</title>
  ...
</svg>
```
