---
name: clean-visuals
description: Design and audit executive slide decks, HTML and PDF reports, tables, and data visualizations using research-backed rules for hierarchy, typography, color, chart integrity, and print layout.
---

# Clean visuals

Use this skill when building or auditing a slide deck, an HTML or PDF report, a document with tables, or any data chart. It is the third pass in the stack, after [answer-first](../answer-first/SKILL.md) sets the structure and [human-prose](../human-prose/SKILL.md) polishes the wording. Structure decides what each slide or page says, wording decides how it reads, and this skill decides what the reader's eye lands on first.

The working rule is simple: every visual element must carry meaning, and anything purely decorative gets cut. These standards draw on Edward Tufte's graphical integrity principles, Stephen Few's table and bullet-graph design, Cole Nussbaumer Knaflic's Storytelling with Data, Matthew Butterick's Practical Typography, Michael Alley's Assertion-Evidence framework, Nancy Duarte's three-second glance test, the Financial Times Visual Vocabulary, and The Economist's chart style guide.

## Modes

design is the default mode. Build the deck, report, table, or chart from scratch following the five steps below.

audit mode inspects an existing screenshot, slide deck, or HTML/PDF report without rebuilding it. Flag each visual defect by naming the slide or page, the element, the broken rule, and the concrete fix, for example `"Slide 4 KPI row: '$420K' has no timeframe or benchmark; add the period and comparison delta"`.

## Brand guidelines and base templates (optional)

Before building from scratch, check whether the user supplied or pointed to a `brand-guidelines.md` file (in the project root, beside this skill, or passed in the prompt) or an existing base template (`.pptx`, `.docx`, `.html`/`.css`, `.pdf`, or reference screenshots).

Brand guidelines. If a `brand-guidelines.md` file is present, apply its brand colors, fonts, logo placement, and chart palette first. If no brand file is provided, use clean neutral defaults and the Okabe-Ito chart palette in [references/charts-and-layouts.md](./references/charts-and-layouts.md). Users can copy and fill out [references/brand-guidelines-template.md](./references/brand-guidelines-template.md) to set up their own brand file and template paths.

Base templates. When an editable template (`.pptx`, `.docx`, or `.html`/`.css`) is provided, work inside its existing slide masters, paragraph styles, margins, headers, footers, and content placeholders rather than drawing ad-hoc boxes from scratch. When a visual reference file (`.pdf` or screenshots) is provided, match its grid, type hierarchy, header and footer placement, and color tokens while still applying all chart, contrast, and de-cluttering rules below.

Precedence. The user's base template and `brand-guidelines.md` set the brand look, while `clean-visuals` guardrails still enforce legibility, 60-30-10 color restraint, WCAG 2.1 AA contrast (`4.5:1` normal text, `3:1` large text and chart elements), honest chart scales, and zero clipping or overflow. If a brand accent color or template default fails contrast or cramps text, adjust the text or label shade and flag the template issue rather than silently shipping unreadable output.

## Step 1: Pick the format mode and lock the canvas

The same evidence needs a different density depending on how it will be consumed. Choose one mode before placing anything, and see [references/charts-and-layouts.md](./references/charts-and-layouts.md) for exact 16:9 canvas dimensions, safe margins, minimum font sizes, and HTML-to-PDF print rules.

### Live presentation deck

Follow Assertion-Evidence design and the three-second glance test: pair a concise sentence headline (the assertion) with one focal chart, metric, or diagram (the evidence). Keep on-slide text sparse and readable from the back of a room, and move caveats, full explanations, and talking points into speaker notes.

### Reading deck (sent without a presenter)

Every content slide must stand on its own using one locked consulting anatomy:

- A section tracker and page number along the top edge
- A full-sentence action title in a fixed top-left position
- A short left-aligned evidence column beside one proving chart or table
- A takeaway or next-step line near the bottom
- A source line in the bottom-left corner

### Full-page report (HTML, PDF, or document)

Open with a standalone executive summary page before any table of contents so a reader who stops after page one still gets the answer. Lead with benchmarked KPI callout blocks, use scannable tables and single-takeaway exhibits in the body, and push raw data and methodology to an appendix.

## Step 2: Eliminate AI visual failure modes

AI-generated decks and reports fail in predictable ways. Check for every one of these patterns and remove it before styling anything else.

### Forced three-card grids

Never default to three equal cards for every list. Count the real items first, then pick the layout built for that count: one focal visual, two side-by-side columns for contrast, three columns only when there are exactly three items, a 2x2 grid for four items, and a clean table or structured list for five or more.

### Boxitis

Putting borders, drop shadows, and colored left accent stripes around every text block creates visual noise and shrinks usable space. Group related items using Gestalt proximity, shared alignment, and whitespace first. Use a light border or subtle background tint only when two adjacent regions would otherwise blur together.

### Bare KPI cards

A raw big number with a one-word label communicates nothing. Every KPI callout requires four elements: the value with its unit, a clear label, the timeframe, and a benchmark or delta (prior period, target, or baseline). If source data has no benchmark, note that it is missing rather than inventing one.

### Default AI palettes and decorative filler

Skip purple-to-blue gradients, meaningless icons (lightbulbs, gears, rockets, shields), generic 3D or stock illustrations, and centered body paragraphs. Centering belongs only on short cover titles or isolated single numbers.

### Silent overflow, clipping, and broken pagination

Never shrink fonts to cram overflowing text into a box; cut the copy or split the slide or section instead. Check every rendered output for clipped labels, overlapping axis ticks, uneven card bottoms, muted grey text on tinted cards that fails contrast, and PDF page breaks that slice charts, cards, or table rows in half.

## Step 3: Lock typography, spacing, color, and rhythm

### Typography

Use one or two fonts at most and three or four fixed text sizes: action title, section or callout, body, and source or footnote. Lock the headline size and exact top-left coordinates on every slide so titles never jump as the reader advances. In reports, keep body lines between 45 and 90 characters with 120% to 145% line spacing. Use tabular lining figures (`font-variant-numeric: tabular-nums`) in every table and KPI block so digits align cleanly down columns. Never underline body text (reserve underlines for links) and never set full paragraphs in all caps.

### Spacing and alignment

Build layouts on an 8pt spacing scale with consistent margins on every slide or page. Left-align all body copy to a fixed grid. Sparse slides should not stretch text to fill empty space, and dense slides should never push content into the margins.

### Color and contrast

Apply 60-30-10 restraint: a neutral canvas (white or light off-white), dark neutral text, and one accent color reserved strictly for the data point, bar, or takeaway that proves the headline. If the accent appears everywhere, it highlights nothing. Meet WCAG 2.1 AA contrast minimums: at least 4.5:1 for normal text and 3:1 for large text and chart or UI elements. When a chart needs multiple categorical series, use a colorblind-safe palette such as Okabe-Ito (listed in the reference file) and pair color with direct labels or up and down markers so meaning never relies on red versus green alone.

### Deck rhythm

Across a deck, never place three identical layouts or three text-only slides in a row. Change the layout when the type of evidence changes, not for decoration.

## Step 4: Enforce chart integrity and scannable tables

See [references/charts-and-layouts.md](./references/charts-and-layouts.md) for the full chart-selection table, scale integrity rules, Okabe-Ito hex codes, layout blueprints, and CSS print specifications.

### Chart selection and honest scales

Choose the chart by the data relationship: a line chart for change over time, a sorted horizontal bar chart for ranking, a bullet graph or diverging bar for actual versus target, a waterfall for bridges, a 100% stacked bar instead of a pie chart with four or more slices, and a scatterplot for correlation. When five or more series would tangle into a spaghetti line chart, split them into small multiples on a shared scale.

Bar and area charts encode magnitude by length and area, so their value axis must start at zero. Line charts may use a non-zero baseline only when small fluctuations are the point and the axis range or break is clearly labeled. Avoid dual y-axes, which let arbitrary scale choices imply fake correlations; use aligned small multiples or indexed percent-change lines instead.

### Preattentive focus, provenance, and tables

Set context series in neutral grey and highlight only the proving bar, line, or point in the accent color. Label values directly on bars, lines, and points instead of forcing the reader's eyes back and forth to a separate legend. Remove 3D effects, chart borders, drop shadows, and heavy gridlines.

Every chart and table needs explicit units, a timeframe, and a bottom-left source line (`Source: [name], [date or period].`). Never invent, smooth, or estimate missing values; mark gaps as missing.

Format tables for fast scanning: left-align text, right-align numbers, use tabular numerals with consistent decimal precision down each column, bold only headers and totals, and separate rows with light horizontal rules instead of full grid boxes.

## Before and after

Before: Source data shows Q3 support tickets across six categories, with billing questions at 38% (the largest share). The draft renders a 3D pie chart with six slices and a right-hand legend titled "Q3 Support Tickets."

After: A sorted horizontal bar chart titled "Billing questions drove 38% of Q3 support tickets," with direct percentage labels on all six bars, neutral grey for the other five categories, one accent bar for billing, and a bottom-left source line.

Before: A slide titled "Q3 Performance Overview" uses three bordered, drop-shadowed cards with rocket and gear icons and centered paragraphs to hold two key findings and one chart.

After: A slide with a full-sentence action title stating the Q3 takeaway, a left-aligned two-point evidence column beside the proving chart on an open grid with zero card borders or decorative icons, and a bottom-left source line.

Before: Source data shows October 2026 monthly recurring revenue of $420K, up 12% from September 2026 ($375K). The draft renders a tinted card showing only "$420K" above the muted grey word "Revenue."

After: A high-contrast KPI block displaying "$420K" in dark tabular numerals, labeled "Monthly recurring revenue," dated "October 2026," with "+12% vs. Sep 2026 ($375K)" directly underneath. If source data includes no prior period, the comparison line reads "Benchmark: not provided" rather than inventing a delta.

## Step 5: Pre-delivery visual QA check

Run all eight gates on the rendered output (slides, screenshots, or exported PDF) before delivering (skip gate 8 if no brand file or base template was supplied):

1. Format and canvas. Does the density match the chosen mode (live deck, reading deck, or report), and do live slides pass the three-second glance test?
2. AI failure modes and overflow. Are forced three-card grids, boxitis, decorative icons, gradients, centered paragraphs, clipped labels, uneven card bottoms, and split PDF page breaks eliminated?
3. Typography and alignment. Are fonts, sizes, locked headline positions, 45 to 90 character report line lengths, 120% to 145% line spacing, and tabular numerals enforced on a consistent 8pt grid?
4. Color and accessibility. Is the accent color reserved for emphasis, does all text meet 4.5:1 (or 3:1 for large text and graphics), and is meaning readable without relying on red/green alone?
5. Chart integrity. Do all bar and area charts start at zero, are dual y-axes and spaghetti charts avoided, and are direct labels, greyed context series, and clean de-cluttering applied?
6. KPIs, tables, and provenance. Does every KPI show value, unit, label, timeframe, and benchmark, do tables right-align tabular numbers, and does every exhibit carry units, timeframe, and a source line with zero invented data?
7. Deck rhythm. Are there zero runs of three identical layouts or three text-only slides in a row?
8. Brand and template consistency (if supplied). When a `brand-guidelines.md` file or base template was provided, are its masters, styles, fonts, colors, logos, and chart palette applied cleanly without breaking contrast, 60-30-10 restraint, or clipping guardrails?

Maintained by [Treanor Digital](https://www.treanordigital.com).
