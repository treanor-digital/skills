---
name: clean-visuals
description: Design and audit executive slide decks, HTML and PDF reports, Word documents, Google Docs and Slides, tables, and data visualizations using research-backed rules for hierarchy, typography, color, chart integrity, accessibility, and print layout.
---

# Clean visuals

Use this skill when building or auditing a slide deck, an HTML or PDF report, a Word or Google document with tables, or any data chart. It is the last pass in the four-skill stack: [grounded-research](../grounded-research/SKILL.md), [answer-first](../answer-first/SKILL.md), [human-prose](../human-prose/SKILL.md), then this skill. Carry Evidence Brief footnotes, source labels, and unverified gaps forward onto exhibits and source lines. If a linked skill is not installed, continue without it and say in the reply which pass was skipped. Structure decides what each slide or page says, wording decides how it reads, and this skill decides what the reader's eye lands on first.

Quick pass: for a single chart, apply the core contrast, scale, and source-line rules and skip the full eight-gate record when the user asked only for that chart. Never skip source labeling, contrast, or the no-invention rule.

The working rule is simple: every visual element must carry meaning, and anything purely decorative gets cut. These standards draw on Edward Tufte's graphical integrity principles, Stephen Few's table and bullet-graph design, Cole Nussbaumer Knaflic's Storytelling with Data, Matthew Butterick's Practical Typography, Michael Alley's Assertion-Evidence framework, Nancy Duarte's three-second glance test, the Financial Times Visual Vocabulary, and The Economist's chart style guide.

This skill is the design and visual-standards layer. It covers `.pptx`, `.docx`, `.pdf`, HTML, Google Docs, and Google Slides, plus chart and table exhibits intended for slides or reports. File-format mechanics for `.pptx`, `.docx`, and `.pdf` belong to the matching format skill when one is installed (see Building the file). Full `.xlsx` workbook mechanics (formulas, recalc, and tab structure) stay with dedicated spreadsheet tooling. `answer-first` owns spreadsheet structure. Apply `clean-visuals` chart, contrast, and source-line rules to charts or tables that will appear as exhibits.

## Modes

design is the default mode. Run the Step 0 intake check when needed, then build the deck, report, table, or chart from scratch following the five steps below, and finish with the required render-and-inspect QA loop in Step 5.

audit mode inspects an existing screenshot, slide deck, Word document, or HTML/PDF report without rebuilding it. Render the file to page or slide images first (same commands as Step 5), inspect every page, and rank findings by severity. Use this output shape:

1. Summary: counts by severity, plus what could not be checked.
2. Findings, highest severity first, one line each: `[severity] Slide or page, element: broken rule. Concrete fix.`
3. Unchecked items, with the reason.

Severity ranks:
- Critical: clipping, overflow, unreadable contrast, invented data, leftover placeholders, a file that fails validity, or a number, caveat, source, or ask that is in the approved draft but missing from the layout (when a draft is available to compare).
- High: missing alt text on a chart, a page flattened into an image, missing KPI elements, dishonest scales, split page breaks, overlapping elements, footer collisions, literal `[^1]` markers, or raw research tags.
- Medium: alignment drift, rhythm repeats, decorative tells, or inconsistent chart labels.
- Low: minor spacing or label polish.

Example finding: `[High] Slide 4 KPI row: '$420K' has no timeframe or benchmark; add the period and comparison delta`.

## Step 0: Intake check (only when needed)

Ask once up front, and only for items the prompt or workspace does not already answer:

- Output format: Google Docs or Slides, Word `.docx`, PDF, PowerPoint `.pptx`, or HTML. Chart or table exhibits for those formats are in scope. Full Excel workbook builds are not.
- If the output is a deck: live presentation, or a standalone reading deck.
- Whether a `brand-guidelines.md` file or a base template (`.pptx`, `.docx`, `.html`) should be followed.

Never stop in the middle of the run for routine questions. When chaining `grounded-research`, `answer-first`, `human-prose`, and `clean-visuals`, bundle any missing intake questions into one short opening message. If the user is unavailable (for example, a scheduled run), proceed with sensible defaults and state them at the top: the format implied by the request or existing files, a reading deck when the audience is unspecified, US Letter for documents, and clean neutral defaults when no brand file or template is present.

## Brand guidelines and base templates (optional)

Before building from scratch, check whether the user supplied or pointed to a `brand-guidelines.md` file (in the project root, beside this skill, or passed in the prompt) or an existing base template (`.pptx`, `.docx`, `.html`/`.css`, `.pdf`, or reference screenshots).

Brand guidelines. If a `brand-guidelines.md` file is present, apply its brand colors, fonts, logo placement, and chart palette first. If no brand file is provided, use clean neutral defaults and the default categorical palette in [references/charts-and-layouts.md](./references/charts-and-layouts.md). Users can copy and fill out [references/brand-guidelines-template.md](./references/brand-guidelines-template.md) to set up their own brand file and template paths.

Base templates. When an editable template (`.pptx`, `.docx`, or `.html`/`.css`) is provided, work inside its existing slide masters, paragraph styles, margins, headers, footers, and content placeholders rather than drawing ad-hoc boxes from scratch. When a visual reference file (`.pdf` or screenshots) is provided, match its grid, type hierarchy, header and footer placement, and color tokens while still applying all chart, contrast, and de-cluttering rules below.

Precedence. The user's base template and `brand-guidelines.md` set the brand look, while `clean-visuals` guardrails still enforce legibility, 60-30-10 color restraint, WCAG 2.1 AA contrast (`4.5:1` normal text, `3:1` large text and chart elements), honest chart scales, and zero clipping or overflow. If a brand accent color or template default fails contrast or cramps text, adjust the text or label shade and flag the template issue rather than silently shipping unreadable output.

## Building the file

Keep design decisions in this skill. When a matching format skill is installed (`pptx`, `docx`, `pdf`, or `xlsx`), use it for library APIs, package edits, theme writing, and schema validation. If no format skill is installed, still produce a valid file, then run the fallback checks in Step 5.

Keep the file editable. The person receiving it should be able to fix a number without rebuilding the page.

- Build charts as native chart objects with their data attached. Use an image only for a chart type the format cannot draw, and say so in the QA record.
- Keep tables as real tables, text as text, and simple diagrams as shapes. Never deliver a page as one flattened screenshot.
- Use the format's own title, heading, list, and caption styles or placeholders, so restyling and navigation work.

Make it accessible. Give every meaningful image and chart alt text that states the takeaway and the key figures, not "bar chart." Mark decorative images as decorative. Give every slide a unique title, mark table header rows, and keep reading order the same as visual order.

For Google Docs and Google Slides, build in the Google file itself when a connector or Google Workspace skill is available, rather than uploading a converted Office file. Rules are in section 6 of [references/qa-and-file-handoff.md](./references/qa-and-file-handoff.md).

Confirm these silent layout traps before placing content. Details and commands live in [references/qa-and-file-handoff.md](./references/qa-and-file-handoff.md).

- Slide canvas. This skill assumes 16:9 at `13.33 x 7.5 in`. `pptxgenjs` defaults `LAYOUT_16x9` to `10 x 5.625 in`. Set `LAYOUT_WIDE` (or the template's actual size) and confirm the real slide dimensions before using 13.33-inch coordinates.
- Page size. Word libraries often default to A4. Use US Letter (`8.5 x 11 in`) unless the user or template asks for A4.
- Fonts. Brand fonts such as Inter must be installed in the environment that renders the file. If a font is missing, the renderer substitutes another face and overflow checks become unreliable. Check installed fonts, install the brand font when possible, and leave extra slack in text boxes when substitution is likely.

## Step 1: Pick the format mode and lock the canvas

The same evidence needs a different density depending on how it will be consumed. Choose one mode before placing anything, and see [references/charts-and-layouts.md](./references/charts-and-layouts.md) for exact 16:9 canvas dimensions, safe margins, minimum font sizes, Word report specs, and HTML-to-PDF print rules.

### Live presentation deck

Follow Assertion-Evidence design and the three-second glance test: pair a concise sentence headline (the assertion) with one focal chart, metric, or diagram (the evidence). Keep on-slide text sparse and readable from the back of a room, and move full explanations, talking points, and minor caveats into speaker notes. Two things stay on the slide: a short source line on every exhibit, and any limitation that could change the decision, in one short line next to the number it affects.

### Reading deck (sent without a presenter)

Every content slide must stand on its own. Lock the frame so these elements sit in the same place on every slide:

- A section tracker and page number along the top edge
- A full-sentence action title in a fixed top-left position
- A takeaway or next-step line near the bottom
- A source line in the bottom-left corner

The body inside that frame changes with the evidence. The default is a short left-aligned evidence column beside one proving chart or table. Other options are a full-width chart, a full-width table, or a two-column comparison. See Deck rhythm in Step 3.

### Full-page report (HTML, PDF, or document)

Open with a standalone executive summary page before any table of contents so a reader who stops after page one still gets the answer. Lead with benchmarked KPI callout blocks, use scannable tables and single-takeaway exhibits in the body, and push raw data and methodology to an appendix.

### Word report (`.docx`)

Use real heading styles rather than manual bold and size. Set US Letter and `0.75 in` to `1.0 in` margins. Put a running header or footer with page numbers. Keep each heading with the paragraph that follows it. Repeat table header rows when a table crosses a page break. Size images to the content width. Apply the same KPI, table, and source-line rules used for HTML and PDF reports. Full Word rules: [references/qa-and-file-handoff.md](./references/qa-and-file-handoff.md).

## Step 2: Eliminate AI visual failure modes

AI-generated decks and reports fail in predictable ways. Check for every one of these patterns and remove it before styling anything else.

### Forced three-card grids

Never default to three equal cards for every list. Count the real items first, then pick the layout built for that count: one focal visual, two side-by-side columns for contrast, three columns only when there are exactly three items, a 2x2 grid for four items, and a clean table or structured list for five or more.

### Boxitis

Putting borders, drop shadows, and colored left accent stripes around every text block creates visual noise and shrinks usable space. Group related items using Gestalt proximity, shared alignment, and whitespace first. Use a light border or subtle background tint only when two adjacent regions would otherwise blur together.

### Bare KPI cards

A raw big number with a one-word label communicates nothing. Every KPI callout requires four elements: the value with its unit, a clear label, the timeframe, and a benchmark or delta (prior period, target, or baseline). If source data has no benchmark, note that it is missing rather than inventing one.

### Default AI palettes and decorative filler

Skip purple-to-blue gradients, meaningless icons (lightbulbs, gears, rockets, shields), generic 3D or stock illustrations, and centered body paragraphs. Centering belongs only on short cover titles or isolated single numbers. Also skip title underlines, full-width accent bars or edge stripes along the header or footer, and single-side colored borders used as decoration.

### Silent overflow, clipping, and broken pagination

Never shrink fonts to cram overflowing text into a box; cut the copy or split the slide or section instead. Cut wording, not substance. Never cut a number, caveat, source, footnote, unverified gap, or the ask to make something fit. If only those are left, split the slide. Check every rendered output for clipped labels, overlapping elements, overlapping axis ticks, uneven card bottoms, footer or source lines colliding with body content, numbers split from their units across a line break, muted grey text on tinted cards that fails contrast, and PDF page breaks that slice charts, cards, or table rows in half.

## Step 3: Lock typography, spacing, color, and rhythm

### Typography

Use one or two fonts at most and three or four fixed text sizes: action title, section or callout, body, and source or footnote. Lock the headline size and exact top-left coordinates on every slide so titles never jump as the reader advances. In reports, keep body lines between 45 and 90 characters with 120% to 145% line spacing. Use tabular lining figures (`font-variant-numeric: tabular-nums`) in every table and KPI block so digits align cleanly down columns. Never underline body text (reserve underlines for links) and never set full paragraphs in all caps. Keep chart label size, weight, and color consistent from chart to chart unless a difference carries meaning.

### Spacing and alignment

Build layouts on an 8pt spacing scale with consistent margins on every slide or page. Left-align all body copy to a fixed grid. Sparse slides should not stretch text to fill empty space, and dense slides should never push content into the margins. Keep a visible gap between neighboring blocks so elements do not collide, and keep footer and source lines clear of body content.

### Color and contrast

Apply 60-30-10 restraint: a neutral canvas (white or light off-white), dark neutral text, and one accent color reserved strictly for the data point, bar, or takeaway that proves the headline. If the accent appears everywhere, it highlights nothing. Meet WCAG 2.1 AA contrast minimums: at least 4.5:1 for normal text and 3:1 for large text and chart or UI elements. When a chart needs multiple categorical series, use the default categorical palette in the reference file, keep to its first three colors when the output may print in grayscale, and pair color with direct labels or up and down markers so meaning never relies on red versus green alone.

### Deck rhythm

Across a deck, never place three identical body layouts or three text-only slides in a row. The locked frame (title, tracker, takeaway, and source line) does not count as a repeat. Change the layout when the type of evidence changes, not for decoration.

## Step 4: Enforce chart integrity and scannable tables

See [references/charts-and-layouts.md](./references/charts-and-layouts.md) for the full chart-selection table, scale integrity rules, default palette hex codes, layout blueprints, and CSS print specifications.

### Chart selection and honest scales

Choose the chart by the data relationship: a line chart for change over time, a sorted horizontal bar chart for ranking, a bullet graph or diverging bar for actual versus target, a waterfall for bridges, a 100% stacked bar instead of a pie chart with four or more slices, and a scatterplot for correlation. When five or more series would tangle into a spaghetti line chart, split them into small multiples on a shared scale.

Bar and area charts encode magnitude by length and area, so their value axis must start at zero. Line charts may use a non-zero baseline only when small fluctuations are the point and the axis range or break is clearly labeled. Avoid dual y-axes, which let arbitrary scale choices imply fake correlations; use aligned small multiples or indexed percent-change lines instead.

### Preattentive focus, provenance, and tables

Set context series in neutral grey and highlight only the proving bar, line, or point in the accent color. Label values directly on bars, lines, and points instead of forcing the reader's eyes back and forth to a separate legend. Remove 3D effects, chart borders, drop shadows, and heavy gridlines.

Every chart and table needs explicit units, a timeframe, and a bottom-left source line (`Source: [Publisher], [Title], [period]. Checked [YYYY-MM-DD].`). Never invent, smooth, or estimate missing values; mark gaps as missing. If the incoming draft uses Markdown footnotes (`[^1]`), convert them for the output format: keep `[^1]` only in Markdown; in HTML, use linked superscripts (`<sup><a href="#ref-1">1</a></sup>` with a matching `id` in the references); in `.pptx`, `.docx`, and PDF, render real superscripts or endnotes. Never ship literal `[^1]` syntax. When this is the last skill to run, renumber the markers and the references together, once, in order of first appearance. Keep company-reported attributions, `Benchmark: not provided`, and every unverified gap. If a raw research tag (`not found after searching`, `access-limited`, `conflicting sources`, `not checked`, or `[N URLs, 1 origin]`) is still in the text, restate it in plain language without dropping the gap.

Format tables for fast scanning: left-align text, right-align numbers, use tabular numerals with consistent decimal precision down each column, bold only headers and totals, and separate rows with light horizontal rules instead of full grid boxes.

## Before and after

Before: Source data shows Q3 support tickets across six categories, with billing questions at 38% (the largest share). The draft renders a 3D pie chart with six slices and a right-hand legend titled "Q3 Support Tickets."

After: A sorted horizontal bar chart titled "Billing questions drove 38% of Q3 support tickets," with direct percentage labels on all six bars, neutral grey for the other five categories, one accent bar for billing, and a bottom-left source line.

Before: A slide titled "Q3 Performance Overview" uses three bordered, drop-shadowed cards with rocket and gear icons and centered paragraphs to hold two key findings and one chart.

After: A slide with a full-sentence action title stating the Q3 takeaway, a left-aligned two-point evidence column beside the proving chart on an open grid with zero card borders or decorative icons, and a bottom-left source line.

Before: Source data shows October 2026 monthly recurring revenue of $420K, up 12% from September 2026 ($375K). The draft renders a tinted card showing only "$420K" above the muted grey word "Revenue."

After: A high-contrast KPI block displaying "$420K" in dark tabular numerals, labeled "Monthly recurring revenue," dated "October 2026," with "+12% vs. Sep 2026 ($375K)" directly underneath. If source data includes no prior period, the comparison line reads "Benchmark: not provided" rather than inventing a delta.

## Step 5: Required render-and-inspect QA

After generating the file, render it to page or slide images, inspect every image, fix defects, and re-render until a full pass finds nothing. Commands, fallbacks, and Word checks live in [references/qa-and-file-handoff.md](./references/qa-and-file-handoff.md). The eight gates below are the only visual checklist.

### Render, inspect, fix, re-verify

1. Render. Export Google files to PDF. Convert `.pptx` and `.docx` to PDF with headless LibreOffice, export HTML with headless browser print-to-PDF, then convert the PDF to page images (`pdftoppm`). Inspect the exported pages, not the editor or browser preview.
2. Inspect every page. Open each slide or page image and run the eight gates. After staring at the generating code, it is easy to see the intended layout rather than the rendered one. Look especially for overlaps, footer collisions, numbers split from units, and chart labels that change style across charts.
3. Fix, re-render, re-verify. Edit the source, regenerate the PDF from the edited file, re-render changed pages and any page whose breaks may have moved, and inspect again. Stop only when a full pass of every page finds no remaining defects.

### Copy check after layout edits

This skill runs last, so any text it changes has skipped the earlier passes. If copy was cut, split, or reworded during layout, extract the final text and compare it with the approved draft before delivery. Confirm that every number, caveat, source, footnote, unverified gap, and ask is still there, that the titles still tell the story in order, and that the reworded lines still read naturally. Restore anything lost, then re-render. List the copy changes in the QA record.

### File validity and placeholders

Before delivery, confirm the file opens as a valid package. Skip this for native Google files. If the matching `pptx` or `docx` skill is installed, run its `validate.py` (pass the original template when the file was edited from one). If that skill is not installed, use the fallback package check in the handoff reference. A clean LibreOffice render is not proof that PowerPoint or Word will open the file without repair.

Then run the mechanical check from this skill's folder. It needs only Python 3 and never changes the file:

```bash
python3 scripts/check_deliverable.py report.docx --draft approved-draft.md
```

It reads `.docx`, `.pptx`, `.html`, `.md`, and `.txt`, and finds leftover placeholders, literal `[^1]` markers, footnotes without a reference, raw research tags, tracking parameters, missing alt text, and numbers or quotes that differ from the draft. Fix every `FAIL`. Judge every `WARN`, since some are fine. A clean result says nothing about whether the claims are true or the pages look right. If Python is not available, scan by hand using the list in the handoff reference.

### Fresh-eyes review (high-stakes work)

For work that will be published, or that informs a legal, medical, financial, or hard-to-reverse decision, have a separate agent or person inspect the final page images. Give them the images and the approved draft, not the generating code or your reasoning. Ask for visual defects, anything lost from the draft, and the one thing a skeptical reader would question first. They report and you fix. If no separate reviewer is available, inspect again in a new pass and record `self-reviewed`. When the four skills run together, this review and the one on the Evidence Brief are the two that matter most.

### Canonical gates

Run every gate that applies on the rendered page images. Skip gate 5 when there are no charts, gate 6 when there are no KPIs, tables, or charts, gate 7 when the output is not a deck, and gate 8 when no brand file or base template was supplied. Record a gate that does not apply as skipped, with the reason, never as a pass:

1. Format and canvas. Does the density match the chosen mode, do live slides pass the three-second glance test, and is the canvas or page size right for the format or template?
2. AI failure modes and overflow. Is every pattern in Step 2 gone, including clipped labels, overlaps, footer collisions, numbers split from units, and split page breaks?
3. Typography and alignment. Do fonts, sizes, title positions, line lengths, spacing, and chart labels follow Step 3 on every page, and are the intended fonts installed in the render environment?
4. Color and accessibility. Is the accent reserved for emphasis, does all text meet 4.5:1 (3:1 for large text and graphics), is meaning readable without color, and do charts and images have useful alt text?
5. Chart integrity. Do bar and area charts start at zero, are dual y-axes and spaghetti charts avoided, are direct labels and grey context series used, and are charts native and editable?
6. KPIs, tables, and provenance. Does every KPI show value, unit, label, timeframe, and benchmark, do tables align numbers right, and does every exhibit carry units, a timeframe, and a source line with zero invented data?
7. Deck rhythm. Are there zero runs of three identical body layouts (ignoring the locked frame) or three text-only slides in a row?
8. Brand and template consistency (if supplied). Are the masters, styles, fonts, colors, logos, and chart palette applied without breaking contrast, color restraint, or clipping rules?

### QA record

Leave a short gate-by-gate record in the chat reply or a separate sidecar note so the run shows what was checked and fixed. Never put the QA record inside the client-facing deliverable file:

```
QA record
Format and canvas: [pptx / docx / html-pdf / google] [size confirmed]
Render: [commands used]
Gate 1: pass, fail, or skipped. [note]
Gate 2: pass, fail, or skipped. [note]
Gate 3: pass, fail, or skipped. [note]
Gate 4: pass, fail, or skipped. [note]
Gate 5: pass, fail, or skipped. [note]
Gate 6: pass, fail, or skipped. [note]
Gate 7: pass, fail, or skipped. [note]
Gate 8: pass, fail, or skipped. [note]
Fixes: [what changed, then re-rendered]
Copy changes: none, or list, checked against the approved draft
Mechanical check: [FAIL and WARN counts, and which WARNs were accepted], or by hand
Fresh-eyes review: [independent, self-reviewed, or not needed. Findings]
File validity: pass, fallback, or skipped (reason)
Unchecked: [items and why]
```

Maintained by [Treanor Digital](https://www.treanordigital.com).
