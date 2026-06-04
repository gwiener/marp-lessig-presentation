# marp-lessig-presentation — developer notes

A Claude Code **plugin** repo that packages a single skill,
`marp-lessig-presentation`. Structured as a plugin from the start so it can be
used locally as a skill today and published to a plugin marketplace later
without restructuring.

## Repository layout

```
.
├── .claude-plugin/
│   └── plugin.json                      # plugin manifest (name, version, description, author, keywords)
├── skills/
│   └── marp-lessig-presentation/
│       ├── SKILL.md                     # the skill definition (frontmatter + instructions)
│       ├── lessig-reference.css         # reference Lessig-style Marp theme (incl. svg.diagram tokens)
│       └── diagrams.md                  # on-demand reference: inline-SVG diagram method, conventions, checklist
├── README.md                            # END-USER facing (GitHub landing page) — keep dev details out
├── CLAUDE.md                            # this file — dev/technical notes
└── .gitignore
```

The canonical skill files live here in the repo. Do **not** edit a copy under
`~/.claude/skills/` directly — develop here and link (see below).

## Local development

Develop against the live skill by symlinking the **inner** skill folder (not the
repo root) into the Claude Code skills directory:

```sh
ln -s "$PWD/skills/marp-lessig-presentation" \
      ~/.claude/skills/marp-lessig-presentation
```

Edits in the repo take effect immediately — it's the same inode. Remove the link
with `rm ~/.claude/skills/marp-lessig-presentation` (removes only the symlink,
not the repo files).

Why the inner folder and not the repo root: Claude Code expects a skill
directory containing `SKILL.md` at its top level. The repo root holds plugin
packaging (`.claude-plugin/`, `skills/`), so linking the root would not expose a
valid skill.

### Name-clash caveat

If this is ever installed as a plugin via a marketplace, Claude Code manages its
own copy under `~/.claude/plugins/...`. Don't keep the dev symlink in
`~/.claude/skills/` active at the same time under the same name, or two skills
will share one name. During development: symlink. For real installed use: drop
the symlink and let the plugin system own it.

## Conventions

- `SKILL.md` frontmatter drives discovery: `name`, `description` (include "use
  when…" triggers), `user-invocable`, `allowed-tools`, `argument-hint`.
- `allowed-tools` is least-privilege — only the Bash globs the skill actually
  needs (`marp *`, `mkdir *`, `ls *`, `open *`). Widen deliberately. Note the
  diagram render-read-fix loop needs no new tools: it renders with `marp` and
  inspects the PNG with `Read`, both already granted.
- **Progressive disclosure:** `SKILL.md` stays lean and is always loaded; deep
  references live in sibling files pulled in on demand. `diagrams.md` is loaded
  only when a deck needs a diagram (`SKILL.md` points to it). Keep detailed
  method/checklist material there, not in `SKILL.md`. The diagram *styling* lives
  in `lessig-reference.css` (`svg.diagram` tokens) — keep style in the CSS and
  method in `diagrams.md`; don't duplicate.
- Generated decks (`*.html`, `*.pdf`, `*.pptx`) are gitignored — keep the repo to
  source (skill + theme) only.
- README.md is the public GitHub landing page: user-facing only. Anything
  technical/dev-oriented belongs here in CLAUDE.md.

## Publishing as a plugin / marketplace (future)

A marketplace is a repo with `.claude-plugin/marketplace.json` listing one or
more plugins. To publish this one:

1. Add `.claude-plugin/marketplace.json` referencing this plugin (verify the
   current field schema against Claude Code plugin docs before relying on it).
2. Push to GitHub.
3. Users install with:
   ```
   /plugin marketplace add <github-owner>/<repo>
   /plugin install marp-lessig-presentation
   ```
4. Bump `version` in `.claude-plugin/plugin.json` on each release.

## Testing a change

After editing `SKILL.md` or the theme, sanity-check the export pipeline:

```sh
marp --theme skills/marp-lessig-presentation/lessig-reference.css --html <deck>.md -o /tmp/deck.html
```

Requires `marp-cli` (`brew install marp-cli`).
