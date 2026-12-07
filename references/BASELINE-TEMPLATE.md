# Baseline Template

Copy to `<project>/.claude/ui-baseline.md` and fill it in. Replace every `<>`
with a real value. **Do not guess — measure.**

This file decides what counts as a problem. The skill only knows how to count.

---

```markdown
# UI Baseline

## What this app is

| Field | Value |
|---|---|
| Kind | <web / desktop / mobile webview> |
| Viewport | <fixed 1200x800 / fluid 320-1920> |
| Minimum width | <900 / none> |
| Themes | <dark only / light only / toggle> |
| UI extensions | <.svelte / .tsx / .vue> |
| Styling | <Tailwind v4 / CSS Modules / styled-components> |

<If this is not a web page, say so here — no hero section, no scroll narrative,
breakpoints are meaningless. It stops the wrong advice from leaking in.>

## Do not touch

- <palette tokens — where they live and why they are fixed>
- <framework idioms — e.g. keep the current syntax, do not revert to legacy>
- <whatever the project's rules file already settled>
- No behavior changes. This is an appearance audit.

## Metrics — what this project decided to count

**This is the heart of the file.** What counts as a problem differs per project.
The rows below are common candidates; delete what does not apply and add what
does.

Write one line on **why it is a problem here**. If you cannot state the reason,
the metric does not belong.

| Metric | Command | Why it matters here | <audit date> | Now |
|---|---|---|---|---|
| <radius kinds> | `grep -rhoE "rounded(-[a-z0-9]+)*" ... \| sort -u \| wc -l` | <same tier differs per file, reads as improvised> | <5> | <3> |
| <`transition-all`> | `grep -rn "transition-all" ...` | <drags layout properties, drops frames> | <12> | <0> |
| <hardcoded colors> | `grep -rn "#[0-9a-fA-F]\{3,8\}\b" ...` | <drifts from tokens> | <2> | <0> |
| <arbitrary font sizes> | `grep -rn "text-\[[0-9.]*px\]" ...` | <off-scale values scatter> | <7> | <0> |

**The "Now" column is the regression line.** Anything moving backward from it is
a regression.

### Must stay at zero

<List metrics currently at zero. A zero is not a blank — it is a state to
preserve. Without this section the next audit proposes "how about adding one?".>

- <gradients: 0 — does not fit this app's tone>
- <hover:scale: 0 — excessive for a desktop app>

## Verdicts

Settled items. **Do not reopen without evidence.**

| Item | Measured | Verdict | Reopen when |
|---|---:|---|---|
| <accent usage> | <77> | <not a problem> | <opaque bg-accent exceeds 21> |

### Why <item> is not a problem

<Numeric evidence. e.g. 77 total, but 27 are hover-only, so resting exposure is
50. Counting the total alone gives the wrong answer.>

## Skills not used in this project

<Neighbours that trigger on similar wording, and the boundary between them.>
```

---

## Common mistakes filling this in

**No "why" on a metric.** A metric without a reason is nagging to whoever reads
it next. If you cannot write the reason, drop the metric.

**Stale "Now" column.** Update it after every fix. Otherwise the next audit
compares against old numbers.

**Unrecorded verdicts.** "Checked, not a problem" that never got written down
comes back identically next time. Evidence and reopen condition are what make a
verdict hold.

**Empty zero rows.** `gradients: 0` is a state to preserve, not a blank.

**Copying someone else's baseline.** Another project's metrics and verdicts
belong to that project — and so do the example values in this template. Measure
your own.
