# nt-corporate-visual-communication

Agent skill for planning and creating NT (National Telecom) infographics, posters, visual
explainers, and employee communications. It covers the communication side: one main message,
content structure, writing, accuracy, accessibility, a reusable master prompt, and a quality
checklist.

## Source

Original skill by นายธนเดช ธรรมณวโสฬส, published at
<https://km4u.ntplc.co.th/content/6abaf5f1e1b819915944ba17>.

This repo is an adapted copy. The color palette and background rules in section 3 and the
DESIGN DIRECTION paragraph of the master prompt were changed to match `nt-brand-guidelines`.
Everything else is kept as in the original.

## Install

Claude Code / Claude Desktop:

```bash
git clone https://github.com/kaebmoo/nt-corporate-visual-communication ~/.claude/skills/nt-corporate-visual-communication
```

Read [SKILL.md](SKILL.md) for the full skill.

## Relationship to nt-brand-guidelines

This skill is text only. It bundles no fonts, logos, or templates.

| Skill | Use for |
|-------|---------|
| `nt-corporate-visual-communication` (this one) | Infographics, posters, visual explainers, internal communications |
| `nt-brand-guidelines` | PowerPoint decks, dashboards, charts; NT font files, official logo files, slide template |

The two work independently and can be installed together. The palette here (NT Yellow `#FFD100`,
black text, teal / dark grey / brick red / brown accents, no dark backgrounds) is copied from
`nt-brand-guidelines`. If the brand colors change there, update them here in two places: the
palette in section 3 and the DESIGN DIRECTION paragraph of the master prompt in section 9.

## Trademarks

The NT name and logo are the property of National Telecom Public Company Limited. Where official
NT brand or communication standards exist, they take precedence over this skill.
