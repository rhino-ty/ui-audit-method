# Changelog

All notable changes to this skill are recorded here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This skill deliberately contains no design opinions, so changes here are about
the counting method, the verification procedure, and the baseline structure —
not about what counts as good UI.

## [1.0.2] — 2026-12-07

### Fixed

- Example commands quote their `--include` glob. Unquoted, zsh aborts with
  `no matches found`, and piped into `wc -l` that prints a silent `0`.
- Pitfall 5 extracts whole class tokens. The old `bg-accent/?[0-9]*` pattern
  counted `hover:bg-accent` and `bg-accent-foreground` as opaque `bg-accent`.
- Pitfall 4 repeats its optional group (`rounded-t-lg` was cut to `rounded-t`);
  pitfall 3 allows decimal px; pitfall 2 no longer cites JSX `#region`, which
  never matched.
- The overflow script skips elements inside their own scroll/clip container or a
  fixed layer. It used to fail a correct page with a scrolling table.
- Reverting TEMP-DIAG patches no longer uses `git checkout` on files that held
  uncommitted user work.
- Korean variant: five pitfalls titled like the English file, and reference
  paths that still resolve after the swap in `lang/README.md`.

### Changed

- With no baseline, the first audit drafts one from measured candidate rows and
  the user strikes what does not apply.
- `lsof` port check for macOS and Linux next to the PowerShell one.
- Removed claims with no basis: "only two ways this goes wrong", "mixed commits
  cannot be reverted", and README's "roughly 64%".

## [1.0.1] — 2026-12-07

### Added

- `.claude-plugin/plugin.json`, so the skill installs as a Claude Code plugin from the `rhino-ty/skills` marketplace.

### Changed

- README install section lists both scopes:
  `npx skills add rhino-ty/ui-audit-method -g` (all projects) and without
  `-g` (this project only). The baseline copy command now has a line for
  each scope and creates `.claude/` first.
- `lang/README.md` Korean swap covers global and project installs and is safe
  to re-run: the English `SKILL.md` is backed up only when it has not already
  been swapped, so a second run no longer overwrites the backup with Korean.
- LICENSE copyright holder reads `Taeyeon Yoon (rhino-ty)`.

## [1.0.0] — 2026-09-01

### Added

- **Five counting pitfalls**, each derived from a measurement that was wrong in
  real use:
  - Subset filters mistaken for exhaustive counts (reported 9, actual 85).
  - Regex without word boundaries eating template syntax — Svelte template
    blocks matching as hex colors inflated 2 hits to 14.
  - Patterns scraping legitimate values — font sizes mixed with layout
    dimensions until the search was narrowed by prefix.
  - Optional-suffix forms missed without extended regex (5 kinds seen as 4).
  - Opacity and hover variants folded into an exposure count (21 became 39).
- **Render verification** (`references/RENDER-VERIFICATION.md`): overflow
  measurement across multiple viewport widths, computed-value checks for color
  classes that work through inheritance, and token readability from JS.
- **Native-bridge bypass**: how to reach the real UI in Electron/Tauri apps that
  stall on IPC in a plain browser, why a console-installed stub does not survive
  a reload, and the TEMP-DIAG convention for reverting.
- **Display-scaling screenshot trap**: capturing a window at its logical size on
  a scaled display crops the right edge and manufactures a nonexistent overflow.
  Includes deriving the scale factor from a known element inside the capture.
- **Baseline template** (`references/BASELINE-TEMPLATE.md`): metrics with a
  required rationale, a regression line, zeros declared as states to preserve,
  and verdicts recorded with evidence plus a reopen condition.
- Korean prose variant at `lang/ko/SKILL.md`.

### Notes

- The skill ships **method only**. The catalogue of what constitutes a design
  tell was deliberately excluded — it does not generalize across project types,
  and belongs in each project's baseline.

[1.0.2]: https://github.com/rhino-ty/ui-audit-method/releases/tag/v1.0.2
[1.0.1]: https://github.com/rhino-ty/ui-audit-method/releases/tag/v1.0.1
[1.0.0]: https://github.com/rhino-ty/ui-audit-method/releases/tag/v1.0.0
