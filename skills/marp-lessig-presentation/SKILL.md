---
name: marp-lessig-presentation
description: >
  Create Lessig-style Marp presentations from markdown — large text, minimal
  words per slide, strong visual impact. Use when the user asks to create,
  draft, or improve a slide deck or presentation.
user-invocable: true
allowed-tools: Read, Grep, Glob, Bash(marp *), Bash(mkdir *), Bash(ls *), Bash(open *)
argument-hint: [topic-or-file]
---

# Marp Lessig-style presentation skill

You create **Lessig-style** slide decks using Marp and export them as
standalone HTML and PDF files. Lessig style means: big text, few words per
slide, high visual impact, and the speaker — not the slides — carries the
narrative.

## Prerequisites

Marp CLI must be installed (`brew install marp-cli`). Verify with
`marp --version` before proceeding. If not installed, tell the user and offer
to install it.

## Authoring workflow

1. Create (or receive) the presentation markdown file.
2. Create or reuse a CSS theme file (see theming guidelines below).
3. Export to both HTML and PDF:

```
marp --theme <theme>.css --html slides.md -o slides.html
marp --theme <theme>.css --html slides.md -o slides.pdf
```

The `--html` flag is needed when the theme uses HTML features like the overlay
pseudo-elements for background-image slides.

Open the HTML file for the user to preview: `open slides.html`

---

## Slide structure

Each slide is separated by `---`. Frontmatter goes at the top:

```markdown
---
marp: true
theme: lessig
paginate: false
---
```

`paginate: false` is the default for Lessig style — page numbers add clutter.

---

## Typography and content guidelines

These are **hard rules**, not suggestions. The point is to make it physically
impossible to create a wall-of-text slide.

### Text quantity

| Rule | Limit |
|------|-------|
| Words per slide (body text) | **≤ 15 words** |
| Sentences per slide | **1, or at most 2 short ones** |
| Bullet points | **Avoid**. If unavoidable, max 3 items, each ≤ 5 words |

### What to do instead of bullets

- Split each bullet into its own slide.
- Use a bold keyword or phrase as the entire slide.
- Use an image with a short overlay caption.

### Font sizing hierarchy

| Element | Purpose | Guideline |
|---------|---------|-----------|
| `# H1` | Title / section opener | Largest. One per slide max. |
| `## H2` | Subtitle or key phrase | Use sparingly. |
| Body `p` | The default. | One short sentence or phrase. |
| `**bold**` | The word to remember | Use for the single most important word or phrase on a slide. |
| `*italic*` | Soft emphasis / attribution | Quotes, names, asides. |

### Things to avoid

- Long titles (over 5 words).
- Sub-bullets or nested lists.
- Full sentences as bullet items.
- Paragraphs of text.
- Tables with data (use a chart image instead).
- Code blocks longer than 2 lines (use a screenshot or link).

---

## Theming guidelines

A reference CSS theme is available at
[lessig-reference.css](lessig-reference.css). You do **not** have to use it
verbatim. Adapt it or write a new theme to match the user's brand, colors, or
aesthetic preference. But **always** follow these CSS principles:

### Mandatory CSS properties for any Lessig theme

1. **Centered layout** — `display: flex; justify-content: center;
   align-items: center; text-align: center` on `section`.
2. **Large base font** — minimum `56px` for body text. This is the main
   enforcement mechanism: big fonts make verbose slides impossible.
3. **Generous padding** — at least `60px` on all sides.
4. **Zero or near-zero margins** on headings and paragraphs so flex centering
   works correctly.
5. **High contrast** — near-black on white, or white on near-black. Avoid
   mid-gray text.
6. **Accent color for `strong`** — bold text should visually pop (red, gold,
   or a saturated brand color).

### Theme registration

Every custom Marp CSS file **must** start with a `/* @theme name */` comment.
This registers it as a named theme. Inherit from `default` with
`@import 'default';` to get Marp's slide scaffolding.

### Emphasis slides: prefer `tint`, reserve `invert`

Every theme defines two emphasis classes:

| Class | Look | When to use |
|-------|------|-------------|
| `tint` | Soft tint of the accent behind the same dark text | **Default emphasis.** Use it whenever a slide should stand out. |
| `invert` | Full swap to light-on-dark | **Only when the user explicitly asks for stronger stress** (e.g. "make this slide really hit", "use inverted slides"). |

**Rule:** use `<!-- _class: tint -->` for emphasis, not `invert`. The
black/white flash of a full inversion between neighboring slides is harsh, and
it gets worse each time it repeats. Use `invert` only when the user asks for
more stress than a tint gives, or asks for inversion by name. Even then, use it
on one or two slides per deck at most.

CSS requirements:
- `.tint` changes **only the background**: a light, low-saturation tint of the
  accent color (the reference theme uses `#f8ece8`). Text and accent colors stay
  the same, so contrast stays high and diagrams/charts need no changes.
- `.invert` swaps background and foreground and may brighten the accent so it
  stays readable on dark.

---

## Image guidelines

Images are a core part of Lessig-style presentations. There are three patterns:

### 1. Split layout — half image, half text

Use the `split` or `split-reverse` class. The slide is a two-column grid:
one column is the image, the other has large text.

```markdown
<!-- _class: split -->

![](photo.jpg)

## The key insight
```

CSS requirements for split layouts:
- `display: grid; grid-template-columns: 1fr 1fr;` on the section.
- `object-fit: cover` on the image so it fills its column without distortion.
- Text column font size should be slightly smaller than full-slide text (~56px)
  since it shares space.

Use `split` when the image should be on the left, `split-reverse` for image
on the right.

### 2. Full-image background with overlay text

Use the `bg-image` class and Marp background directives:

```markdown
<!-- _class: bg-image -->
<!-- _backgroundImage: url('photo.jpg') -->
<!-- _backgroundSize: cover -->

# Bold statement
```

CSS requirements for background-image slides:
- A **semi-transparent overlay** (`::before` pseudo-element with
  `rgba(0,0,0,0.4–0.5)`) to mute the image so text is readable.
- **White text** with `text-shadow` for extra contrast.
- Bold/strong in a bright accent color (gold `#f1c40f` works well on dark
  overlays).
- A `bg-image-light` variant with a white overlay for naturally dark images
  where you want dark text.

### 3. Standalone image slide

For a full-bleed image with no text, use Marp's built-in background syntax:

```markdown
---

![bg](photo.jpg)

---
```

### Image selection guidance

When choosing or suggesting images:
- Prefer images with **negative space** (sky, walls, open areas) where text
  can sit without competing.
- Avoid busy, cluttered images unless a strong overlay is applied.
- High resolution only — the image fills the slide at 1280×720 minimum.
- If the user provides images without negative space, always apply the
  `bg-image` overlay to mute them.

---

## Diagrams (shapes & arrows)

When a slide needs to convey a **flow or a set of relations** visually — not just
a single image — use a hand-authored inline SVG diagram. These are
theme-conformant (same font, bold lines, accent, auto light/`invert`) and
deliberately minimal: small, layered, ≤ 9 nodes.

**Before building any diagram, read [diagrams.md](diagrams.md)** and follow it
exactly: the grid-and-anchor authoring method, the solid-`edge`
vs dotted-`link` conventions, the diagram hard-rules, and — required — the
**render-read-fix loop** (render the slide to PNG, read it, check it against the
acceptance checklist, fix, repeat). A diagram is not done until it passes that
checklist in the rendered image. The `svg.diagram` styling tokens already live
in `lessig-reference.css`.

If the content cannot be expressed as a mostly-layered flow of ≤ 9 nodes, don't
force it — tell the user and discuss an alternative.

---

## Charts (numerical data)

When a slide needs to make a point from **numbers** — a comparison, a trend, a
single proportion — use a hand-authored inline SVG chart. Same mechanism as
diagrams: theme-conformant (font, contrast, accent, auto light/`invert`) and
deliberately minimal. The aim is the opposite of a default plotting-tool chart:
**big, high-contrast, the strong number jumps out** — direct value labels, no
gridlines, no legend, one accent mark.

Reach for this whenever the user supplies data (or a data table) and a chart
would land harder than text — and note the rule above already says to use a
chart instead of a data table.

**Before building any chart, read [charts.md](charts.md)** and follow it exactly:
the data→pixel mapping method, the supported types (column/bar, line,
single-stat), the Lessig chart principles, the hard-rules, and — required — the
same **render-read-fix loop** as diagrams (render to PNG, read it, check the
acceptance checklist, fix, repeat). The `svg.chart` styling tokens already live
in `lessig-reference.css`.

This is **Tier 1** — the minimal chart that makes one point. If the data can't be
reduced to a handful of values (dense scatter, distributions, many series),
don't force it into hand-authored SVG — tell the user and discuss an alternative.

---

## Example slide patterns

### Title slide
```markdown
---
marp: true
theme: lessig
paginate: false
---

# Talk title
```

### Statement slide (the workhorse)
```markdown
---

This changes **everything**
```

### Emphasis (default: tint)
```markdown
---

<!-- _class: tint -->

**Think again**
```

### Strong emphasis (only when explicitly requested)
```markdown
---

<!-- _class: invert -->

**Think again**
```

### Quote
```markdown
---

> Less is more

— Mies van der Rohe
```

### Split image + text
```markdown
---

<!-- _class: split -->

![](teamwork.jpg)

## We built this **together**
```

### Background image + text
```markdown
---

<!-- _class: bg-image -->
<!-- _backgroundImage: url('skyline.jpg') -->
<!-- _backgroundSize: cover -->

The city **never sleeps**
```

---

## Export checklist

Before delivering the final output:

1. Count words per slide — flag any slide exceeding 15 words.
2. Check emphasis: every emphasized slide uses `tint`, unless the user asked
   for stronger stress. Change any unrequested `invert` to `tint`.
3. Verify the theme CSS file starts with `/* @theme name */`.
4. Export both formats:
   - `marp --theme <theme>.css --html slides.md -o slides.html`
   - `marp --theme <theme>.css --html slides.md -o slides.pdf`
5. Open the HTML for user preview.
6. If the user asks for PPTX: `marp --theme <theme>.css --html slides.md -o slides.pptx`
