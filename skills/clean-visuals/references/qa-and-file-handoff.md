# Render, validate, and hand off

Companion to [SKILL.md](../SKILL.md).

## 1. Render every page

Word and PowerPoint:

```bash
mkdir -p qa-render
soffice --headless --convert-to pdf --outdir qa-render deck.pptx
pdftoppm -jpeg -r 150 qa-render/deck.pdf qa-render/page
```

HTML:

```bash
mkdir -p qa-render
google-chrome --headless --disable-gpu --user-data-dir="$(mktemp -d)" --no-pdf-header-footer --print-to-pdf=qa-render/report.pdf report.html
pdftoppm -jpeg -r 150 qa-render/report.pdf qa-render/page
```

- macOS paths: `/Applications/LibreOffice.app/Contents/MacOS/soffice` and `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`.
- `chromium` works in place of `google-chrome`. A fresh `--user-data-dir` stops it attaching to an open browser. If the command hangs after writing the PDF, stop it, or print with Playwright instead.
- `pdftoppm` comes with Poppler. Without it, use any PDF rasterizer, or open the PDF directly if you can view PDFs.
- If you cannot see the pages, say that visual QA was not done. Do not report it as passed.

After a fix, export again from the edited source. Recheck the changed pages and any page whose breaks may have moved.

## 2. Validate the file

A file that opens in LibreOffice can still fail in PowerPoint or Word. Run the format skill's validator when there is one, with the original template if you started from one.

Without a validator, check that the package unzips (`unzip -t`), that the main part exists (`ppt/presentation.xml` or `word/document.xml`), and that every XML part parses. Report that as a basic check, not a full validation.

Known causes of files that need repair:

- In `w:tcPr`, the children must be in order: `tcBorders`, `shd`, `tcMar`. Sides go `top`, `left`, `bottom`, `right`.
- Cell shading uses `w:val="clear"` with the color in `w:fill`. `solid` can turn the cell black.
- In PowerPoint charts, stacked bars cannot use outside-end data labels.

## 3. Scan by hand if the script cannot run

Search the visible text, notes, headers, and footers for:

- "Click to add," lorem ipsum, `TODO`, `[insert`, `{{...}}`, `[Company]`, `xxx`
- literal `[^1]` outside Markdown, and markers with no matching reference
- raw research tags, and `utm_` in links
- charts and images with no alt text

Then compare every number and quotation with the approved draft.

## 4. Word reports

Use real heading styles with keep-with-next, a header or footer with page numbers, repeating table header rows, and images sized to the text width.

## 5. Google Docs and Slides

- Build in the Google file itself when a connector or Google Workspace skill is available, instead of uploading a converted Office file.
- Read the presentation's page size first. On `10 x 5.625 in`, multiply this skill's sizes by 0.75.
- Use the built-in title and heading styles, and the layout's placeholders in Slides.
- Build charts in Google Sheets and insert them linked, if everyone who gets the file may see that sheet. Otherwise insert them unlinked, which makes them images, and say so.
- Docs has real footnotes. Slides does not, so use superscript numbers and a source line.
- Export to PDF for the page check, and to `.docx` or `.pptx` for the script. If you cannot export, inspect a thumbnail of every slide.
- Do not change sharing or send the file unless asked.

Maintained by [Treanor Digital](https://www.treanordigital.com).
