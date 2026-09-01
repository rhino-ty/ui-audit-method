# Language Variants

The method does not change between variants. The pitfalls, the verification
procedure, and the baseline mechanism are identical — only the prose differs.

## Available variants

- `en/` — implicit. The top-level `SKILL.md` **is** the English variant.
- `ko/SKILL.md` — Korean prose.

The `references/` documents are shared and English-only.

## Switching

### Option A — read it directly

Open `lang/ko/SKILL.md` when you want the method in Korean. The agent loads the
top-level English `SKILL.md`; the Korean file is a reading aid, not a separate
trigger target.

### Option B — make it primary

```bash
cd ~/.claude/skills/ui-audit-method
mkdir -p lang/en && mv SKILL.md lang/en/SKILL.md
cp lang/ko/SKILL.md SKILL.md
```

Keep the `name:` field in frontmatter unchanged — the skill is resolved by that
name, not by filename.
