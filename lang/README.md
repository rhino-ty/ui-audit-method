# Language Variants

The method does not change between variants. The pitfalls, the verification
procedure, and the baseline mechanism are identical — only the prose differs.

## Available variants

- `en/` — implicit. The top-level `SKILL.md` **is** the English variant.
- `ko/SKILL.md` — Korean prose.

The `references/` documents are shared and English-only. Paths in
`ko/SKILL.md` are written relative to the skill root, because Option B copies
the file there.

## Switching

### Option A — read it directly

Open `lang/ko/SKILL.md` when you want the method in Korean. The agent loads the
top-level English `SKILL.md`; the Korean file is a reading aid, not a separate
trigger target.

### Option B — make it primary

Run from the installed skill folder; pick the `cd` line that matches how you
installed:

```bash
cd ~/.claude/skills/ui-audit-method     # global install (npx skills add ... -g)
# cd .claude/skills/ui-audit-method     # project install, from the project root

mkdir -p lang/en
# Back up the English SKILL.md, unless it has already been swapped (safe to re-run).
cmp -s SKILL.md lang/ko/SKILL.md || cp SKILL.md lang/en/SKILL.md
cp lang/ko/SKILL.md SKILL.md
```

To switch back, run `cp lang/en/SKILL.md SKILL.md` from the same folder.

Keep the `name:` field in frontmatter unchanged — the skill is resolved by that
name, not by filename.
