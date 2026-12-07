# ui-audit-method

> Claude Code skill: audit a UI codebase by measurement, not impression — five counting pitfalls that produce wrong numbers, render-time verification, the display-scaling screenshot trap, and a baseline file that keeps verdicts from being re-litigated.

[![Made with](https://img.shields.io/badge/Made%20with-Claude%20Skills-blueviolet)](https://docs.claude.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Scope](https://img.shields.io/badge/scope-method%20only-blue)](SKILL.md)

---

This skill does not tell an agent what good UI looks like. It tells it how to
**measure**, how to **verify** the measurement, and how to **record** verdicts
so the same argument does not resurface every audit.

The taste half — what counts as a problem — is deliberately absent. A pattern
that is wrong in a fixed-size desktop app is correct on a landing page. That
decision belongs in the project's own baseline file, not in a shared skill.

## Why the split

Most design-audit skills bundle two unrelated things: a method for measuring a
codebase, and an opinion about what is ugly. The opinion does not travel — it is
wrong somewhere else by construction. The method does.

So this repo ships the method only. It is roughly 64% of what a full audit skill
contains, and it is the part that survives being handed to someone else.

## Install

```bash
npx skills add rhino-ty/ui-audit-method -g   # all projects (~/.claude/skills)
npx skills add rhino-ty/ui-audit-method      # this project only (.claude/skills)
```

Or as a Claude Code plugin, from the [rhino-ty/skills](https://github.com/rhino-ty/skills) marketplace:

```
/plugin marketplace add rhino-ty/skills
/plugin install ui-audit-method@rhino-ty
```

Then create the baseline in whatever project you want audited — the skill is
half a tool without it. From that project's root:

```bash
mkdir -p .claude
cp ~/.claude/skills/ui-audit-method/references/BASELINE-TEMPLATE.md .claude/ui-baseline.md   # -g install
# cp .claude/skills/ui-audit-method/references/BASELINE-TEMPLATE.md .claude/ui-baseline.md   # project install: use this line instead
```

Fill in what your project counts and **why each metric matters there**. If you
cannot write the reason, drop the metric.

## Usage from Claude Code

```
UI 감사해줘
audit this UI
이 레이아웃 뭔가 잘려 보이는데 확인해줘
does the success color actually apply to those icons?
```

## What is in it

### Five counting pitfalls

Every one produced a wrong number in real use.

| Pitfall | Result |
|---|---|
| Counting a subset, believing it is the whole | reported 9, actual 85 |
| Regex eating template syntax | 2 real, 14 reported |
| Scraping legitimate values | 7 font sizes + 4 layout dimensions mixed |
| Missing the bare form | 5 kinds seen as 4 |
| Summing opacity and hover variants | 21 became 39 |

### Render verification

Measuring actual widths, overflow at multiple viewports, and **computed** color
values rather than class lists. Includes how to bypass the data layer in apps
built on a native bridge (Electron, Tauri) that cannot boot in a plain browser —
and why installing a stub from the console does not survive the reload.

### The screenshot trap

On a display scaled above 100%, capturing a window at its logical size crops the
right edge and manufactures an overflow bug that does not exist. This repo
documents how to derive the scale factor from the capture itself and correct for
it.

> When a screenshot and a measurement disagree, believe the measurement.

### The baseline

Metrics with a stated reason, a regression line, and verdicts recorded with
evidence and a reopen condition. Zeros are declared as states to preserve, so
the next audit does not propose adding a gradient to a codebase that
deliberately has none.

## Layout

```
ui-audit-method/
├── SKILL.md                            # the method (English)
├── references/
│   ├── RENDER-VERIFICATION.md          # browser-side verification
│   └── BASELINE-TEMPLATE.md            # per-project fill-in
├── lang/
│   ├── README.md                       # variant policy
│   └── ko/SKILL.md                     # Korean prose
├── CHANGELOG.md
└── LICENSE
```

Version history is in [CHANGELOG.md](CHANGELOG.md).

## Why this exists

An agent asked to review a UI without this either:

1. **Reports impressions** — which cannot be acted on or regression-tested.
2. **Measures naively**, gets the number wrong, then argues from it confidently.
3. **Re-litigates settled decisions** every session because nothing recorded
   that they were settled.

The method makes a fourth option cheap: count correctly, verify what you
counted, write down what you decided.

## License

MIT — see [LICENSE](LICENSE).

## Related skills

- [apca-contrast-skill](https://github.com/rhino-ty/apca-contrast-skill) — APCA-W3 perceptual contrast measurement for design tokens; the companion when a baseline metric is about readability
- [principled-git-commit](https://github.com/rhino-ty/principled-git-commit) — Conventional Commits workflow; pairs with the one-category-per-commit rule here
- [web-project-plan](https://github.com/rhino-ty/web-project-plan) — structured interview to scaffold new app projects

See [cc-system](https://github.com/rhino-ty/cc-system) for the full collection.
