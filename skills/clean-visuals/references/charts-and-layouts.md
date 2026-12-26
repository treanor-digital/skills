# Charts, type, color, and print

Companion to [SKILL.md](../SKILL.md).

## 1. Pick the chart by the question

| Question | Use | Avoid |
| --- | --- | --- |
| How did it change over time? | Line; columns for a few periods | Smoothing that hides spikes |
| How do 5 or more series change? | Small multiples on one shared scale | A tangle of lines |
| Which is biggest? | Sorted horizontal bars | Alphabetical order, slanted labels |
| Are we at target? | Bullet graph or diverging bar | Gauges |
| What makes up the total? | Stacked or sorted bars | Pies with 4 or more slices |
| What moved the total? | Waterfall | Unlabeled subtotals |
| Do two measures move together? | Scatterplot | A title that claims cause |
| How spread out is it? | Histogram or box plot | A lone average |
| Where does volume go? | Sankey or funnel | Many tiny streams |

If the message is one or two numbers, use a headline number instead of a chart. To compare two units, stack two charts on one x-axis, or index both to 100.

## 2. Sizes

| | Live deck | Reading deck | Report (HTML, PDF, Word) |
| --- | --- | --- | --- |
| Page | `13.33 x 7.5 in` | `13.33 x 7.5 in` | US Letter |
| Margins | `0.6 in` or more | `0.5 in` or more | `0.75` to `1 in` |
| Title | 28 to 36 pt | 24 to 32 pt; opening slide up to 40 pt | 20 to 26 pt; sections 14 to 18 pt |
| Key number or phrase | 48 pt or more | 28 to 54 pt | 20 to 32 pt |
| Body | 20 to 24 pt | 14 to 18 pt | 10 to 12 pt |
| Source line | 12 to 14 pt | 9 to 10 pt | 8.5 to 9.5 pt |

Keep report lines to 45 to 90 characters with 120% to 145% line spacing. These are ranges to design in, not targets to shrink to. Installed families that work well without a brand font include Avenir Next or Helvetica Neue on macOS and Aptos or Segoe UI on Windows. Use one or two fonts, steps of 8 for spacing, and `font-variant-numeric: tabular-nums` for numbers. On a different canvas, scale all of these in proportion.

## 3. Default palette

Use the brand palette when there is one. Otherwise:

| Order | Color | Contrast on white | Lightness | Use |
| --- | --- | --- | --- | --- |
| 1 | Blue `#005A8D` | 7.38:1 | 36 | Main accent |
| 2 | Vermilion `#D55E00` | 3.87:1 | 54 | Second accent; non-text graphics, bars, and lines only |
| 3 | Dark green `#173931` | 12.60:1 | 21 | Third series |
| 4 | Purple `#B452C3` | 4.25:1 | 52 | Fourth series; non-text graphics, bars, and lines only |
| 5 | Dark gold `#5B4605` | 9.04:1 | 31 | Fifth series |
| Context | Grey `#8490A0` | 3.24:1 | 59 | Muted series; non-text graphics, bars, and lines only |

Text is `#0F172A`, or `#475569` for source lines. Any series color or context grey used for text or data labels must meet `4.5:1` contrast. Use the body text color or `#64748B` (`4.76:1`) for text and labels. Keep sub-4.5:1 colors such as `#8490A0`, `#D55E00`, and `#B452C3` strictly for non-text graphics, bars, and lines.

All five colors stay apart in simulated color blindness. In grayscale only the first three do, so add line styles, markers, or patterns if a chart with more series may be printed without color. Put a 1 to 2 px white line between touching segments. If you swap a color, keep the lightness values apart.

## 4. HTML for print

```css
@page { size: letter; margin: 0.75in; }
@media print {
  * { print-color-adjust: exact; -webkit-print-color-adjust: exact; }
  figure, .callout, .kpi-row, tr { break-inside: avoid; }
  h1, h2, h3, h4 { break-after: avoid; }
  p { orphans: 3; widows: 3; }
  thead { display: table-header-group; }
}
```

For an HTML slide deck, use `@page { size: 13.333in 7.5in; margin: 0; }`, give each slide exactly that size with `overflow: hidden` and `break-after: page`, and confirm the PDF page count equals the slide count. Hidden overflow clips without warning, so check the bottom of every slide.

- `break-inside: avoid` cannot save a block taller than the page.
- Put final totals in the last `tbody` row, because `tfoot` repeats on every page.

Maintained by [Treanor Digital](https://www.treanordigital.com).
