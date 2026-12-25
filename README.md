# Treanor Digital skills

This repository holds lightweight, practical `SKILL.md` files for AI coding and writing assistants such as Cursor, Claude Code, Codex, and other compatible tools. Each skill tells an agent how to handle one kind of task, and some include a reference file with templates and decision tables.

## Available skills

- [`answer-first`](skills/answer-first/SKILL.md) structures reports, briefs, decks, proposals, emails, and spreadsheets so busy readers get the recommendation, logic, and ask up front.
- [`human-prose`](skills/human-prose/SKILL.md) edits or audits AI-drafted writing to remove statistical AI tells so the final text reads like natural human prose.
- [`clean-visuals`](skills/clean-visuals/SKILL.md) designs and audits slide decks, HTML, PDF, and Word reports, tables, and charts with strict visual hierarchy, restrained color, and clear chart rules. Delivery requires a render-and-inspect QA loop, a file validity and placeholder check, and a short gate-by-gate QA record. It also supports an optional `brand-guidelines.md` file (starter template at [`skills/clean-visuals/references/brand-guidelines-template.md`](skills/clean-visuals/references/brand-guidelines-template.md)) and optional base templates (`.pptx`, `.docx`, `.html`, or `.pdf` references) to lock in brand colors, fonts, logos, and layouts. Spreadsheet workbook mechanics stay with dedicated spreadsheet tooling.

## Using them together

The three skills form one pipeline for client-ready deliverables. First, structure the argument with `answer-first`, so the recommendation, supporting logic, and ask land in the right order. Next, polish the wording and rhythm with `human-prose`. Finally, design the slides, report layout, and charts with `clean-visuals`.

## How to use

Copy a skill folder into your agent's skills directory:

```bash
mkdir -p .claude/skills/human-prose
curl -o .claude/skills/human-prose/SKILL.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/human-prose/SKILL.md
```

For a skill with a reference folder, copy the whole folder:

```bash
mkdir -p .claude/skills/clean-visuals/references
curl -o .claude/skills/clean-visuals/SKILL.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/clean-visuals/SKILL.md
curl -o .claude/skills/clean-visuals/references/charts-and-layouts.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/clean-visuals/references/charts-and-layouts.md
curl -o .claude/skills/clean-visuals/references/brand-guidelines-template.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/clean-visuals/references/brand-guidelines-template.md
curl -o .claude/skills/clean-visuals/references/qa-and-file-handoff.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/clean-visuals/references/qa-and-file-handoff.md
```

Claude Code reads skills from `.claude/skills/`, and Cursor reads them from `.cursor/skills/`. To use a skill in a tool that has no skills folder, paste the contents of its `SKILL.md` into your project rules.

Maintained by [Treanor Digital](https://www.treanordigital.com). MIT licensed.
