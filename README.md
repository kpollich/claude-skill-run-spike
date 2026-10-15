# kpollich/skills

Personal Claude Code skills.

## Workflows

**Align stakeholders on an initiative:**
1. [`/grill-me`](https://www.skills.sh/mattpocock/skills/grill-me) - interrogate the initiative
2. `/make-html-artifact` - render it for sharing

## Skills

| Skill | Purpose |
|---|---|
| [`/make-html-artifact`](./make-html-artifact/) | Render any artifact as a portable HTML file |

## Install

```bash
npx skills add kpollich/skills-personal
```

Or install individual skills:

```bash
npx skills add kpollich/skills-personal --skill make-html-artifact
```

Each skill is self-contained. `setup.sh` symlinks skill directories into `~/.claude/skills/` for local development.
