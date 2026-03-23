# Layout Patterns

Detailed layout algorithms and strategies for each diagram type. These patterns produce clean, readable diagrams with efficient use of space and well-routed connections.

## Universal Layout Principles

### Grid System

All diagrams use a virtual grid for positioning. Compute grid parameters:

1. **Cell width** = max(node_width) + horizontal_gutter (default 40px)
2. **Cell height** = max(node_height) + vertical_gutter (default 50px)
3. **Origin** = (margin, margin) where margin = 30px

Nodes snap to grid cell centers. This ensures consistent spacing without manual coordinate tuning.

### Text Measurement

Approximate character widths for layout calculation (monospace-corrected for proportional fonts):

| Font Size | Avg Char Width | Use |
|---|---|---|
| 18px (title) | 10px | Diagram titles, subgraph headings |
| 14px (node) | 8px | Node labels |
| 12px (edge) | 6.5px | Edge labels, annotations |
| 11px (small) | 6px | Secondary text, attributes |

**Node text width** = char_count * avg_char_width. For multi-line labels, use the longest line. Add 48px horizontal padding (24px each side) and 28px vertical padding (14px each side).

### Rank Assignment (Layered Graphs)

For directed acyclic graphs (flowcharts, state diagrams):

1. Identify source nodes (no incoming edges)
2. Assign rank 0 to all source nodes
3. For each remaining node, rank = max(rank of predecessors) + 1
4. If cycles exist, break the cycle at the back-edge with the lowest connectivity, reverse that edge for layout, then draw it as a curved back-edge in the final SVG

### Crossing Minimization

Within each rank, order nodes to reduce edge crossings:

1. **Barycenter method** — For each node in rank r, compute the average position of its neighbors in rank r-1. Sort nodes in rank r by this value.
2. **Two-pass sweep** — Run barycenter top-to-bottom, then bottom-to-top. Repeat for 2-3 iterations. This typically resolves most crossings.
3. **Tie-breaking** — When barycenters are equal, preserve the order from the Mermaid source.

### Edge Routing

#### Orthogonal Routing

All edges use right-angle segments (no diagonal lines except for special cases like back-edges):

1. **Exit point** — Determine which side of the source node the edge exits (nearest to target)
2. **Entry point** — Determine which side of the target node the edge enters (nearest to source)
3. **Channel routing** — Route through the gutter space between grid cells:
   - Vertical segments run in the horizontal gutter between columns
   - Horizontal segments run in the vertical gutter between rows
4. **Bend minimization** — Prefer straight paths. When bends are necessary, use at most 2 bends (3 segments)

#### Multi-Edge Channels

When multiple edges share a routing channel:

- Offset parallel edges by 6px from each other
- Center the group of parallel edges within the channel
- Maximum 4 edges per channel before widening the gutter

#### Connection Points

Calculate where edges attach to nodes:

- **Rectangle/rounded rect** — Midpoint of the nearest side
- **Diamond** — Midpoint of the nearest diagonal edge
- **Circle** — Intersection point on circumference along the line to target center
- **Stadium/pill** — For horizontal sides, midpoint; for rounded ends, point on the arc

### Subgraph Layout

1. Layout nodes within the subgraph first, treating it as an independent graph
2. Compute bounding box of all contained nodes
3. Add internal padding: 20px on all sides, plus 30px top for the title
4. Treat the subgraph container as a single large node for outer layout
5. For nested subgraphs, process from innermost to outermost

## Flowchart Layout

### Top-Down (TD/TB)

The default and most common layout:

```
Rank 0:    [A]        [B]
             \        /
Rank 1:      [C]    [D]
               \   /
Rank 2:        [E]
```

- Ranks flow top to bottom
- Within each rank, center-align nodes horizontally
- The full diagram is horizontally centered
- Decision diamonds (diamond nodes) should have their "yes" branch continue downward and "no" branch exit to the right (or vice versa, following the edge labels)

### Left-Right (LR)

- Ranks flow left to right
- Within each rank, center-align nodes vertically
- Useful for process flows and pipelines

### Positioning Algorithm (Flowchart)

1. Assign ranks via longest-path
2. Run crossing minimization (barycenter, 2 passes)
3. Assign x-positions: within each rank, space nodes evenly, centered on the diagram midline
4. Assign y-positions: rank * cell_height + origin_y
5. For LR, swap x/y logic
6. Adjust for subgraphs: if subgraph spans ranks, expand containing cells

### Flowchart Edge Routing

- **Same-column forward edge** (parent directly above child) — straight vertical line
- **Cross-column forward edge** — vertical from source, horizontal through channel, vertical to target (2 bends)
- **Back edge** (cycle) — Route to the right of all nodes, curve back up with a larger arc. Use `stroke-dasharray: 6 4` and a different color to distinguish
- **Self-loop** — Small arc exiting and re-entering the same node on the right side

## Sequence Diagram Layout

Sequence diagrams have unique layout requirements — they are not graph-based but timeline-based.

### Actor Placement

1. Place actors left-to-right in declaration order
2. Actor spacing: max(160px, widest_message_label + 40px) between adjacent actors
3. Actor boxes: centered on their column x-position
4. Actor box height: 36px, width: text_width + 40px

### Lifelines

Vertical dashed lines from actor box bottom to diagram bottom:
- `stroke-dasharray: 4 4`
- Color: `#cbd5e1` (slate-300)
- x-position: center of actor column

### Message Layout

Messages are horizontal arrows between lifelines:

1. **y-position** — Each message occupies a row. Row height: 40px. First message starts 30px below actor boxes.
2. **Direction** — Arrow from sender's lifeline to receiver's lifeline
3. **Self-messages** — Arc that exits right from lifeline, loops 20px wide, returns to same lifeline one row lower
4. **Labels** — Centered above the arrow line, 12px font

### Message Types

| Mermaid | Arrow Style |
|---|---|
| `->>` | Solid, filled arrowhead |
| `-->>` | Dashed, filled arrowhead |
| `-)` | Solid, open arrowhead (async) |
| `--)` | Dashed, open arrowhead |
| `-x` | Solid, X-mark end (lost message) |
| `--x` | Dashed, X-mark end |

### Activation Boxes

- Narrow rectangles (12px wide) overlaid on lifelines
- Fill: node palette color at low opacity
- Start at the message that activates, end at the deactivate message or return
- Offset overlapping activations by 6px

### Fragments (alt, loop, opt, par)

- Draw as labeled rectangles spanning the involved lifelines
- Label in top-left corner with a small tag box (e.g., "alt", "loop")
- Internal dividers for branches use horizontal dashed lines
- 10px padding inside fragment borders

## Class Diagram Layout

### Node Structure

Each class is a three-section rectangle:

```
┌─────────────────┐
│  ClassName       │  ← title section (bold, 14px)
├─────────────────┤
│  +field: Type    │  ← attributes section (12px, monospace-like)
│  -secret: String │
├─────────────────┤
│  +method(): void │  ← methods section (12px)
│  #helper(): int  │
└─────────────────┘
```

Width: max(title_width, widest_member) + 32px padding. Each member line: 20px height.

### Layout Strategy

1. Group classes by inheritance hierarchy — parent above children
2. Within a hierarchy level, sort alphabetically or by declaration order
3. Place unrelated classes in adjacent columns
4. Minimum spacing: 160px horizontal, 80px vertical (class nodes are typically tall)

### Relationship Edges

| Mermaid | Line Style | Arrowhead |
|---|---|---|
| `<\|--` | Solid | Hollow triangle (inheritance) |
| `*--` | Solid | Filled diamond (composition) |
| `o--` | Solid | Hollow diamond (aggregation) |
| `-->` | Dashed | Open arrow (dependency) |
| `--` | Solid | None (association) |
| `..>` | Dotted | Open arrow (realization) |

Route relationship edges vertically where possible. Inheritance edges always run straight vertically from parent bottom to child top.

## State Diagram Layout

### Special Nodes

- **Start** — Filled circle, 12px radius, fill `#334155`
- **End** — Filled circle with ring, 12px inner + 3px ring gap + 2px ring stroke
- **Fork/Join** — Narrow filled rectangle (6px tall, 80px wide), fill `#334155`

### Layout Strategy

1. Start node at top (rank 0)
2. States ordered by transition flow
3. Composite states (containing sub-states) use subgraph layout with rounded rectangle container
4. End nodes at bottom
5. Self-transitions route as small loops on the right side of the state

### Transition Labels

Place transition labels centered on the edge, offset 4px above the line. For orthogonal edges, place label on the longest horizontal segment.

## ER Diagram Layout

### Entity Nodes

Each entity is a rectangle with attribute rows:

```
┌─────────────────┐
│   Customer       │  ← entity name (bold, 14px)
├─────────────────┤
│ PK id: int       │  ← attributes (12px)
│    name: string  │
│ FK order_id: int │
└─────────────────┘
```

PK/FK markers rendered in bold or with a key icon prefix.

### Layout Strategy

1. Place entities in a grid layout (not strictly hierarchical)
2. Entities with relationships should be adjacent
3. Use a force-directed-like heuristic: place the entity with the most relationships centrally, then place connected entities around it
4. Minimum spacing: 180px horizontal, 60px vertical

### Relationship Lines

Use crow's foot notation at endpoints:

| Mermaid | Meaning | End marker |
|---|---|---|
| `\|\|` | Exactly one | Single vertical bar |
| `o\|` | Zero or one | Circle + bar |
| `}o` | Zero or many | Crow's foot + circle |
| `}\|` | One or many | Crow's foot + bar |

Draw relationship labels centered on the edge. Route edges to the nearest sides of the connected entities.

## Mindmap Layout

### Radial Layout

1. Place root node at the center
2. First-level children in a circle around root, spaced evenly by angle
3. Second-level children fan out from their parent, using a narrower angle range
4. Adjust radius per level: level_1 = 160px, level_2 = 280px, level_3 = 380px

### Node Sizing by Depth

| Depth | Font Size | Padding | Border Radius |
|---|---|---|---|
| 0 (root) | 18px | 20px 32px | 24px |
| 1 | 15px | 14px 24px | 16px |
| 2 | 13px | 10px 18px | 12px |
| 3+ | 12px | 8px 14px | 8px |

### Connections

Use curved lines (`<path>` with quadratic bezier) from parent to child. Curves should bow away from the center to create an organic, tree-like appearance. Stroke width decreases with depth: 2.5px, 2px, 1.5px, 1px.

## Layout Troubleshooting

### Overlapping Nodes

If nodes overlap after initial layout:
1. Increase grid cell size by 20%
2. If a single rank is too wide, split it into two staggered sub-ranks
3. For subgraphs, expand the container and reposition outer nodes

### Long Edge Labels

If edge labels overlap nodes or other labels:
1. Shorten labels (abbreviate if possible)
2. Place label on a dedicated horizontal segment of the edge
3. Add a small white background rectangle behind the label (`<rect fill="white" opacity="0.85">`)

### Unbalanced Trees

When one branch is much deeper than others:
1. Give the deep branch more horizontal space
2. Center shallower branches to maintain visual balance
3. Consider switching to LR layout if vertical space is constrained
