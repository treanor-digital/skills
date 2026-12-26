---
name: clean-visuals
description: Design and audit slide decks, HTML and PDF reports, Word documents, Google Docs and Slides, tables, and charts for clear hierarchy, honest scales, accessibility, and clean pages, with a required render-and-inspect check.
---

# Clean visuals

This skill decides what the reader's eye lands on first, and checks that the finished file is sound. It is the last step in a four-skill stack: [grounded-research](../grounded-research/SKILL.md), [answer-first](../answer-first/SKILL.md), [human-prose](../human-prose/SKILL.md), then this skill. If a linked skill is not installed, continue and say which pass was skipped.

It covers `.pptx`, `.docx`, PDF, HTML, Google Docs, and Google Slides, plus any chart or table shown as an exhibit. Use a matching format skill for file mechanics when one is installed. Spreadsheet workbooks belong to spreadsheet tooling.

Quick pass: for a single chart, apply Step 3, add the source line, and look at the rendered result.

## Modes

design (default) builds the file. audit renders an existing file, inspects every page, and lists findings once each, worst first: `[severity] Page, element: problem. Fix.`

- Critical: clipped or unreadable content, invented data, leftover placeholders, a file that will not open, or a number, caveat, or ask lost from the approved draft.
- High: misleading scale, overlap, a chart or table split across pages, a chart with no alt text, a page flattened into an image, literal `[^1]`, or raw research tags.
- Medium: missing units, timeframe, or source; uneven alignment; decoration that competes with the data.
- Low: minor spacing or polish.

## Step 1: Set up

If it is not already clear, ask once, bundled with any other intake questions: output format, live or reading deck, and whether there is a brand file or template. If nobody can answer, use the format the request implies, a reading deck, and US Letter.

A template or `brand-guidelines.md` sets the look, and you work inside its masters, styles, and placeholders. A starter is in [references/brand-guidelines-template.md](./references/brand-guidelines-template.md). If a brand color fails contrast, adjust the shade and say so.

Traps to settle before placing anything:

- Slide size. Specs here assume `13.33 x 7.5 in`. Some libraries and Google Slides default to `10 x 5.625 in`. Read the real size, and scale positions and type to it.
- Page size. Word libraries often default to A4. Use US Letter unless asked otherwise.
- Fonts. A font missing from the render machine gets substituted and changes line breaks. With no brand font, choose an installed family with several weights instead of settling for Arial, and list fallbacks. If the reader may not have it, embed it where its license allows, send a PDF, or leave about 10% slack.

Keep the file editable and accessible: native charts with their data, real tables, real heading styles and placeholders, unique slide titles, and alt text that states each chart's takeaway and key figures. Use an image only for a chart the format cannot draw.

## Step 2: Lay out the page

Give each page one focal point that carries the answer. The first page of a report, or the summary slide, should make the answer the most visible thing on it. One highlighted answer box is a good way to do that.

- Live deck: a sentence headline, one exhibit, few words. Explanations go in the notes, but a source line and any limitation that could change the decision stay on the slide.
- Reading deck: each slide stands alone, with a full-sentence title, the exhibit, a short explanation, and a source line. Keep titles, source lines, and page numbers in the same place on every slide. A deck that is emailed and then presented has to do both jobs, so design it as a reading deck and hold the text to what a presenter could leave on screen.
- Report: answer first, then exhibits near the text they prove. Use page numbers when it runs past two pages.

Choose the layout by the number of real items: one focal visual, two columns to compare, a table for five or more. Do not default to three cards, and vary the layout when the kind of evidence changes.

Separate groups with space and alignment before adding boxes. Use a tint or border when it does a job, such as marking the answer or a warning. A box around everything marks nothing.

Make slides look designed, not typed:

- Set a clear size jump between the title, the key number or phrase, and the body. If everything is close in size, nothing leads.
- Keep the title to two lines and the opening slide's title to about 12 words. The detail goes under it.
- Aim for about 60 words of body text beside a chart, and about 90 on a slide with no chart. Cut anything the title or chart already says.
- Show quantities as a picture before reaching for a table or paragraph. A bar split into its parts reads faster than a sentence full of percentages.
- Keep tables to about five rows and short phrases. Move the reasoning out or split the slide.
- Use the accent on what the reader should notice, such as the verdict, the key number, or the deciding bar, not only in the charts.
- Fill the slide with intent. Enlarge the exhibit or the type before leaving the bottom third empty.

These limits cut words, not substance. If content does not fit, cut words or split the page. Never shrink type below the minimums or drop a number, caveat, source, or ask. Avoid a last page that is mostly empty by tightening or rebalancing.

Skip gradients, stock icons, 3D effects, drop shadows, title underlines, and centered paragraphs.

## Step 3: Charts, tables, and numbers

- Put the message in the title and make the data that proves it stand out. Mute the context series.
- Combine charts that share an axis and tell one story. Use two only when each makes its own point.
- Bars and areas start at zero. A line chart can use a shorter axis if it is clearly labeled. Avoid dual y-axes.
- Label values and series directly when they fit. Use a legend when direct labels would clutter.
- Mark events on the chart when they explain the change, and mark missing or uncounted data on the chart itself.
- Every exhibit has units, a timeframe, and a source line: `Source: [Publisher], [Title], [period].` Add `Checked [YYYY-MM-DD]` only for outside sources that can change, not for the client's own records. Keep it to one line on a slide, and put the method in the notes or an appendix. Never estimate a missing value.
- A headline number needs its unit, label, timeframe, and comparison. If there is no real benchmark, write `Benchmark: not provided` on one line.
- Tables: text left, numbers right with aligned decimals, light row lines, bold only for headers and totals.

Color: neutral page, dark text, and one main accent. Add a second accent when it carries meaning, such as answered against unanswered, or good against bad. Text needs 4.5:1 contrast, and large text and graphics need 3:1. Never rely on color alone.

The chart picker, type sizes, tested palette, and print CSS are in [references/charts-and-layouts.md](./references/charts-and-layouts.md).

## Step 4: Render, look, fix

This step is required. Commands and fallbacks are in [references/qa-and-file-handoff.md](./references/qa-and-file-handoff.md).

1. Export to PDF, turn every page into an image, and open every one. The editor or browser view is not the check.
2. Look for clipped text, overlaps, collisions with the footer, split charts or rows, stranded headings, a number separated from its unit, weak contrast, and uneven alignment. Then look at the pages side by side at thumbnail size. Does the first glance land on the answer, does each slide have one thing that leads, and does any slide read as a wall of text or a plain table that could be a picture?
3. Fix, export again, and look again until a full pass is clean.
4. Run the mechanical check from this skill's folder. It needs only Python 3 and changes nothing:

```bash
python3 scripts/check_deliverable.py report.docx --draft approved-draft.md
```

It finds placeholders, broken footnotes, raw research tags, tracking links, missing alt text, and numbers or quotes that differ from the draft. Fix each `FAIL` and judge each `WARN`. It cannot tell whether a claim is true or a page looks good.

5. Confirm the file opens. Use the format skill's validator when there is one.

This skill runs last, so convert footnotes to the output format (never literal `[^1]`), renumber them with the references once, and restate any leftover research tag in plain language.

For high-stakes work (published, or informing a legal, medical, financial, or hard-to-reverse decision), have a separate agent or person inspect the page images against the approved draft. Use one only if the tool supports it and the user has not ruled it out. Give them the images, not your code or reasoning. Otherwise look again in a new pass and call it self-reviewed.

In your reply, say in a few lines what you rendered and checked, what you could not check, and any copy you changed to fit. Never put QA notes in the deliverable.

Maintained by [Treanor Digital](https://www.treanordigital.com).
