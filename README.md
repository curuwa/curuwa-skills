# curuwa-skills

> Org-wide user-scope skills for Curuwa engineers.

Contains general engineering skills that should be available to every Curuwa engineer in Claude Code, regardless of which project they're working on. Cloned by `curuwa-bootstrap/bin/bootstrap-claude.sh` into `~/.claude/skills/`.

## Skills here

| Skill | Use for |
|---|---|
| `arch` | System architecture, ADRs, scalability decisions |
| `notion` | Notion search / page management via MCP |
| `technical-writer` | READMEs, API docs, runbooks, ADR prose |
| `ui-test-engineer` | E2E with Playwright + Selenium 4 + Cucumber |
| `ui-ux-engineer` | UI design, frontend craft, accessibility |

## When to add a skill HERE

- General engineering — architecture, testing patterns, design, writing
- Useful across all Curuwa repos
- Not tied to Curuwa-specific code paths

## When to add a skill to `curuwa/curuwa/.claude/skills/` instead

- Curuwa-specific (references `db.forFamily()`, ADR numbers, tenant model, PHI redact paths)
- Tied to the main monorepo's stack / conventions

## Format

Each skill is a directory `skill-name/` containing `SKILL.md` (or `skill.md`) with YAML frontmatter:

```markdown
---
name: skill-name
description: When to use this skill
---

# Skill content
```

## Updating skills on engineer machines

After a skill is updated here:

```bash
cd ~/myprojs/curuwa/curuwa-skills && git pull
bash ~/curuwa-bootstrap/bin/bootstrap-claude.sh   # idempotent re-sync
```

The bootstrap script copies the contents of `skills/*` into `~/.claude/skills/` (preserving any user-local skills not in this repo).

## Owner

`@torpedo88`. PRs welcome — additions go through the standard governance review.
