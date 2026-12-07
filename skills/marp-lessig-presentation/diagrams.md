# Diagrams in Lessig-style decks

How to add a **shapes-and-arrows diagram** (a flow or a set of relations) to a
slide so it conveys *relational* information the eye reads at a glance — while
staying as minimal, bold, and theme-conformant as the rest of the deck.

Diagrams are **hand-authored inline SVG**, embedded directly in the slide
markdown. No diagramming tool, no extra dependency — Marp already renders inline
SVG because the deck is exported with `--html`. The look is governed by the
`svg.diagram` tokens in the theme CSS (see `lessig-reference.css`), so a diagram
matches the deck's font, line weight, contrast, and accent automatically. It
works unchanged on `tint` slides and flips correctly on
`<!-- _class: invert -->` slides with no extra work.

This is **Tier 1**: deliberately limited to small, layered diagrams. It is not a
general graph tool. If a diagram cannot be expressed as a mostly-layered flow of
≤ 9 nodes (cycles, organic graphs, dense many-to-many edges), do not force it —
say so and discuss an alternative with the user.

---

## Why it conforms (the mechanism)

- **`currentColor` everywhere.** Node strokes, edge strokes, and text all use
  `currentColor`, which resolves to the slide's text color. Black-on-white by
  default; on a `.invert` slide it becomes light-on-dark — same SVG, no second
  version.
- **`context-stroke` arrowheads.** The `<marker>` fill is `context-stroke`, so
  each arrowhead takes the color of the edge that references it (so it adapts to
  invert too).
- **Styling lives in the theme, not inline.** Shapes carry *classes*
  (`.node`, `.edge`, `.link`, `.accent`), not inline colors/fonts. Keep it that
  way — never hardcode a color or font on a shape, or it stops conforming.

---

## Semantic conventions

The visual style of a connector encodes its meaning — no legend needed:

| Connector | Class | Meaning |
|-----------|-------|---------|
| Solid line **with** arrowhead | `edge` | A flow step, or a parallel split/join ("then" / "both happen") |
| Dotted line, **no** arrowhead | `link` | "is one of" / "is implemented by" — inheritance-style **alternatives** |

So an either/or choice is drawn **inheritance-style**: the parent step is a node
on the flow spine, and the alternatives hang off it as separate nodes joined by
dotted `link` lines. The flow continues from the parent, not from the
alternatives.

**Accent** (red): apply `class="accent"` to the rectangle and to its text for a
node worth emphasizing — the outcome, the key stage. Use **few, only when
relevant** — often a plain set of stages needs no accent at all. This mirrors the
"one bold word" restraint of the text slides.

---

## Authoring method: grid + computed anchors

Layout is arithmetic, not eyeballing. Follow this and it comes out aligned by
construction.

1. **Work in a fixed coordinate space** via `viewBox="0 0 W H"` (e.g.
   `1600 × 760`). CSS scales the whole SVG into the slide; your numbers are
   independent of render pixels.
2. **Place nodes on a grid.** Decide layers (usually columns left→right) and
   lanes (rows). Give each layer an x and each lane a y; every node center sits
   on a grid point. This is what keeps spacing uniform.
3. **Each node** = a `<rect class="node" x y width height rx>` plus a centered
   `<text>` at the rect's center. Two-line labels = two `<text>` elements at
   `y ± ~20`. Keep a standard node size; only deviate per the rules below.
4. **Compute every edge endpoint from node geometry — never toward the center.**
   - Axis-aligned edge → start/end on the relevant side midpoint
     (`right-mid → left-mid`, etc.).
   - Diagonal edge → end where the line meets the **target rectangle's border**
     (line–rectangle intersection). The arrowhead tip must land *on* the border.
   - The single most common bug is an endpoint that overshoots into the node or
     stops short of it. Derive it; don't guess.
5. **Arrowheads:** include the standard marker once per SVG in `<defs>` (below).
   `marker-end` comes from the CSS `.edge` rule, so a flow edge is just
   `class="edge"`. The id is always `arrow` — shared across slides on purpose.

### Standard marker (paste into every diagram's `<defs>`)

```xml
<marker id="arrow" viewBox="0 0 10 10" refX="8.5" refY="5"
        markerWidth="7" markerHeight="7" orient="auto-start-reverse">
  <path d="M0,0 L10,5 L0,10 z"/>
</marker>
```

---

## The render-read-fix loop (mandatory)

You cannot ship a diagram you have not looked at. Geometry is exact, but
collisions, imbalance, and bad approach angles are only visible in the render.

1. Render the slide to an image:
   ```
   marp deck.md --theme <theme>.css --html -o /tmp/diagram-check.png
   ```
   (For a multi-slide deck use `--images png`, which writes `deck.001.png`, etc.,
   and read the one with the diagram.)
2. **Read the PNG** and check it against the checklist below.
3. Fix and re-render. Repeat until every item passes. Two or three passes is
   normal for a non-trivial diagram.

---

## Acceptance checklist

Verify the rendered image against **all** of these:

1. **Endpoints touch borders.** Every edge meets its node's border exactly — no
   gap, no overshoot into the box.
2. **Clear approach angle.** An edge meets a node either axis-aligned (straight
   horizontal/vertical) or as a clear diagonal — at least ~30° away from the
   border it meets. Avoid shallow, almost-flat arrows: a near-grazing arrow
   looks like it isn't entering the node and reads as unfinished.
3. **No edge passes through an unrelated node.** Route through the gaps between
   layers.
4. **Mostly layered, one main direction, prefer symmetry** — but it is fine to
   wrap the flow onto the next level (e.g. left-to-right, then the last node
   drops down) rather than stretch one row so wide or so long that nodes must
   shrink to stay on it. **Node readability wins over a perfectly straight
   sequence.**
5. **Few accent nodes, only when relevant** — possibly none. Never accent for
   decoration.
6. **Sufficient text margin.** Every label clears its node border on all sides
   (≈ 0.7em+). If a label crowds the border: prefer enlarging nodes across the
   whole diagram; if that looks unaesthetic, widen only the offending node(s).
7. **Uniform weight & sizing.** One stroke width for all nodes/edges; font sizes
   within a small set; node sizes uniform except deliberately-widened
   long-label nodes.
8. **Unfinished-look check:** consistent corner radii, no stray/duplicated
   shapes, dotted `link` vs solid `edge` used per their meaning.

## Diagram hard-rules (minimalism)

- **≤ 9 nodes.** Beyond that it is no longer a Lessig diagram.
- **Labels ≤ 3 words** and **≤ ~13 characters per line**; longer → wrap to two
  lines or widen the node.
- **No legends, no clusters, no nested groups, no edge-label paragraphs.** At
  most one short word on an edge, and only if essential.
- **Layered only.** No cycles or free-form graphs (that is not Tier 1).

---

## Worked example

`File → Process → Specification`, where **Process** is done by one of two
alternatives (**OCR** / **Parsing**, shown inheritance-style), then the spec is
analyzed in parallel (**Constraint Solving** + **Find Similar**) and joined into
the accented outcome **Recommendations**.

```markdown
<svg class="diagram" viewBox="0 0 1600 760" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8.5" refY="5"
            markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z"/>
    </marker>
  </defs>

  <!-- main flow (solid, arrowed) -->
  <path class="edge" d="M260,380 L320,380"/>
  <path class="edge" d="M560,380 L620,380"/>
  <path class="edge" d="M920,355 L1060,180"/>
  <path class="edge" d="M920,405 L1060,580"/>
  <path class="edge" d="M1220,130 L1280,352"/>
  <path class="edge" d="M1220,640 L1280,408"/>

  <!-- alternatives of Process (dotted, no arrow — inheritance style) -->
  <path class="link" d="M400,440 L310,580"/>
  <path class="link" d="M480,440 L570,580"/>

  <!-- spine -->
  <g><rect class="node" x="20"   y="320" width="240" height="120" rx="18"/><text x="140"  y="380" font-size="34">File</text></g>
  <g><rect class="node" x="320"  y="320" width="240" height="120" rx="18"/><text x="440"  y="380" font-size="34">Process</text></g>
  <g><rect class="node" x="620"  y="320" width="300" height="120" rx="18"/><text x="770"  y="380" font-size="32">Specification</text></g>
  <g><rect class="node accent" x="1280" y="320" width="300" height="120" rx="18"/><text class="accent" x="1430" y="380" font-size="28">Recommendations</text></g>

  <!-- top lane -->
  <g><rect class="node" x="980" y="60" width="240" height="120" rx="18"/><text x="1100" y="100" font-size="32">Constraint</text><text x="1100" y="142" font-size="32">Solving</text></g>

  <!-- lower lane -->
  <g><rect class="node" x="210" y="580" width="200" height="120" rx="18"/><text x="310"  y="640" font-size="34">OCR</text></g>
  <g><rect class="node" x="470" y="580" width="200" height="120" rx="18"/><text x="570"  y="640" font-size="34">Parsing</text></g>
  <g><rect class="node" x="980" y="580" width="240" height="120" rx="18"/><text x="1100" y="620" font-size="32">Find</text><text x="1100" y="662" font-size="32">Similar</text></g>
</svg>
```

Note in the example: long labels (`Specification`, `Recommendations`) sit in
widened 300-wide nodes for margin; short labels share the standard 240 width;
the two diagonal joins into `Recommendations` end exactly on its left border
(x=1280), symmetric about its center.
