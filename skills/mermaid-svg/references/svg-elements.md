# SVG Elements Reference

Copy-ready SVG snippets for all diagram elements. Replace placeholder values (in `{braces}`) with computed layout values.

## Document Boilerplate

### Standalone SVG

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 {width} {height}"
     role="img" aria-label="{diagram description}"
     font-family="Inter, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif">
  <title>{Diagram Title}</title>
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="10" refY="5"
            markerWidth="8" markerHeight="8" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8"/>
    </marker>
    <marker id="arrow-open" viewBox="0 0 10 10" refX="10" refY="5"
            markerWidth="8" markerHeight="8" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
    </marker>
  </defs>

  <!-- Edges layer (drawn first, behind nodes) -->
  <g class="edges">
  </g>

  <!-- Nodes layer -->
  <g class="nodes">
  </g>

  <!-- Labels layer (on top) -->
  <g class="labels">
  </g>
</svg>
```

## Node Shapes

### Rectangle (Mermaid: `[text]`)

```xml
<g id="{node_id}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="6" ry="6"
        fill="#f1f5f9" stroke="#94a3b8" stroke-width="2"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

### Rounded Rectangle (Mermaid: `(text)`)

```xml
<g id="{node_id}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="16" ry="16"
        fill="#dbeafe" stroke="#60a5fa" stroke-width="2"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

### Stadium / Pill (Mermaid: `([text])`)

```xml
<g id="{node_id}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="{h/2}" ry="{h/2}"
        fill="#e0f2fe" stroke="#38bdf8" stroke-width="2"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

### Diamond (Mermaid: `{text}`)

The diamond is a rotated square. Center at `(cx, cy)` with half-width `hw` and half-height `hh`:

```xml
<g id="{node_id}">
  <polygon points="{cx},{cy-hh} {cx+hw},{cy} {cx},{cy+hh} {cx-hw},{cy}"
           fill="#fef3c7" stroke="#f59e0b" stroke-width="2"/>
  <text x="{cx}" y="{cy}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

Size the diamond so the inscribed rectangle fits the text: `hw = (text_width/2 + 24) * 1.2`, `hh = (text_height/2 + 14) * 1.2`.

### Circle (Mermaid: `((text))`)

```xml
<g id="{node_id}">
  <circle cx="{cx}" cy="{cy}" r="{r}"
          fill="#ede9fe" stroke="#a78bfa" stroke-width="2"/>
  <text x="{cx}" y="{cy}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

Radius: `r = max(text_width/2 + 20, text_height/2 + 16, 28)`.

### Subroutine / Double Border (Mermaid: `[[text]]`)

```xml
<g id="{node_id}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="6" ry="6"
        fill="#e0e7ff" stroke="#818cf8" stroke-width="2"/>
  <line x1="{x+10}" y1="{y}" x2="{x+10}" y2="{y+h}"
        stroke="#818cf8" stroke-width="1.5"/>
  <line x1="{x+w-10}" y1="{y}" x2="{x+w-10}" y2="{y+h}"
        stroke="#818cf8" stroke-width="1.5"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

### Parallelogram (Mermaid: `[/text/]`)

Skew amount `s = 12`:

```xml
<g id="{node_id}">
  <polygon points="{x+s},{y} {x+w},{y} {x+w-s},{y+h} {x},{y+h}"
           fill="#ccfbf1" stroke="#2dd4bf" stroke-width="2"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

### Asymmetric / Flag (Mermaid: `>text]`)

```xml
<g id="{node_id}">
  <polygon points="{x},{y} {x+w},{y} {x+w},{y+h} {x},{y+h} {x+15},{y+h/2}"
           fill="#f1f5f9" stroke="#94a3b8" stroke-width="2"/>
  <text x="{x + w/2 + 8}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

### Cylinder / Database (Mermaid: `[(text)]`)

Ellipse radii: `ry = 8` for the curve.

```xml
<g id="{node_id}">
  <path d="M {x},{y+ry}
           A {w/2} {ry} 0 0 1 {x+w},{y+ry}
           L {x+w},{y+h-ry}
           A {w/2} {ry} 0 0 1 {x},{y+h-ry}
           Z"
        fill="#e0f2fe" stroke="#38bdf8" stroke-width="2"/>
  <ellipse cx="{x+w/2}" cy="{y+ry}" rx="{w/2}" ry="{ry}"
           fill="#e0f2fe" stroke="#38bdf8" stroke-width="2"/>
  <text x="{x + w/2}" y="{y + h/2 + ry/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

### Hexagon (Mermaid: `{{text}}`)

Indent amount `i = 16`:

```xml
<g id="{node_id}">
  <polygon points="{x+i},{y} {x+w-i},{y} {x+w},{y+h/2} {x+w-i},{y+h} {x+i},{y+h} {x},{y+h/2}"
           fill="#e0e7ff" stroke="#818cf8" stroke-width="2"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {label}
  </text>
</g>
```

## Edge Elements

### Straight Edge with Arrow

```xml
<path d="M {x1},{y1} L {x2},{y2}"
      fill="none" stroke="#94a3b8" stroke-width="1.5"
      stroke-linecap="round" marker-end="url(#arrow)"/>
```

### Orthogonal Edge (2 bends)

```xml
<path d="M {x1},{y1} L {x1},{mid_y} L {x2},{mid_y} L {x2},{y2}"
      fill="none" stroke="#94a3b8" stroke-width="1.5"
      stroke-linejoin="round" stroke-linecap="round"
      marker-end="url(#arrow)"/>
```

### Orthogonal Edge (1 bend, L-shaped)

```xml
<path d="M {x1},{y1} L {x1},{y2} L {x2},{y2}"
      fill="none" stroke="#94a3b8" stroke-width="1.5"
      stroke-linejoin="round" stroke-linecap="round"
      marker-end="url(#arrow)"/>
```

### Dashed Edge

```xml
<path d="M {x1},{y1} L {x2},{y2}"
      fill="none" stroke="#94a3b8" stroke-width="1.5"
      stroke-dasharray="6 4"
      stroke-linecap="round" marker-end="url(#arrow)"/>
```

### Thick Edge

```xml
<path d="M {x1},{y1} L {x2},{y2}"
      fill="none" stroke="#94a3b8" stroke-width="3"
      stroke-linecap="round" marker-end="url(#arrow)"/>
```

### Self-Loop Edge

Small arc from right side of node, loops right and returns:

```xml
<path d="M {x+w},{cy} C {x+w+30},{cy-20} {x+w+30},{cy+20} {x+w},{cy+6}"
      fill="none" stroke="#94a3b8" stroke-width="1.5"
      marker-end="url(#arrow)"/>
```

### Back Edge (cycle)

Curved path routing outside the main diagram:

```xml
<path d="M {x1},{y1} C {x1+60},{y1} {x2+60},{y2} {x2},{y2}"
      fill="none" stroke="#b0b8c4" stroke-width="1.5"
      stroke-dasharray="6 4"
      marker-end="url(#arrow)"/>
```

### Edge Label

```xml
<g class="edge-label">
  <rect x="{lx - pw/2}" y="{ly - 9}" width="{pw}" height="18"
        rx="3" fill="white" opacity="0.9"/>
  <text x="{lx}" y="{ly}"
        text-anchor="middle" dominant-baseline="central"
        fill="#64748b" font-size="12">
    {label text}
  </text>
</g>
```

Where `lx, ly` is the midpoint of the edge path and `pw` is label text width + 8px padding.

## Sequence Diagram Elements

### Actor Box

```xml
<g id="actor-{name}">
  <rect x="{x}" y="{y}" width="{w}" height="36"
        rx="6" ry="6"
        fill="#e0f2fe" stroke="#38bdf8" stroke-width="2"/>
  <text x="{x + w/2}" y="{y + 18}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {Actor Name}
  </text>
</g>
```

### Lifeline

```xml
<line x1="{cx}" y1="{actor_bottom}" x2="{cx}" y2="{diagram_bottom}"
      stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4 4"/>
```

### Message Arrow (solid, filled head)

```xml
<g class="message">
  <line x1="{from_cx}" y1="{msg_y}" x2="{to_cx}" y2="{msg_y}"
        stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arrow)"/>
  <text x="{(from_cx + to_cx) / 2}" y="{msg_y - 8}"
        text-anchor="middle" fill="#64748b" font-size="12">
    {message text}
  </text>
</g>
```

### Message Arrow (dashed)

Add `stroke-dasharray="6 4"` to the line element.

### Self-Message

```xml
<g class="self-message">
  <path d="M {cx},{y} L {cx+40},{y} L {cx+40},{y+30} L {cx},{y+30}"
        fill="none" stroke="#94a3b8" stroke-width="1.5"
        marker-end="url(#arrow)"/>
  <text x="{cx + 46}" y="{y + 15}"
        text-anchor="start" dominant-baseline="central"
        fill="#64748b" font-size="12">
    {message}
  </text>
</g>
```

### Activation Box

```xml
<rect x="{cx - 6}" y="{activate_y}" width="12" height="{duration_h}"
      fill="#e0f2fe" stroke="#38bdf8" stroke-width="1.5" opacity="0.6"/>
```

### Fragment (alt, loop, opt)

```xml
<g class="fragment">
  <rect x="{fx}" y="{fy}" width="{fw}" height="{fh}"
        fill="none" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="6 4" rx="4"/>
  <!-- Label tag -->
  <rect x="{fx}" y="{fy}" width="{tag_w}" height="22"
        fill="#f1f5f9" stroke="#94a3b8" stroke-width="1.5" rx="4"/>
  <text x="{fx + 8}" y="{fy + 12}"
        text-anchor="start" dominant-baseline="central"
        fill="#475569" font-size="12" font-weight="600">
    {alt|loop|opt}
  </text>
  <!-- Condition text -->
  <text x="{fx + tag_w + 8}" y="{fy + 12}"
        text-anchor="start" dominant-baseline="central"
        fill="#64748b" font-size="11">
    [{condition}]
  </text>
  <!-- Branch divider (for alt) -->
  <line x1="{fx}" y1="{divider_y}" x2="{fx + fw}" y2="{divider_y}"
        stroke="#94a3b8" stroke-width="1" stroke-dasharray="4 3"/>
  <text x="{fx + 8}" y="{divider_y + 14}"
        text-anchor="start" fill="#64748b" font-size="11">
    [{else condition}]
  </text>
</g>
```

### Note Box

```xml
<g class="note">
  <rect x="{nx}" y="{ny}" width="{nw}" height="{nh}"
        fill="#fef3c7" stroke="#f59e0b" stroke-width="1.5" rx="4"/>
  <text x="{nx + nw/2}" y="{ny + nh/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="12">
    {note text}
  </text>
</g>
```

## Class Diagram Elements

### Class Node

```xml
<g id="class-{name}">
  <!-- Outer rectangle -->
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="6" ry="6"
        fill="#dbeafe" stroke="#60a5fa" stroke-width="2"/>
  <!-- Class name section -->
  <text x="{x + w/2}" y="{y + 22}"
        text-anchor="middle" dominant-baseline="central"
        fill="#1e293b" font-size="14" font-weight="600">
    {ClassName}
  </text>
  <!-- Stereotype (if any) -->
  <text x="{x + w/2}" y="{y + 10}"
        text-anchor="middle" dominant-baseline="central"
        fill="#94a3b8" font-size="11" letter-spacing="0.04em">
    &lt;&lt;interface&gt;&gt;
  </text>
  <!-- Divider 1 -->
  <line x1="{x}" y1="{y + title_h}" x2="{x + w}" y2="{y + title_h}"
        stroke="#60a5fa" stroke-width="1"/>
  <!-- Attributes -->
  <text x="{x + 12}" y="{y + title_h + 18}" fill="#475569" font-size="12">
    <tspan x="{x + 12}" dy="0">+name: string</tspan>
    <tspan x="{x + 12}" dy="1.4em">-id: number</tspan>
  </text>
  <!-- Divider 2 -->
  <line x1="{x}" y1="{y + title_h + attrs_h}" x2="{x + w}" y2="{y + title_h + attrs_h}"
        stroke="#60a5fa" stroke-width="1"/>
  <!-- Methods -->
  <text x="{x + 12}" y="{y + title_h + attrs_h + 18}" fill="#475569" font-size="12">
    <tspan x="{x + 12}" dy="0">+getName(): string</tspan>
    <tspan x="{x + 12}" dy="1.4em">#validate(): boolean</tspan>
  </text>
</g>
```

### Visibility Prefixes

| Prefix | Meaning | Display |
|---|---|---|
| `+` | Public | As-is |
| `-` | Private | As-is |
| `#` | Protected | As-is |
| `~` | Package | As-is |

### Relationship Markers

Define in `<defs>`:

```xml
<!-- Inheritance (hollow triangle) -->
<marker id="inherit" viewBox="0 0 10 10" refX="10" refY="5"
        markerWidth="10" markerHeight="10" orient="auto-start-reverse">
  <path d="M 0 0 L 10 5 L 0 10 z" fill="white" stroke="#94a3b8" stroke-width="1.5"/>
</marker>

<!-- Composition (filled diamond) -->
<marker id="composition" viewBox="0 0 12 8" refX="0" refY="4"
        markerWidth="10" markerHeight="8" orient="auto-start-reverse">
  <path d="M 0 4 L 6 0 L 12 4 L 6 8 z" fill="#94a3b8"/>
</marker>

<!-- Aggregation (hollow diamond) -->
<marker id="aggregation" viewBox="0 0 12 8" refX="0" refY="4"
        markerWidth="10" markerHeight="8" orient="auto-start-reverse">
  <path d="M 0 4 L 6 0 L 12 4 L 6 8 z" fill="white" stroke="#94a3b8" stroke-width="1.5"/>
</marker>
```

## ER Diagram Elements

### Entity Node

```xml
<g id="entity-{name}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="6" ry="6"
        fill="#e0e7ff" stroke="#818cf8" stroke-width="2"/>
  <!-- Entity name -->
  <text x="{x + w/2}" y="{y + 20}"
        text-anchor="middle" dominant-baseline="central"
        fill="#1e293b" font-size="14" font-weight="600">
    {EntityName}
  </text>
  <!-- Divider -->
  <line x1="{x}" y1="{y + 34}" x2="{x + w}" y2="{y + 34}"
        stroke="#818cf8" stroke-width="1"/>
  <!-- Attributes -->
  <text x="{x + 12}" y="{y + 52}" fill="#475569" font-size="12">
    <tspan x="{x + 12}" dy="0" font-weight="600">PK</tspan>
    <tspan dx="4">id: int</tspan>
    <tspan x="{x + 12}" dy="1.4em">   name: string</tspan>
    <tspan x="{x + 12}" dy="1.4em" font-weight="600">FK</tspan>
    <tspan dx="4">order_id: int</tspan>
  </text>
</g>
```

### Crow's Foot Markers

```xml
<!-- One (single bar) -->
<marker id="er-one" viewBox="0 0 10 12" refX="10" refY="6"
        markerWidth="10" markerHeight="12" orient="auto-start-reverse">
  <line x1="10" y1="0" x2="10" y2="12" stroke="#94a3b8" stroke-width="2"/>
</marker>

<!-- Many (crow's foot) -->
<marker id="er-many" viewBox="0 0 14 12" refX="14" refY="6"
        markerWidth="14" markerHeight="12" orient="auto-start-reverse">
  <path d="M 0 0 L 14 6 M 0 12 L 14 6 M 14 0 L 14 12"
        fill="none" stroke="#94a3b8" stroke-width="1.5"/>
</marker>

<!-- Zero (circle) -->
<marker id="er-zero" viewBox="0 0 10 12" refX="0" refY="6"
        markerWidth="10" markerHeight="12" orient="auto-start-reverse">
  <circle cx="5" cy="6" r="4" fill="white" stroke="#94a3b8" stroke-width="1.5"/>
</marker>
```

Combine markers for ER relationships: e.g., `marker-start="url(#er-one)"` + `marker-end="url(#er-many)"`.

### ER Relationship Label

```xml
<text x="{mid_x}" y="{mid_y - 8}"
      text-anchor="middle" fill="#64748b" font-size="11" font-style="italic">
  {relationship verb}
</text>
```

## State Diagram Elements

### State Node

```xml
<g id="state-{name}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="12" ry="12"
        fill="#ede9fe" stroke="#a78bfa" stroke-width="2"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="14" font-weight="500">
    {State Name}
  </text>
</g>
```

### Start State

```xml
<circle cx="{cx}" cy="{cy}" r="10" fill="#334155"/>
```

### End State

```xml
<g id="state-end">
  <circle cx="{cx}" cy="{cy}" r="12" fill="#334155"/>
  <circle cx="{cx}" cy="{cy}" r="16" fill="none" stroke="#334155" stroke-width="2.5"/>
</g>
```

### Fork / Join Bar

```xml
<rect x="{x}" y="{y}" width="80" height="6" rx="3" fill="#334155"/>
```

### Composite State

```xml
<g id="state-{name}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="12" ry="12"
        fill="#f8fafc" stroke="#a78bfa" stroke-width="2" stroke-dasharray="6 4"/>
  <text x="{x + 14}" y="{y + 18}"
        text-anchor="start" fill="#475569" font-size="13" font-weight="600">
    {Composite State Name}
  </text>
  <line x1="{x}" y1="{y + 30}" x2="{x + w}" y2="{y + 30}"
        stroke="#a78bfa" stroke-width="1" stroke-dasharray="4 3"/>
  <!-- Child states rendered inside -->
</g>
```

## Subgraph / Container

```xml
<g class="subgraph" id="subgraph-{id}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="8" ry="8"
        fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="6 4"/>
  <text x="{x + 12}" y="{y + 18}"
        text-anchor="start" fill="#475569"
        font-size="13" font-weight="600" letter-spacing="0.02em">
    {Subgraph Title}
  </text>
</g>
```

## Mindmap Elements

### Root Node

```xml
<g id="mm-root">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="24" ry="24"
        fill="#dbeafe" stroke="#60a5fa" stroke-width="2.5"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#1e293b" font-size="18" font-weight="600">
    {Root Topic}
  </text>
</g>
```

### Level 1 Node

```xml
<g id="mm-{id}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="16" ry="16"
        fill="#e0e7ff" stroke="#818cf8" stroke-width="2"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="15" font-weight="500">
    {Topic}
  </text>
</g>
```

### Level 2+ Node

```xml
<g id="mm-{id}">
  <rect x="{x}" y="{y}" width="{w}" height="{h}"
        rx="12" ry="12"
        fill="#f1f5f9" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="{x + w/2}" y="{y + h/2}"
        text-anchor="middle" dominant-baseline="central"
        fill="#334155" font-size="13" font-weight="400">
    {Topic}
  </text>
</g>
```

### Mindmap Branch Connection

Curved bezier from parent to child:

```xml
<path d="M {parent_cx},{parent_cy} Q {ctrl_x},{ctrl_y} {child_cx},{child_cy}"
      fill="none" stroke="#94a3b8" stroke-width="{width_by_depth}"
      stroke-linecap="round"/>
```

Control point: offset perpendicular to the parent-child line, bowing away from center.

## Utility Elements

### Background Rectangle (for text readability)

```xml
<rect x="{tx - 4}" y="{ty - 10}" width="{tw + 8}" height="18"
      rx="3" fill="white" opacity="0.9"/>
```

### Diagram Title

```xml
<text x="{diagram_center_x}" y="24"
      text-anchor="middle" fill="#1e293b"
      font-size="18" font-weight="600" letter-spacing="-0.01em">
  {Diagram Title}
</text>
```

### Drop Shadow Filter

```xml
<filter id="shadow" x="-4%" y="-4%" width="108%" height="112%">
  <feDropShadow dx="0" dy="1" stdDeviation="2"
                flood-color="#94a3b8" flood-opacity="0.15"/>
</filter>
```
