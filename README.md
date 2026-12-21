# Treanor Digital skills

This repository holds lightweight, practical `SKILL.md` files for AI coding and writing assistants such as Cursor, Claude Code, Codex, and other compatible tools. Each skill is a single Markdown file that tells an agent how to handle one kind of task.

## Available skills

- [`human-prose`](skills/human-prose/SKILL.md) edits or audits AI-drafted writing so it reads like natural human prose instead of showing common AI tells.

## How to use

Copy a skill folder into your agent's skills directory:

```bash
mkdir -p .claude/skills/human-prose
curl -o .claude/skills/human-prose/SKILL.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/human-prose/SKILL.md
```

Claude Code reads skills from `.claude/skills/`, and Cursor reads them from `.cursor/skills/`. To use a skill in a tool that has no skills folder, paste the contents of `skills/human-prose/SKILL.md` into your project rules.

Maintained by [Treanor Digital](https://www.treanordigital.com). MIT licensed.
