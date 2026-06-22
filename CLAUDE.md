# marp-lessig-presentation — developer notes

A Claude Code **plugin** repo that packages a single skill,
`marp-lessig-presentation`. Structured as a plugin from the start so it can be
used locally as a skill today and published to a plugin marketplace later
without restructuring.

## Repository layout

```
.
├── .claude-plugin/
│   ├── plugin.json                      # plugin manifest (name, version, description, author, keywords)
│   └── marketplace.json                 # marketplace catalog (source, sha pin, category, homepage)
├── skills/
│   └── marp-lessig-presentation/
│       ├── SKILL.md                     # the skill definition (frontmatter + instructions)
│       ├── lessig-reference.css         # reference Lessig-style Marp theme (incl. svg.diagram + svg.chart tokens)
│       ├── diagrams.md                  # on-demand reference: inline-SVG diagram method, conventions, checklist
│       └── charts.md                    # on-demand reference: inline-SVG data-chart method (Tier 1), conventions, checklist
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
  references live in sibling files pulled in on demand. `diagrams.md` and
  `charts.md` are each loaded only when a deck needs that capability (`SKILL.md`
  points to them). Keep detailed method/checklist material there, not in
  `SKILL.md`. The *styling* lives in `lessig-reference.css` (`svg.diagram` /
  `svg.chart` tokens) — keep style in the CSS and method in the `.md`; don't
  duplicate. Note one deliberate split for charts: text positioning
  (`text-anchor`/`dominant-baseline`) stays in the chart *markup*, not the CSS,
  because a CSS rule would override the per-element presentation attribute and
  chart text alignment genuinely varies by type.
- Generated decks (`*.html`, `*.pdf`, `*.pptx`) are gitignored — keep the repo to
  source (skill + theme) only.
- README.md is the public GitHub landing page: user-facing only. Anything
  technical/dev-oriented belongs here in CLAUDE.md.

## Publishing as a plugin / marketplace

Both `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` are in
place. Users install from GitHub with:

```
/plugin marketplace add gwiener/marp-lessig-presentation
/plugin install marp-lessig-presentation
```

### Releasing a new version

When a full feature is complete and ready to ship:

1. Bump `version` in `.claude-plugin/plugin.json` (semver — e.g. `0.2.0`).
2. Commit and push the changes.
3. Tag the release commit:
   ```sh
   git tag v<version>
   git push origin v<version>
   ```
4. Update `.claude-plugin/marketplace.json`:
   - Set `source.ref` to the new tag (e.g. `"v0.2.0"`).
   - Set `source.sha` to the exact commit SHA of that tag:
     ```sh
     git rev-parse v<version>
     ```
5. Commit and push the updated `marketplace.json`.

The `sha` pin is what gives users reproducible installs — keep it in sync with
`ref` on every release. Never update only one of the two.

## Testing a change

After editing `SKILL.md` or the theme, sanity-check the export pipeline:

```sh
marp --theme skills/marp-lessig-presentation/lessig-reference.css --html <deck>.md -o /tmp/deck.html
```

Requires `marp-cli` (`brew install marp-cli`).
