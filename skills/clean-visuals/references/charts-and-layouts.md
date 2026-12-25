# Charts and layouts reference

Companion reference for the [clean-visuals](../SKILL.md) skill. Use these concrete specifications when selecting charts, sizing slide canvases and reports, choosing chart palettes, and formatting HTML-to-PDF reports. Render commands, file validity, Word report rules, and the QA record live in [qa-and-file-handoff.md](./qa-and-file-handoff.md). The canonical visual checklist is the eight gates in `SKILL.md` Step 5.

## 1. Chart selection by data relationship

Start from the question the exhibit must answer, then pick the chart. This table adapts the Financial Times Visual Vocabulary and Stephen Few's business-graphics standards.

| Data relationship | Best chart | When to use | What to avoid |
| --- | --- | --- | --- |
| Change over time | Line chart | Showing a trend across dates or periods for 1 to 4 series | Bar charts for long time series; heavy smoothing that hides spikes |
| Multi-series trend (5+ series) | Small multiples (panel of aligned line charts) | Comparing 5 or more categories over time on a shared y-axis scale | Spaghetti line charts with 5 or more crossing lines |
| Ranking | Sorted horizontal bar chart | Comparing categories by value, especially with long category names | Alphabetical sorting; vertical bars with rotated or diagonal labels |
| Magnitude | Bar or column chart, dot plot | Comparing sizes across a few groups or before-and-after values | 3D bars; truncated baselines that do not start at zero |
| Actual vs. target | Bullet graph (Stephen Few), diverging bar | Showing performance against a target plus qualitative ranges (poor, fair, good) | Speedometer gauges and radial dials that waste space and obscure precision |
| Part to whole | 100% stacked bar, sorted bar chart | Showing how a total splits into shares across categories or periods | Pie or donut charts with 4 or more slices; multiple pies side by side |
| Deviation or bridge | Waterfall chart, diverging bar chart | Showing variance from budget or how a start value moves to an end value | Line charts for unordered category variance; unlabeled subtotal bars |
| Correlation | Scatterplot | Showing whether two numeric measures move together across observations | Implying causation in the title; trend lines fitted to tiny samples |
| Distribution | Histogram, box plot, strip plot | Showing spread, skew, clusters, or outliers across a population | A single average that hides a bimodal spread or extreme outliers |
| Flow | Sankey or alluvial diagram | Showing volume moving across stages, funnels, or categories | Diagrams with many tiny, unreadable streams |

If the exhibit only communicates one or two numbers, skip the chart and use a benchmarked KPI callout block instead.

## 2. Chart integrity and scale rules

Honest scales protect credibility. Check these four rules on every chart:

Zero baseline for length and area. Bar, column, stacked bar, and area charts encode magnitude visually through bar length or shaded area. Cutting the axis at a non-zero number exaggerates small differences (Edward Tufte's lie factor). Always start bar and area value axes at zero.

Non-zero baseline for line charts. Line charts encode position rather than bar length, so a non-zero y-axis is acceptable when small movements matter (for example, interest rates or retention percentages). When using a non-zero baseline, keep the axis labels prominent and add a brief note or clear scale indicator so readers see the zoom immediately.

No dual y-axes. Plotting two different units on left and right y-axes lets arbitrary scale stretching make unrelated lines look correlated or make crossings look meaningful. Replace dual-axis charts with two vertically stacked small multiples sharing the same x-axis, or index both series to 100 at the start date to compare percent change directly.

Direct labeling and data-ink ratio. Place series names at the end of lines and numeric values on or beside bars so readers do not bounce between the plot and a legend. Strip chart borders, background fills, 3D extrusion, drop shadows, redundant tick marks, and heavy gridlines. Keep only faint horizontal or vertical gridlines when exact value lookup matters.

## 3. Canvas, typography, and density specifications

Use these numeric defaults so slides and reports stay legible across screens, projectors, and printed PDFs. When content overflows these limits, cut words or split the slide rather than shrinking type.

| Specification | Live presentation deck | Reading deck (sent alone) | Full-page report (HTML/PDF) |
| --- | --- | --- | --- |
| Canvas / page size | 16:9 (`13.33 x 7.5 in` or `1920 x 1080 px`) | 16:9 (`13.33 x 7.5 in` or `1920 x 1080 px`) | Letter (`8.5 x 11 in`) or A4 (`210 x 297 mm`) |
| Safe outer margins | `0.6 in` (`80 px`) minimum all sides | `0.5 in` (`64 px`) sides; top/bottom bands for tracker and source | `0.75 in` to `1.0 in` (`18 mm` to `25 mm`) on all sides |
| Action title size | `28 to 36 pt` (locked top-left position) | `20 to 24 pt` (locked top-left position) | `20 to 26 pt` document title; `14 to 18 pt` section headings |
| Body text size | `20 to 24 pt` minimum (short phrases only) | `12 to 14 pt` minimum | `10 to 12 pt` print; `15 to 18 px` screen |
| Source / footnote size | `12 to 14 pt` | `9 to 10 pt` | `8.5 to 9.5 pt` |
| Line length (Butterick) | Short scannable lines (under 60 chars) | `45 to 75 characters` per column | `45 to 90 characters` per line (never full-width 130-char lines) |
| Line spacing (leading) | `120% to 135%` | `125% to 140%` | `120% to 145%` of body size |
| Spacing scale | `8 pt` / `8 px` multiples (`8, 16, 24, 32, 48`) | `8 pt` / `8 px` multiples | `8 pt` / `8 px` multiples |
| Numeric figures | Tabular lining numerals on KPIs and axes | `font-variant-numeric: tabular-nums` | `font-variant-numeric: tabular-nums` |

Word reports (`.docx`) use the Full-page report column: US Letter unless A4 is requested, `0.75 in` to `1.0 in` margins, real heading styles, and the same body, source, and line-length ranges. Confirm the page size after the file is written, because Word libraries often default to A4. Full Word rules are in [qa-and-file-handoff.md](./qa-and-file-handoff.md).

Slide decks use `13.33 x 7.5 in`. Confirm the library did not default to a smaller 16:9 canvas before placing elements. See the canvas trap in [qa-and-file-handoff.md](./qa-and-file-handoff.md).

Typographic guardrails from Matthew Butterick's Practical Typography: never underline body text (underlines signal hyperlinks), never set multi-line paragraphs in ALL CAPS (all caps belong only on short labels under one line, with 5% to 12% extra letterspacing), and use bold or italic sparingly, never both together.

## 4. Color, contrast, and chart palettes

Follow 60-30-10 restraint: roughly 60% neutral background (white or light off-white), 30% neutral structure and dark text, and 10% or less accent color reserved for the proving data point or primary callout.

WCAG 2.1 AA contrast minimums:
- Normal body text (under 18 pt regular or 14 pt bold): at least `4.5:1` against its background.
- Large text (18 pt+ regular or 14 pt+ bold): at least `3.0:1`.
- Graphical objects and UI components (chart bars, lines, scatter points, active borders): at least `3.0:1` against adjacent background colors.
- Watch out for muted grey text on light grey or tinted KPI cards, which is one of the most common contrast failures in AI-generated reports.

Default categorical palette. The colors differ in lightness as well as hue. In simulated color blindness, all five stay distinguishable. In grayscale, only the first three do. Every color meets `3:1` for graphics on white and on the `#F8FAFC` tint. Contrast ratios use the WCAG formula. Lightness is CIE L*, from 0 (black) to 100 (white).

| Order | Color name | Hex code | Contrast on white | Contrast on `#F8FAFC` | Lightness | Recommended role |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Blue | `#005A8D` | `7.38:1` | `7.05:1` | 36 | Primary accent or first series |
| 2 | Vermilion | `#D55E00` | `3.87:1` | `3.70:1` | 54 | High-emphasis contrast (graphics and large text only) |
| 3 | Dark green | `#173931` | `12.60:1` | `12.05:1` | 21 | Third series |
| 4 | Purple | `#B452C3` | `4.25:1` | `4.07:1` | 52 | Fourth series (graphics and large text only) |
| 5 | Dark gold | `#5B4605` | `9.04:1` | `8.64:1` | 31 | Fifth series |
| Context | Context grey | `#8490A0` | `3.24:1` | `3.10:1` | 59 | Context or baseline series (graphics only) |
| Reference | Black | `#000000` | `21.00:1` | `20.07:1` | 0 | Target or reference line |

Set value labels, series names, and axis text in dark neutral (`#0F172A` or `#475569`), not in the series color. Vermilion, purple, and context grey do not meet `4.5:1` for small text.

Color alone is never enough, so label series directly. In grayscale, blue and dark gold look nearly the same, and so do vermilion and purple. If a chart with four or five series may be printed or photocopied without color, give each series its own line style, marker, or pattern, or split the chart into small multiples. In stacked bars and other charts where fills touch, put a 1 to 2 px white line between segments.

Do not darken or lighten these colors to one shared contrast ratio. That gives every series the same lightness, which makes them merge in grayscale and for colorblind readers. If you replace a color, check the new set in grayscale and in a color blindness simulator.

Recommended subsets: for one highlighted series use Blue (`#005A8D`) against context grey (`#8490A0`). For 2 series use Blue and Vermilion (`#D55E00`). For 3 series add Dark green (`#173931`). Keep categorical charts to 5 or fewer distinct colors and group the remaining minor categories into "Other" in context grey.

## 5. Layouts by item count and Gestalt grouping

Count the real items before choosing a layout, and let Gestalt proximity (tight spacing inside a group, generous spacing between groups) replace unnecessary boxes and borders.

| Items | Layout | Notes |
| --- | --- | --- |
| 1 focal point | One large chart, benchmarked KPI, quote, or diagram under the action title | Give the focal point 60% to 75% of the slide; cap supporting text at 1 to 2 lines |
| 2 items | Side-by-side two-column contrast | Use for before vs. after, option A vs. B, or problem vs. fix; mirror the structure in both columns |
| 3 items | Three equal columns or a numbered horizontal sequence | Use only when there are genuinely 3 items; align top and bottom edges across all three |
| 4 items | 2x2 grid | Works for four priorities, stages, or quadrants; give each cell a short bold heading and equal row height |
| 5 or more items | Clean scannable table or structured list | Sort by value or priority; tables scan far faster than 5+ tiny cards |
| KPI summary | Horizontal row of 3 to 4 KPI callout blocks | Every block must include: (1) value + unit, (2) plain label, (3) timeframe, (4) benchmark or delta. Highlight only the KPI that proves the headline |

## 6. HTML-to-PDF print and export rules

Most broken AI-generated PDF reports come from missing print CSS rather than bad content. Include these rules in any HTML template meant for PDF export:

```css
@page {
  size: letter;
  margin: 0.75in;
}

@media print {
  * {
    -webkit-print-color-adjust: exact;
    print-color-adjust: exact;
  }

  /* Keep charts, KPI rows, callouts, and individual table rows intact */
  .exhibit,
  .kpi-row,
  .callout,
  figure,
  tr {
    break-inside: avoid;
    page-break-inside: avoid;
  }

  /* Never strand a heading alone at the bottom of a page */
  h1, h2, h3, h4 {
    break-after: avoid;
    page-break-after: avoid;
  }

  /* Avoid single-line orphans and widows in paragraphs */
  p {
    orphans: 3;
    widows: 3;
  }

  /* Repeat column headers when long tables span multiple pages */
  thead {
    display: table-header-group;
  }

  /* Force clean page breaks only for intentional cover or exec-summary splits */
  .page-break-after {
    break-after: page;
  }
}
```

Watch two common print traps:
- Do not put one-time summary totals in `<tfoot>`, because print engines repeat `tfoot` at the bottom of every page of a multi-page table. Place final totals in the last `<tbody>` row with a bold top rule.
- `break-inside: avoid` cannot save a single container taller than one printed page. Keep individual charts and cards well under one page height so they move cleanly instead of splitting mid-graphic.

Export HTML to PDF with a headless browser, then inspect the PDF page images. The on-screen browser view is not the delivery check. Create the output folder first. Prefix the Chrome CLI with `timeout 60` so a hang fails fast. If the CLI hangs, use the Playwright fallback in [qa-and-file-handoff.md](./qa-and-file-handoff.md). Example:

```bash
mkdir -p ./qa-render
timeout 60 google-chrome --headless --disable-gpu --user-data-dir=/tmp/chrome-pdf-profile --no-pdf-header-footer --print-to-pdf=report.pdf report.html
pdftoppm -jpeg -r 150 report.pdf ./qa-render/page
```

Full render, validity, and re-verify steps are in [qa-and-file-handoff.md](./qa-and-file-handoff.md).

## 7. Rendered inspection

The canonical pre-delivery checklist is the eight gates in `SKILL.md` Step 5. Do not run a second, slightly different list from this file. After rendering every page to an image, inspect those images against those gates, including the print rules in section 6 for HTML and PDF reports.
