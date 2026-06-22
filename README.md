# Lessig-style Marp presentations

A [Claude Code](https://claude.com/claude-code) skill that turns your ideas into
**Lessig-style** slide decks: big text, a few words per slide, high visual
impact — the kind where the speaker carries the story and the slides punctuate
it.

Describe your talk to Claude, and the skill drafts the slides as
[Marp](https://marp.app/) markdown, applies a Lessig-style theme, and exports a
polished **HTML** deck and a **PDF** ready to present.

## What you get

- **Lessig aesthetic out of the box** — oversized type, minimal text, full-bleed
  imagery, strong contrast.
- **On-theme diagrams** — minimal shapes-and-arrows flows that match the deck's
  font, line weight, and accent color (and adapt to dark slides), for showing a
  process or a set of relations at a glance.
- **Plain-markdown source** — your deck is a single readable `.md` file you can
  edit, diff, and version-control.
- **HTML + PDF export** — present from the browser or hand off a PDF.
- **Themeable** — start from the included reference theme or ask for your own
  colors, fonts, and layout.

## Requirements

- [Marp CLI](https://github.com/marp-team/marp-cli):
  ```sh
  brew install marp-cli
  ```

## Installation

Install via the Claude Code plugin marketplace:

```
/plugin marketplace add gwiener/marp-lessig-presentation
/plugin install marp-lessig-presentation
```

## Usage

Just ask Claude in natural language — for example:

> Make a Lessig-style deck arguing that small teams ship faster.

> Turn `notes.md` into a presentation.

> Draft a 10-slide talk on why open formats matter, then export it to PDF.

> Add a slide with a diagram of the flow: file → process → spec → recommendations.

Claude will draft the slides, apply the theme, and export the deck for you to
preview.

## License

MIT — see [LICENSE](LICENSE).
