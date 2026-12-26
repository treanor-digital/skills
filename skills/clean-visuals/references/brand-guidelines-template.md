# Brand guidelines

Copy this template to `brand-guidelines.md` in your project root, beside the `clean-visuals` skill, or paste it into your prompt. Fill in only what matters and delete or leave blank any optional lines. When a section is left blank, `clean-visuals` falls back to clean neutral defaults and its default categorical chart palette.

## Brand identity

- Brand name: `[Company or team name]`
- Tagline or footer credit: `[Short footer line, e.g., Prepared by Acme Analytics]`
- Preferred canvas mode: `[Light default / Dark cover and divider slides only / Dark theme]`
- Dark theme note: `clean-visuals` defaults to a light canvas. If you require a dark theme, use light text on the dark background and recheck WCAG contrast (`4.5:1` normal text, `3:1` large text and graphics) on that dark canvas. Treat a full dark theme as optional and manual unless the brand file specifies the dark tokens.

## Base templates

Point to any existing template files you want the agent to build inside instead of starting from scratch. Leave blank any formats you do not use.

- Slide deck template (`.pptx`): `[e.g., ./templates/company-deck.pptx]`. For a Google Slides template, give the link if the deliverable is a Google file, or export it to `.pptx`. Export Keynote files to `.pptx` or PDF before this skill builds or audits them.
- Document or report template (`.docx`): `[e.g., ./templates/report-base.docx]`. For a Google Docs template, give the link if the deliverable is a Google file, or export it to `.docx`.
- HTML/PDF report shell (`.html` / `.css`): `[e.g., ./templates/report-shell.html]`
- Visual reference file (`.pdf`, sample deck, or screenshots): `[e.g., ./templates/sample-qbr.pdf]`

## Color palette

Keep the page mostly neutral, with dark text and one main accent for the answer or the data that proves it. Use the secondary accent only when it carries meaning. If a brand accent fails WCAG 2.1 AA contrast (`4.5:1` normal text, `3:1` large text and graphics) on your background, specify a darker text-safe shade below.

| Role | Hex code | Notes |
| --- | --- | --- |
| Primary background | `#FFFFFF` | Main slide or report canvas |
| Surface or subtle tint | `#F8FAFC` | Optional table header or callout tint |
| Primary text | `#0F172A` | Dark neutral body and headline text |
| Muted text | `#475569` | Sources, footnotes, axis labels (must pass 4.5:1 on background) |
| Primary brand accent | `[#005A8D]` | Used strictly to highlight the proving bar, line, or takeaway |
| Text-safe accent shade (optional) | `[Leave blank if unused]` | Darker shade if primary accent fails 4.5:1 for small text |
| Secondary accent (optional) | `[Leave blank if unused]` | Supporting emphasis only |
| Semantic positive | `[#007E5C]` | Pair with `+` or up arrow; never rely on color alone. Contrast `5.07:1` on white |
| Semantic negative | `[#B55000]` | Pair with `-` or down arrow; never rely on color alone. Contrast `5.11:1` on white |
| Semantic warning (optional) | `[#966700]` | Pair with explicit text label. Contrast `4.96:1` on white |

## Typography

Specify fonts that are installed on the machine that will render or open the file, and always list a fallback stack. A name such as Inter is fine only when that font is actually installed in the render environment (LibreOffice, the browser, or the client's PowerPoint or Word). If it is missing, the renderer substitutes another face and line breaks change. Note any font that must be installed before export. Keep tabular lining numerals (`font-variant-numeric: tabular-nums`) enabled for all tables and KPIs.

- Heading font: `[e.g., Inter, "Helvetica Neue", Arial, sans-serif]`
- Body font: `[e.g., Inter, "Helvetica Neue", Arial, sans-serif]`
- Monospace or data font (optional): `[e.g., "JetBrains Mono", ui-monospace, monospace]`
- Fonts that must be installed before render: `[e.g., Inter installed on the QA machine; otherwise fall back to Arial]`
- Weight and case rules: `[e.g., Semi-bold sentence-case headings; regular 400 body; never all-caps paragraphs]`

## Chart palette

List 2 to 5 series colors in order of priority, plus a muted grey for context series. If left blank, `clean-visuals` uses its default categorical palette. Every series color must meet at least `3:1` against white and `#F8FAFC`. Pick colors that differ in lightness as well as hue, so they stay apart in grayscale and for colorblind readers. Any series color or context grey used for text or data labels must meet `4.5:1` contrast. Use the body text color or `#64748B` (`4.76:1`) for text and labels. Keep sub-4.5:1 colors such as `#8490A0`, `#D55E00`, and `#B452C3` strictly for non-text graphics, bars, and lines.

- Context or baseline series (grey): `#8490A0` (contrast `3.24:1` on white, non-text graphics, bars, and lines only)
- Series 1 (primary proving series): `[#005A8D]` (`7.38:1` on white)
- Series 2: `[#D55E00]` (`3.87:1` on white, non-text graphics, bars, and lines only)
- Series 3: `[#173931]` (`12.60:1` on white)
- Series 4 (optional): `[#B452C3]` (`4.25:1` on white, non-text graphics, bars, and lines only)
- Series 5 (optional): `[#5B4605]` (`9.04:1` on white)

## Logo and mark rules

- Logo file path or URL: `[e.g., ./assets/logo-dark.svg (for light backgrounds), ./assets/logo-light.svg (for dark covers)]`
- Placement: `[e.g., Top-left on cover slide and small monochrome mark in bottom-right report footer]`
- Minimum clear space: `[e.g., Equal to the height of the mark on all four sides]`
- Do not: `[Never stretch or distort, never place on low-contrast tinted boxes, never add drop shadows or outlines]`

## Visual do and don't rules

List short, concrete brand preferences so every deck and report stays consistent.

- Corner radius: `[e.g., Sharp 0px corners / Subtle 4px radius; never pill-shaped cards]`
- Borders and dividers: `[e.g., 1px light hairline rules (#E2E8F0) only; zero drop shadows]`
- Photography and imagery: `[e.g., Authentic customer or product photos only; no generic stock handshakes or 3D icons]`
- Additional rules: `[e.g., Always include report date in footer; use sentence case in all chart titles]`
