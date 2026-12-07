# Charts in Lessig-style decks

How to turn **numerical data** into a chart that makes its point in one glance —
big, high-contrast, with the strong number jumping out — instead of a small,
gridline-choked, legend-hunting plot.

Charts are **hand-authored inline SVG**, embedded directly in the slide markdown
— the same method as diagrams, and for the same reasons. No plotting tool, no
Python, no extra dependency: Marp already renders inline SVG because the deck is
exported with `--html`. The look is governed by the `svg.chart` tokens in the
theme CSS (see `lessig-reference.css`), so a chart matches the deck's font,
contrast, and accent automatically. It works unchanged on `tint` slides and
flips correctly on `<!-- _class: invert -->` slides with no second version.

This is **Tier 1**: deliberately limited to the *minimal chart that makes one
point*. It is not a general plotting library. A Lessig chart is never a dense
50-point scatter — that is the thing this skill exists to prevent. If the data
genuinely cannot be reduced to a handful of values (distributions, scatter, many
series), do not force it into hand-authored SVG — say so and discuss an
alternative with the user.

---

## Why it conforms (the mechanism)

- **`currentColor` everywhere.** Bars, lines, points, and labels resolve to the
  slide's text color — black-on-white by default, light-on-dark on a `.invert`
  slide. Same SVG, no second render.
- **One accent, in the theme red.** The single bar / point / series that *is*
  the point carries `class="... accent"`; everything else stays neutral. This is
  the chart version of the "one bold word" rule.
- **Styling lives in the theme, not inline.** Marks carry *classes* (`.bar`,
  `.line`, `.point`, `.value`, `.label`, `.accent`), never inline colors or
  fonts. The one exception is **text positioning** (`text-anchor`,
  `dominant-baseline`): it varies by chart type, so it lives in the markup as
  presentation attributes — CSS deliberately does not set it (a CSS rule would
  override the attribute).

---

## The Lessig chart principles (this is the "outstanding" part)

The default output of every plotting tool is the opposite of what we want. These
principles — Tufte's data-ink ratio, applied to a slide read from the back of a
room — are what make the result land:

1. **Direct labels, not scales.** Print each value *on or above its mark*. No
   y-axis ticks, no gridlines, no legend — nothing to hunt for. At most one
   baseline.
2. **One accent element.** Colour only the bar/point/series that carries the
   message. Often the whole chart is neutral except one red mark. Sometimes
   *none* (when the trend itself is the point — then accent the whole line).
3. **Reduce the data.** Show the few numbers that make the case. Aggregate the
   long tail into "Other". If you are tempted by a 12-bar chart, you are telling
   two stories — split the slide.
4. **Sort so the shape carries the message** — descending by value — unless the
   order is inherently meaningful (time → chronological).
5. **Clean numbers, units once.** Round (`78%`, not `77.6%`). State the unit in
   the title or a single label, not on every mark.
6. **Big.** Value labels at deck scale (≈ 36–48px in the 1600-wide viewBox),
   thick lines, fat bars. Readable from the back row.

---

## Authoring method: grid + value→pixel mapping

Layout is arithmetic, not eyeballing — same discipline as diagrams.

1. **Work in a fixed coordinate space** via `viewBox="0 0 1600 760"` (a single
   stat can be shorter, e.g. `0 0 1600 420`). CSS scales the whole SVG into the
   slide; your numbers are render-independent.
2. **Define the plot box.** Pick `leftX`, `rightX`, a `baselineY`, and a `topY`,
   leaving room *below* the baseline for category labels and *above* the tallest
   mark for its value label. A good start: `leftX=160`, `rightX=1440`,
   `baselineY=600`, `topY=120` → `plotHeight = 480`.
3. **Pick `maxVal`** = a clean round number at or just above your largest datum
   (e.g. data peaks at 78 → `maxVal = 80`). Every height scales against it.
4. **Map value → pixels** (the one formula that matters):
   - bar/point height `h = (v / maxVal) * plotHeight`
   - a mark's top edge `y = baselineY - h`
   Derive every coordinate from this — never eyeball a bar height.
5. **Render-read-fix** (below) until it passes the checklist.

### Column chart geometry

Spread N bars evenly: `slot = (rightX - leftX) / N`; bar `i` sits in slot `i`,
centered, with a fixed `barWidth < slot`:
`x_i = leftX + i*slot + (slot - barWidth)/2`, center `= x_i + barWidth/2`.
The bar rect is `x=x_i y=(baselineY - h) width=barWidth height=h`. Put the value
label centered above the bar (`y = top - 20`, `text-anchor="middle"`) and the
category label centered below the baseline (`y = baselineY + 60`).

### Horizontal bar geometry

Use when category names are long or you are ranking. Bars grow rightward from a
left margin; map value → *width* instead of height. Put the category label at the
left (inside or before the bar) and the value at the bar's right end
(`text-anchor="start"`, a small gap past the end). Stack bars down the slide at a
uniform pitch.

### Line geometry

Space points evenly across the plot width: `x_i = leftX + i*(plotWidth/(N-1))`,
`y_i = baselineY - (v_i/maxVal)*plotHeight`. Draw one `<path class="line">` with
`d="M x0,y0 L x1,y1 …"`. Add a `<circle class="point">` at each vertex. Label the
**endpoint** (and optionally the start) directly — not every point. Accent the
final point, or the whole line if the trend is the message.

### Single-stat / proportion

For "**73%** of users …": a giant `.value accent` number, a muted full-width
`.track` rect, and a `.fill` rect whose width is `pct% of trackWidth`, plus one
short `.label`. No axis at all.

---

## The render-read-fix loop (mandatory)

You cannot ship a chart you have not looked at. The geometry is exact, but label
collisions, an accent that doesn't pop, and bars that look wrong against each
other are only visible in the render.

1. Render the slide to an image:
   ```
   marp deck.md --theme <theme>.css --html -o /tmp/chart-check.png
   ```
   (For a multi-slide deck use `--images png`, which writes `deck.001.png`, etc.,
   and read the one with the chart.)
2. **Read the PNG** and check it against the checklist below.
3. Fix and re-render. Repeat until every item passes.

---

## Acceptance checklist

Verify the rendered image against **all** of these:

1. **Every mark is directly labelled.** No reliance on a y-axis scale; no legend.
2. **Heights/lengths are proportional.** The biggest datum is visibly the
   biggest mark; a zero-ish value is a sliver, not a stub floating off-baseline.
3. **Bars sit exactly on the baseline.** No gap, no overshoot below it.
4. **One accent element, max** — and it is the point of the slide. Never accent
   for decoration. If the red doesn't pop, mute the neutral marks (drop their
   opacity) rather than adding more colour.
5. **No chart junk.** No gridlines, no tick scale, no legend; at most one
   baseline.
6. **No label collisions.** Value vs category vs neighbour all clear — including
   the value label on a *short* bar (move it just above, never overlapping the
   category label).
7. **Uniform geometry.** Equal bar widths and gaps; consistent font sizes; one
   line weight.
8. **Readable from the back.** Value labels at deck scale, not plot scale.
9. **Ordered to tell the story** — sorted by value, or chronological for a
   time series.

## Chart hard-rules (minimalism)

- **≤ 7 bars / categories.** Beyond that, aggregate the tail into "Other" or
  split the slide.
- **≤ 2 line series.** More than two lines needs a legend, which is banned.
- **No pie or donut charts** (Tier 1) — angles are hard to compare; they bury the
  strong point. Use bars, or a single-stat proportion.
- **No dual axes, no stacked+grouped combos, no 3-D, no axis tick scales.**
- **Labels ≤ ~2 words.** Long category names → horizontal bars, never rotated
  text.

---

## Worked example — column chart

Five months; **Apr** is the standout and the only accented bar. Plot box
`leftX=160, rightX=1440, baselineY=600, topY=120` (`plotHeight=480`),
`maxVal=80`, `slot=256`, `barWidth=160`. Heights: `h = (v/80)*480`.

```markdown
<svg class="chart" viewBox="0 0 1600 760" xmlns="http://www.w3.org/2000/svg">
  <!-- baseline -->
  <line class="axis" x1="160" y1="600" x2="1440" y2="600"/>

  <!-- bars (centers 288,544,800,1056,1312; top y = 600 - h) -->
  <rect class="bar"        x="208"  y="420" width="160" height="180"/>
  <rect class="bar"        x="464"  y="330" width="160" height="270"/>
  <rect class="bar"        x="720"  y="288" width="160" height="312"/>
  <rect class="bar accent" x="976"  y="132" width="160" height="468"/>
  <rect class="bar"        x="1232" y="360" width="160" height="240"/>

  <!-- value labels (centered above each bar, y = top - 20) -->
  <text class="value"        x="288"  y="400" font-size="40" text-anchor="middle">30</text>
  <text class="value"        x="544"  y="310" font-size="40" text-anchor="middle">45</text>
  <text class="value"        x="800"  y="268" font-size="40" text-anchor="middle">52</text>
  <text class="value accent" x="1056" y="112" font-size="40" text-anchor="middle">78</text>
  <text class="value"        x="1312" y="340" font-size="40" text-anchor="middle">40</text>

  <!-- category labels (centered below the baseline) -->
  <text class="label" x="288"  y="660" font-size="34" text-anchor="middle">Jan</text>
  <text class="label" x="544"  y="660" font-size="34" text-anchor="middle">Feb</text>
  <text class="label" x="800"  y="660" font-size="34" text-anchor="middle">Mar</text>
  <text class="label" x="1056" y="660" font-size="34" text-anchor="middle">Apr</text>
  <text class="label" x="1312" y="660" font-size="34" text-anchor="middle">May</text>
</svg>
```

## Worked example — line (rising trend)

Six points, the trend itself is the message, so the **whole line** and its
**endpoint** are accented. `leftX=160, rightX=1440` (spacing `256`),
`baselineY=600, plotHeight=480, maxVal=100`; `y = 600 - (v/100)*480`.

```markdown
<svg class="chart" viewBox="0 0 1600 760" xmlns="http://www.w3.org/2000/svg">
  <line class="axis" x1="120" y1="600" x2="1480" y2="600"/>

  <path class="line accent" d="M160,504 L416,466 L672,432 L928,398 L1184,312 L1440,178"/>

  <circle class="point"        cx="160"  cy="504" r="9"/>
  <circle class="point"        cx="416"  cy="466" r="9"/>
  <circle class="point"        cx="672"  cy="432" r="9"/>
  <circle class="point"        cx="928"  cy="398" r="9"/>
  <circle class="point"        cx="1184" cy="312" r="9"/>
  <circle class="point accent" cx="1440" cy="178" r="14"/>

  <text class="value accent" x="1440" y="138" font-size="44" text-anchor="end">88%</text>
  <text class="label" x="160"  y="660" font-size="34" text-anchor="middle">2019</text>
  <text class="label" x="1440" y="660" font-size="34" text-anchor="end">2024</text>
</svg>
```

## Worked example — single stat

```markdown
<svg class="chart" viewBox="0 0 1600 420" xmlns="http://www.w3.org/2000/svg">
  <text class="value accent" x="40" y="170" font-size="220" text-anchor="start">73%</text>
  <rect class="track" x="40" y="290" width="1520" height="48" rx="24"/>
  <rect class="fill"  x="40" y="290" width="1110" height="48" rx="24"/>
  <text class="label" x="40" y="395" font-size="40" text-anchor="start">of users finished onboarding</text>
</svg>
```

`fill` width = 73% of the 1520-wide track ≈ 1110.
