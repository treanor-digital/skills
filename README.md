# Treanor Digital skills

This repository holds lightweight, practical `SKILL.md` files for AI coding and writing assistants such as Cursor, Claude Code, Codex, and other compatible tools. Each skill tells an agent how to handle one kind of task, and some include a reference file with templates and decision tables.

## Available skills

- [`grounded-research`](skills/grounded-research/SKILL.md) investigates a question, fact-checks a draft, and sources claims for reports, decks, and articles, then hands over a cited Evidence Brief of what is true and provable.
- [`answer-first`](skills/answer-first/SKILL.md) structures reports, briefs, decks, proposals, emails, and spreadsheets so busy readers get the recommendation, logic, and ask up front, stated no more strongly than the evidence allows.
- [`human-prose`](skills/human-prose/SKILL.md) edits or audits AI-drafted writing to remove AI tells and match the writer's voice from a sample, while keeping quotes, facts, and certainty unchanged.
- [`clean-visuals`](skills/clean-visuals/SKILL.md) designs and audits slide decks, HTML, PDF, Word, and Google Docs reports, tables, and charts with strict visual hierarchy, restrained color, and clear chart rules. Delivery requires a render-and-inspect QA loop, a file validity check, a mechanical check script (Python 3, no dependencies), and a short gate-by-gate QA record. It also supports an optional `brand-guidelines.md` file (starter template at [`skills/clean-visuals/references/brand-guidelines-template.md`](skills/clean-visuals/references/brand-guidelines-template.md)) and optional base templates (`.pptx`, `.docx`, `.html`, or `.pdf` references) to lock in brand colors, fonts, logos, and layouts. Spreadsheet workbook mechanics stay with dedicated spreadsheet tooling.

## Using them together

The four skills form one pipeline for client-ready deliverables: `grounded-research`, then `answer-first`, then `human-prose`, then `clean-visuals`. First, establish what is true and provable with `grounded-research`, and keep a cited Evidence Brief. The Evidence Brief is an internal handoff artifact, not the client deliverable, unless the user asks for it. Next, structure the argument with `answer-first`, so the recommendation, supporting logic, and ask land in the right order, and carry the brief's footnotes and unverified-state labels forward. Then polish the wording and rhythm with `human-prose`, which keeps the footnotes and source labels and restates the research tags in plain language for the reader. Finally, design the slides, report layout, and charts with `clean-visuals`, converting footnotes to the output format, renumbering them once, keeping the shared `Source:` line, and checking that layout edits did not drop any content. When chaining the four skills, bundle any missing intake questions (sources, audience, format, brand/template) into one short opening message rather than stopping four separate times. QA records go in the chat reply or a separate sidecar note, never inside the client-facing deliverable file.

For high-stakes work, the skills also ask for a fresh-eyes review by a separate agent or person, and record honestly when only a self-review was possible.

Each skill also works on its own. If a linked skill is not installed, the agent continues and says which pass it skipped.

## Install

### Quick install (recommended)

```bash
npx skills add treanor-digital/skills
```

This command is interactive. It detects your agent and lets you pick skills.

Install every skill globally:

```bash
npx skills add treanor-digital/skills --skill '*' -g
```

Install one skill:

```bash
npx skills add treanor-digital/skills --skill clean-visuals
```

Update installed skills:

```bash
npx skills update
```

### Claude Code plugin install

Add this repository as a marketplace, then install the plugin pack:

```text
/plugin marketplace add treanor-digital/skills
/plugin install treanor-digital-skills@treanor-digital
```

### Cursor UI import

In Cursor, open **Settings > Rules > Add Rule > Remote Rule (GitHub)** and enter `https://github.com/treanor-digital/skills`.

### Manual install (fallback)

<details>
<summary>Copy skill files by hand</summary>

Clone the repository, then copy a skill folder into your agent's skills directory:

```bash
git clone https://github.com/treanor-digital/skills.git treanor-digital-skills
mkdir -p .claude/skills
cp -R treanor-digital-skills/skills/human-prose .claude/skills/human-prose
```

Or download a single `SKILL.md` file:

```bash
mkdir -p .claude/skills/human-prose
curl -fsSL -o .claude/skills/human-prose/SKILL.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/human-prose/SKILL.md
```

For a skill with a reference or script folder, copy the whole folder:

```bash
mkdir -p .claude/skills/grounded-research/references
curl -fsSL -o .claude/skills/grounded-research/SKILL.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/grounded-research/SKILL.md
curl -fsSL -o .claude/skills/grounded-research/references/source-tiers-and-templates.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/grounded-research/references/source-tiers-and-templates.md
```

```bash
mkdir -p .claude/skills/answer-first/references
curl -fsSL -o .claude/skills/answer-first/SKILL.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/answer-first/SKILL.md
curl -fsSL -o .claude/skills/answer-first/references/formats-and-examples.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/answer-first/references/formats-and-examples.md
```

```bash
mkdir -p .claude/skills/clean-visuals/references .claude/skills/clean-visuals/scripts
curl -fsSL -o .claude/skills/clean-visuals/SKILL.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/clean-visuals/SKILL.md
curl -fsSL -o .claude/skills/clean-visuals/references/charts-and-layouts.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/clean-visuals/references/charts-and-layouts.md
curl -fsSL -o .claude/skills/clean-visuals/references/brand-guidelines-template.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/clean-visuals/references/brand-guidelines-template.md
curl -fsSL -o .claude/skills/clean-visuals/references/qa-and-file-handoff.md https://raw.githubusercontent.com/treanor-digital/skills/main/skills/clean-visuals/references/qa-and-file-handoff.md
curl -fsSL -o .claude/skills/clean-visuals/scripts/check_deliverable.py https://raw.githubusercontent.com/treanor-digital/skills/main/skills/clean-visuals/scripts/check_deliverable.py
```

Claude Code reads skills from `.claude/skills/`, Cursor reads them from `.cursor/skills/`, and Codex reads them from `.agents/skills/` (some older versions use `.codex/skills/`). To use a skill in a tool that has no skills folder, paste the contents of its `SKILL.md` into your project rules.

</details>

## Development

Run the script tests from the repository root:

```bash
python3 -m unittest discover tests
```

## Credits

Some ideas were adapted, in our own words, from other open-source skills: [blader/humanizer](https://github.com/blader/humanizer) (protecting meaning and matching a writing sample), [wshuyi/deep-research](https://github.com/wshuyi/deep-research) (certainty that never rises, and independent review), [appautomaton/presentation](https://github.com/appautomaton/presentation) (the finding that would flip the answer), and [zairuilab/consulting-deck](https://github.com/zairuilab/consulting-deck) and [Anthropic's skills](https://github.com/anthropics/skills) (native charts and fresh-eyes checks).

Maintained by [Treanor Digital](https://www.treanordigital.com). MIT licensed.
