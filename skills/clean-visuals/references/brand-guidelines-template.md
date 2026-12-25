# Brand guidelines

Copy this template to `brand-guidelines.md` in your project root, beside the `clean-visuals` skill, or paste it into your prompt. Fill in only what matters and delete or leave blank any optional lines. When a section is left blank, `clean-visuals` falls back to clean neutral defaults and the colorblind-safe Okabe-Ito chart palette.

## Brand identity

- Brand name: `[Company or team name]`
- Tagline or footer credit: `[Short footer line, e.g., Prepared by Acme Analytics]`
- Preferred canvas mode: `[Light default / Dark cover and divider slides only / Dark theme]`

## Base templates

Point to any existing template files you want the agent to build inside instead of starting from scratch. Leave blank any formats you do not use.

- Slide deck template (`.pptx`, Google Slides, or Keynote): `[e.g., ./templates/company-deck.pptx]`
- Document or report template (`.docx` or Google Docs): `[e.g., ./templates/report-base.docx]`
- HTML/PDF report shell (`.html` / `.css`): `[e.g., ./templates/report-shell.html]`
- Visual reference file (`.pdf`, sample deck, or screenshots): `[e.g., ./templates/sample-qbr.pdf]`

## Color palette

Keep 60-30-10 restraint: roughly 60% neutral background, 30% dark text and neutral structure, and 10% or less brand accent reserved for the proving data point or primary callout. If a brand accent fails WCAG 2.1 AA contrast (`4.5:1` normal text, `3:1` large text and graphics) on your background, specify a darker text-safe shade below.

| Role | Hex code | Notes |
| --- | --- | --- |
| Primary background | `#FFFFFF` | Main slide or report canvas |
| Surface or subtle tint | `#F8FAFC` | Optional table header or callout tint |
| Primary text | `#0F172A` | Dark neutral body and headline text |
| Muted text | `#475569` | Sources, footnotes, axis labels (must pass 4.5:1 on background) |
| Primary brand accent | `[#0072B2]` | Used strictly to highlight the proving bar, line, or takeaway |
| Text-safe accent shade (optional) | `[#005A8D]` | Darker shade if primary accent fails 4.5:1 for small text |
| Secondary accent (optional) | `[Leave blank if unused]` | Supporting emphasis only |
| Semantic positive | `[#009E73]` | Pair with `+` or up arrow; never rely on color alone |
| Semantic negative | `[#D55E00]` | Pair with `-` or down arrow; never rely on color alone |
| Semantic warning (optional) | `[#E69F00]` | Pair with explicit text label |

## Typography

Specify fonts that are installed on the machine that will render or open the file, and always list a fallback stack. A name such as Inter is fine only when that font is actually installed in the render environment (LibreOffice, the browser, or the client's PowerPoint or Word). If it is missing, the renderer substitutes another face and line breaks change. Note any font that must be installed before export. Keep tabular lining numerals (`font-variant-numeric: tabular-nums`) enabled for all tables and KPIs.

- Heading font: `[e.g., Inter, "Helvetica Neue", Arial, sans-serif]`
- Body font: `[e.g., Inter, "Helvetica Neue", Arial, sans-serif]`
- Monospace or data font (optional): `[e.g., "JetBrains Mono", ui-monospace, monospace]`
- Fonts that must be installed before render: `[e.g., Inter installed on the QA machine; otherwise fall back to Arial]`
- Weight and case rules: `[e.g., Semi-bold sentence-case headings; regular 400 body; never all-caps paragraphs]`

## Chart palette

List 2 to 6 series colors in order of priority, plus a muted grey for context series. If left blank, `clean-visuals` defaults to the colorblind-safe Okabe-Ito palette.

- Context or baseline series (grey): `#94A3B8`
- Series 1 (primary proving series): `[#0072B2]`
- Series 2: `[#D55E00]`
- Series 3: `[#009E73]`
- Series 4 (optional): `[#E69F00]`
- Series 5 (optional): `[#CC79A7]`
- Series 6 (optional): `[#56B4E9]`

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
