# QA and file handoff reference

Companion reference for the [clean-visuals](../SKILL.md) skill. Use these commands and format rules when building the file, rendering it for inspection, checking package validity, and recording the QA result. Design rules stay in `SKILL.md` and [charts-and-layouts.md](./charts-and-layouts.md).

## 1. Format-skill handoff

`clean-visuals` decides hierarchy, type, color, chart integrity, and whether the rendered page is clean. It does not replace a format skill.

When a matching skill is installed, hand off file mechanics:

| Deliverable | Design owner | File mechanics |
| --- | --- | --- |
| Slide deck (`.pptx`) | `clean-visuals` | Matching `pptx` skill, when installed |
| Word report (`.docx`) | `clean-visuals` | Matching `docx` skill, when installed |
| PDF processing (merge, split, forms, OCR) | `clean-visuals` for visual QA of pages | Matching `pdf` skill, when installed |
| Google Docs or Slides | `clean-visuals` | Google connector or Google Workspace skill, when available |
| Spreadsheet (`.xlsx`) | Out of scope, except charts shown as exhibits | Dedicated spreadsheet tooling, or a matching `xlsx` skill |

If no format skill is installed, still build a valid file with the tools already in the environment, then run the fallback checks in section 4.

## 2. Silent layout traps

Confirm these before placing content. They change the rendered result even when the design rules are otherwise correct.

### Slide canvas

This skill sizes 16:9 decks at `13.33 x 7.5 in` (or `1920 x 1080 px`). Some slide libraries default to a smaller 16:9 canvas (`10 x 5.625 in`, often named `LAYOUT_16x9` in `pptxgenjs`). Coordinates written for the wide canvas then fall off the slide.

- Set the wide layout (`LAYOUT_WIDE` in `pptxgenjs`, or the template's actual size).
- After creating the file, read the real slide width and height and confirm they match the canvas you designed for.
- If the template uses a different size, follow the template and rescale margins and type to that canvas.

### Page size

Word libraries often default to A4. Unless the user or template asks for A4, set US Letter (`8.5 x 11 in`) and confirm the page size after the file is written. HTML-to-PDF reports follow the same default: Letter, with A4 only when requested.

### Fonts

A brand font that is not installed in the render environment will be substituted. Substitution changes character widths, so a slide that looks fine in the editor can overflow in LibreOffice, and a LibreOffice preview can overflow even when the client's PowerPoint would not.

- List installed families with `fc-list : family`. On macOS, `fc-list` is often missing; use `system_profiler SPFontsDataType` or confirm the font file is installed.
- If the brand font (for example Inter) is missing, install it when the environment allows, or switch to a fallback that is installed and note the change.
- When substitution is likely, leave extra slack in text boxes (about 10% unused width) and re-check overflow on the rendered images.
- Record the fonts actually used in the QA record.

## 3. Render for visual inspection

Inspect exported page or slide images. The editor canvas and the on-screen browser view are not the delivery check.

### Slide decks and Word documents

Convert to PDF with headless LibreOffice, then rasterize every page:

```bash
mkdir -p ./qa-render
soffice --headless --convert-to pdf --outdir ./qa-render deck.pptx
pdftoppm -jpeg -r 150 ./qa-render/deck.pdf ./qa-render/slide
```

Use the same pair for a `.docx` report. Open every JPEG. Do not sample a few pages.

If `soffice` is not on `PATH`, try `libreoffice --headless --convert-to pdf`. On macOS, LibreOffice is usually `/Applications/LibreOffice.app/Contents/MacOS/soffice`. If neither is available, record that visual QA of the Office file could not be completed and do not claim the gates passed.

If `pdftoppm` is missing, use any installed PDF rasterizer (PyMuPDF, or ImageMagick with Ghostscript), or open the PDF pages directly when the agent can view PDFs. `pdftoppm` ships with Poppler (`brew install poppler` on macOS, `apt install poppler-utils` on Debian or Ubuntu). If no page image can be viewed at all, record that visual QA could not be completed and do not claim the gates passed.

### HTML reports

Export with a headless browser, then rasterize the PDF:

```bash
mkdir -p ./qa-render
timeout 60 google-chrome --headless --disable-gpu --user-data-dir=/tmp/chrome-pdf-profile --no-pdf-header-footer --print-to-pdf=report.pdf report.html
pdftoppm -jpeg -r 150 report.pdf ./qa-render/page
```

`chromium` or `chromium-browser` can replace `google-chrome` when that is the installed binary. On macOS, Chrome is usually `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`. A fresh `--user-data-dir` keeps print-to-PDF from attaching to an already running browser. `timeout 60` makes a hung CLI fail fast. If bare headless Chrome CLI hangs in a Linux sandbox, use Playwright (or Puppeteer) as the fallback:

```javascript
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('file:///absolute/path/to/report.html', { waitUntil: 'networkidle' });
  await page.pdf({ path: 'report.pdf', format: 'Letter', printBackground: true });
  await browser.close();
})();
```

Include the print CSS in [charts-and-layouts.md](./charts-and-layouts.md) before export. Inspect the PDF page images, not the live browser layout.

### Existing PDFs

```bash
mkdir -p ./qa-render
pdftoppm -jpeg -r 150 report.pdf ./qa-render/page
```

### After a fix

Regenerate the PDF from the edited source before rasterizing again. Re-render every changed page and any later page whose breaks may have moved. A full clean pass of every page is required before delivery.

## 4. File validity and placeholder scan

### Validity

A file can convert in LibreOffice and still fail in PowerPoint or Word. Prefer the matching format skill's validator when it is installed. For a file edited from a template, run that validator against the original as well.

Fallback when no format skill is installed:

1. Confirm the file is a zip archive (`unzip -t file.pptx` or `unzip -t file.docx`).
2. For `.pptx`, confirm `[Content_Types].xml`, `_rels/.rels`, and `ppt/presentation.xml` exist, and that each `ppt/slides/slideN.xml` parses as XML (`python3 -c` with `zipfile` and `xml.etree.ElementTree`, or `xmllint` if installed).
3. For `.docx`, confirm `[Content_Types].xml`, `_rels/.rels`, and `word/document.xml` exist and parse as XML.
4. Convert with LibreOffice and confirm the conversion finishes without an error.

If a strict validator is installed, run it: the Open XML SDK `OpenXmlValidator`, or `officeotron` when present. If no strict validator is available, record `File validity: skipped` for strict OOXML validation and give the reason. Do not mark File validity as `pass` from the zip and XML fallback alone. Record fallback validity as weaker than a format-skill validator. A clean LibreOffice render is not proof the Office file is valid.

JS slide generators can emit invalid bullet-size percentage attributes when using native bullet flags. When a strict validator is available, run it, repair, and re-validate, alongside bounding-box overlap checks.

Programmatic `.docx` builders often trip strict OOXML validators on `w:tcPr` child order (`tcBorders`, `shd`, `tcMar`) and border and margin side order (`top`, `left`, `bottom`, `right`), even when the file opens in LibreOffice. See the Word report rules below.

### Placeholders

Run `scripts/check_deliverable.py` first (see `SKILL.md` Step 5). It covers slide bodies, notes, headers, footers, and footnotes, but not slide masters or layouts, where prompt text is normal. Use the list below when the script cannot run or cannot read the format.

Extract visible text (`pandoc` if available, otherwise unzip the slide or document XML and strip tags) and search for leftover template language. The scan is case-insensitive. Scan slide bodies, slide notes, headers, and footers.

- `Click to add title`, `Click to add subtitle`, `Click to add text`
- whole-word `lorem` and `ipsum` (do not flag longer words that merely contain those letters)
- `TODO`, `[insert`
- Unreplaced tokens such as `{{title}}`, `{{company}}`, and template leftovers `[Company]` or `[Date]` when a real value was expected
- Dummy strings such as whole-word `xxx`
- Literal footnote syntax such as `[^1]`, except in Markdown output
- Raw research tags in a finished deliverable (`not found after searching`, `access-limited`, `conflicting sources`, `not checked`, `[N URLs, 1 origin]`). Restate these in plain language, including in the References block. Do not delete the gap they mark

Do not flag benign bracketed labels that are real content. Any true leftover placeholder is a Critical defect. Replace it with real content or delete the unused placeholder, then re-render. Literal footnote syntax and raw research tags are High. Convert or restate them, then re-render.

## 5. Word report rules

Apply these when the deliverable is a `.docx` report. The same KPI, table, chart, and source-line rules from `SKILL.md` still apply.

- Page: US Letter, `0.75 in` to `1.0 in` margins on all sides, unless the template or user specifies otherwise.
- Headings: use real heading styles (`Heading 1`, `Heading 2`, `Heading 3`). Do not fake headings with manual bold, size, or color alone.
- Keep with next: keep each heading with the paragraph or exhibit that follows it so a heading is never stranded at the bottom of a page.
- Header and footer: include a running header or footer with the document title or client name, the date, and page numbers.
- Tables: repeat the header row when a table crosses a page break. Right-align numbers, use consistent decimals, and keep source lines with the table.
- Images and charts: size them to the content width. Do not let a figure overflow the margins or split across pages.
- Body: one or two fonts, 10 to 12 pt body type, 45 to 90 character line length where the layout allows, and the same 60-30-10 color restraint as other reports.
- OOXML table markup: keep `w:tcPr` children in schema order (`tcBorders`, then `shd`, then `tcMar`), and write border and margin sides as `top`, `left`, `bottom`, `right`. Strict validators flag the wrong order even when LibreOffice opens the file. Set cell shading with `w:val="clear"` and the color in `w:fill`. `clear` is a valid and expected value. Do not use `w:val="solid"`, which can render the cell black. Re-validate after any repair.

## 6. Google Docs and Slides rules

Apply these when the deliverable is a native Google file. The same design, KPI, table, chart, and source-line rules still apply.

- Canvas: read the presentation's actual page size before placing anything. A 16:9 Google deck is often `10 x 5.625 in`, not `13.33 x 7.5 in`. On that canvas, multiply this skill's positions, margins, and type sizes by 0.75 so they keep the same proportions.
- Page setup: confirm US Letter and the margins in Docs. The default can follow the account's region.
- Styles: use the Title, Heading, and Normal text styles in Docs, and the layout's title and body placeholders in Slides. Do not fake headings with bold.
- Charts: build the chart in Google Sheets and insert it linked, so the numbers can be traced and updated. Check that people who receive the file are meant to see the linked sheet. If they are not, insert the chart unlinked, which makes it an image, and note that in the QA record.
- Tables: use real tables with a pinned header row in Docs.
- Footnotes: use real Docs footnotes. Slides has none, so use superscript numbers and a source line or a references slide.
- Alt text: set it on every chart and meaningful image.
- Rendering: export the file to PDF, rasterize it, and inspect every page as in section 3. If the tool cannot export, inspect a thumbnail of every slide, or record that visual QA could not be completed. For the mechanical check, export a `.docx` or `.pptx` copy and run the script on that.
- Access: do not change sharing settings or send the file unless the user asks.

## 7. QA record and audit output

Design mode leaves the gate-by-gate record shown in `SKILL.md` Step 5. Fill every line. Put the QA record in the chat reply or a separate sidecar note, never inside the client-facing deliverable file. Use `skipped` only for a gate that does not apply (gate 5 with no charts, gate 6 with no KPIs, tables, or charts, gate 7 when the output is not a deck, gate 8 with no brand file or template) or for a check the environment could not run, and say why.

Audit mode uses the severity-ranked shape in `SKILL.md` Modes. Render first, inspect every page, then list findings from Critical to Low. Do not rebuild the file in audit mode unless the user asks for a fix pass.

## 8. Inspection cues

These cues support the eight gates in `SKILL.md` Step 5. They are not a second checklist.

On every page image, look for clipped or overflowing text, overlapping elements, footer or source lines colliding with body content, numbers split from units across a line break, chart labels styled differently from chart to chart, title underlines, full-width accent bars, uneven gaps, content in the margins, and template decoration that shifted after text reflow. Compare neighboring slides for title position and chart label consistency, not only each slide in isolation.
