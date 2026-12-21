---
name: clean-visuals
description: Design executive slide decks, HTML and PDF reports, tables, and data visualizations with strict visual hierarchy, restrained color, and clear chart rules so AI-generated deliverables look sharp and human-crafted.
---

# Clean visuals

Use this skill when building or reviewing a slide deck, an HTML or PDF report, a document with tables, or any chart. It is the third pass, after [answer-first](../answer-first/SKILL.md) sets the structure and [human-prose](../human-prose/SKILL.md) polishes the wording. Structure decides what each slide or page says, wording decides how it reads, and this skill decides how it looks and what the reader's eye lands on first.

The working rule is simple: every visual element must carry meaning, and anything that is only decoration gets cut. The rules below draw on the Financial Times Visual Vocabulary, The Economist's chart standards, Cole Nussbaumer Knaflic's Storytelling with Data, and Edward Tufte's work on data graphics.

## Step 1: Pick the format mode first

The same content needs a different layout depending on whether someone presents it, someone reads it alone, or it runs to many pages. Decide the mode before placing anything.

Live presentation deck. The speaker carries the detail, so each slide pairs an action title with one focal chart, metric, or visual. Keep on-slide text minimal and move explanations, caveats, and talking points into the speaker notes.

Reading deck (sent without a presenter). The slides have to stand on their own, so use a fixed consulting anatomy on every content slide:

- A section tracker and page number along the top edge
- An action title that states the takeaway as a full sentence
- A short evidence column beside one proving chart or table
- A takeaway or next-step line near the bottom
- A source line in the bottom-left corner

Full-page report (HTML, PDF, or document). Open with a standalone executive summary page before any table of contents, so a reader who stops after one page still gets the answer. Use KPI callout blocks for the headline numbers, scannable tables for detail, and exhibits that each carry one takeaway. Push raw data and methodology to an appendix.

## Step 2: Remove AI-deck visual tells

AI-generated decks tend to repeat a few recognizable patterns. Check for each one and fix it.

Do not force every list into three cards. Count the real items first, then pick the layout built for that count. Two items work as a side-by-side contrast, four items fit a 2x2 grid, and five or more items read better as a clean table or structured list. Three cards are fine only when there are exactly three items.

Left-align body text on a fixed grid. Never center body paragraphs; centering is for short titles or single numbers at most.

Skip the default AI palettes (purple gradients and generic warm beige), meaningless decorative icons such as lightbulbs, gears, and rockets, colored accent stripes down the edge of every card, and generic 3D or stock imagery used as filler.

Never shrink fonts to squeeze overflowing text onto a slide. Cut the copy or split the slide instead.

## Step 3: Lock typography, spacing, and color

Typography. Use one or two fonts at most and three or four fixed text sizes: action title, section or callout, body, and source or footnote. Keep the headline size and position identical on every slide so titles never jump when the reader flips through.

Spacing. Keep generous margins and a consistent spacing rhythm between the headline, the body, and card edges. Sparse slides should not stretch their content to fill the space, and dense slides should not cram content to the edge. When a slide is too full, remove content rather than the margins.

Color. Follow 60-30-10 restraint. Use a neutral background (white or a light off-white), dark neutral text, and one accent color reserved strictly for the data point or takeaway that proves the headline. If the accent appears everywhere, it highlights nothing. Meet WCAG AA contrast for text, and pair color with clear labels or up and down markers so meaning never depends on color alone.

Rhythm. Across a deck, never place three identical layouts or three text-only slides in a row. Vary the layout when the content changes, not for its own sake.

## Step 4: Build honest, readable charts and tables

See [references/charts-and-layouts.md](./references/charts-and-layouts.md) for the full chart-selection decision table, layout blueprints by item count, density targets for each format mode, and table and KPI formatting specs.

Choose the chart by the data relationship. Use a line chart for change over time and a sorted horizontal bar chart for ranking. Replace pie charts with four or more slices with a 100% stacked bar or a sorted bar chart. Use a diverging bar or waterfall chart for bridges and deltas, and a scatterplot for correlation.

Grey out context series and highlight only the bar, line, or point that proves the headline in the accent color.

Label data directly on the chart instead of using a separate legend whenever possible. Remove 3D effects, heavy gridlines, chart borders, and redundant axis lines.

Every chart and table needs its units, its timeframe, and a source line in the bottom-left corner. Never invent or estimate missing numbers. If data is missing, ask for it or leave the gap marked as missing.

Format tables for scanning. Right-align numbers and left-align text. Use tabular figures and the same decimal precision down each column, bold only headers and totals, and separate rows with light horizontal rules instead of heavy grid boxes.

## Step 5: Pre-delivery visual QA check

Before delivering any deck, report, or chart, check all six gates:

1. Format mode. Does the layout match how the deliverable will be used (presented live, read alone, or read as a full report)?
2. AI visual tells. Are there any forced three-card layouts, centered body paragraphs, purple gradients, decorative icons, card edge stripes, stock filler, or shrunken fonts?
3. Type, margins, and alignment. Are the fonts, sizes, headline position, and margins locked and consistent, with all body text aligned to the same grid?
4. Color and contrast. Is the accent color used only for emphasis, does all text meet WCAG AA contrast, and is meaning clear without relying on color?
5. Charts and tables. Does every chart have one takeaway, direct labels, units, timeframe, and a source line, with zero invented data?
6. Deck rhythm. Are there any runs of three identical layouts or three text-only slides in a row?

Maintained by [Treanor Digital](https://www.treanordigital.com).
