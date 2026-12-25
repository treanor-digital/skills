---
name: answer-first
description: Structure reports, executive briefs, memos, slide decks, proposals, status updates, spreadsheets, and business emails using an answer-first system built on Barbara Minto's Pyramid Principle, BLUF, and modern executive communication standards.
---

# Answer first

Use this skill when writing, outlining, or editing any report, deck, brief, memo, proposal, status update, spreadsheet, or business email. It owns structure: what comes first, how the argument is grouped, and what each heading says. It is Step 2 of the four-skill stack: [grounded-research](../grounded-research/SKILL.md), then this skill, then [human-prose](../human-prose/SKILL.md), then [clean-visuals](../clean-visuals/SKILL.md). If a `grounded-research` Evidence Brief exists, build the outline from its findings and carry its footnotes and unverified-state labels forward. The Evidence Brief is an internal handoff artifact, not the client deliverable, unless the user asks for it. If a linked skill is not installed, continue without it and say in the reply which pass was skipped.

Quick pass: for a short email or one-page note, apply the core answer-first rules and run only gates 1, 6, and 7 in Step 6. Never skip source labels, footnote markers, or the no-invention rule.

## Why answer-first writing works

Busy readers, clients, and executives do not want to retrace your research journey. They want the destination first, followed by the logic that proves it, backed by evidence they can inspect only as deeply as they choose. Research is done bottom-up (data to insights to conclusion). Communication is delivered top-down (conclusion to supporting arguments to data).

The system rests on Barbara Minto's Pyramid Principle, which organizes a document as one governing thought supported by grouped arguments and evidence. It adds two practical habits from other executive communication traditions: BLUF (bottom line up front) for short messages, and the concrete-numbers, skeptic-question, and decision-owner habits common in modern executive memos.

## Step 1: Confirm the primary and secondary readers, then build a dot-dash outline

### Ask about the audience first

When asked for a report, brief, deck, proposal, or any communication with more than one likely reader, ask the user who the primary and secondary readers are before outlining, unless the request or context already makes it clear. One short question is enough, for example "Who's the main reader and what are they deciding? And who else will see it?" When chaining skills in the stack, bundle any missing intake questions (sources, audience, format, brand/template) into one short opening message rather than stopping separately.

The primary reader is the person who acts on it or makes the decision. They set the structure, the depth, and the ask.

Secondary readers are people who will also see it (forwarded to, cc'd, in the meeting, or reading it later) but are not the decision-maker. There can be none, one, or several.

The primary reader's role sets the depth:

- Executives and leadership want the implications, recommendation, and decision needed up front. Supporting data stays brief or moves to the appendix.
- Functional teams (finance, product, sales, IT) still get the answer-first structure, but the detail they work with (tables, figures, specs) comes into the body where it proves each pillar.
- Clients want the business outcome and priority fixes first, technical findings explained in plain language, and raw audit data in the appendix.

### Serve the secondary readers without diluting the main message

Write for the primary reader, then check the draft against each secondary reader.

- If a secondary reader is more senior and the document will be forwarded up, make sure the executive summary stands alone, so it still works with no context.
- If a secondary reader needs more detail (finance, IT, product, the person doing the work), put their detail in an appendix, a labeled section, or an attachment rather than in the summary.
- If a secondary reader needs less detail or different framing (client contacts, other teams, partners), check that jargon, internal names, and sensitive figures are safe for them. If they are not, suggest a separate version instead of one compromise draft.
- If a secondary reader has a different ask (review, approve, supply data), name them and their ask in the decision-needed line or next steps.

When readers conflict, the primary wins and the secondary reader's needs move to an appendix, a cover note, or a separate version. If the user is not available to answer (for example, a scheduled run), assume the most senior likely reader as primary, note the likely secondary readers, and say so at the top of the draft.

### Build the outline

Never open a blank document or template and write chronologically from background to conclusion. Draft a text-only ghost outline first using the dot-dash method:

- The apex (governing thought) is one specific, debatable sentence stating the recommendation or conclusion.
- Each dot (supporting pillar or action title) is a major argument proving the apex, usually 2 to 4 pillars.
- Each dash (evidence) is the exact metric, finding, or source proving that dot.

Check that reading only the apex and dots in sequence tells the entire story. If the outline does not hold together in 10 lines of plain text, fix the logic before writing paragraphs or building tables or visuals.

When restructuring or reordering sections, keep each footnote marker attached to the claim it supports. Treat footnote numbers as fixed IDs while the draft moves between skills. The last skill to run renumbers the markers and the References block together, once, in order of first appearance. Do not renumber while restructuring. If a `grounded-research` unverified state is present (`not found after searching`, `access-limited`, `conflicting sources`, `not checked`), keep that exact state in the working draft. It becomes plain language in the wording pass, so if [human-prose](../human-prose/SKILL.md) will not run, restate it plainly yourself before delivery without dropping the gap.

## Step 2: Choose BLUF or SCQA for the opening

Two openings work, and the length of the message and the reader's stance decide which one to use.

BLUF (bottom line up front) fits short, routine messages such as emails, Slack updates, and status notes under about one page with a receptive reader. Lead with the answer or the ask in sentence one or two, then give the two to four reasons that support it.

SCQA (Situation, Complication, Question, Answer) fits longer reports, proposals, and client audits, and any message carrying bad news or going to a skeptical reader who needs shared grounding before seeing the conclusion:

1. Situation is the uncontroversial baseline fact the reader already knows and accepts.
2. Complication is the trigger, gap, risk, or shift that disrupts the situation and demands attention now.
3. Question is the explicit or implied decision the reader now faces.
4. Answer (governing thought) is your clear recommendation or conclusion resolving the question.

### Handling resistant audiences or bad news

Top-down, answer-first delivery is the default for receptive or neutral readers. When delivering unwelcome news or challenging a deeply held assumption, do not drop a blunt conclusion on line one without grounding. Expand the Situation and Complication slightly using indisputable shared facts so the reader agrees with the problem before seeing the Answer, or lead with a tight deductive chain where the conclusion feels logically inescapable.

## Step 3: Enforce vertical and horizontal logic

### Vertical logic (question-and-answer hierarchy)

Every level in the pyramid must summarize and synthesize the level directly beneath it, answering the reader's automatic "Why?" or "How?" question:

- Level 1 (apex) is the governing thought answering the core question.
- Level 2 (pillars) holds 2 to 4 synthesized arguments proving the apex.
- Level 3 (evidence) holds hard numbers, findings, primary sources, and examples proving each pillar.

Pass the "So What?" test at every level. Never stop at raw data. Push up to the insight, then to the action.

Synthesize, do not summarize. A summary lists what you saw. A synthesis states the unified meaning.

"So What?" example, for a website audit. Never stop at raw data ("14 service pages lack Organization and Service schema"). Push up to the insight ("AI answer engines cannot reliably verify your entity or service footprint against local competitors") and then to the action ("Deploy validated JSON-LD schema and citation-ready service summaries in the first sprint").

Synthesis example. A summary lists what you saw ("Interviews mentioned lead times, warehouse space, and vendor gaps"). A synthesis states the unified meaning ("Inbound bottlenecks come from fragmented vendor management").

### Evidence strength (the apex cannot outrun the evidence)

A clean pyramid can make a thin case look proven, so check strength as well as structure.

- Certainty never rises on the way up. If the source says "may," the pillar and the headline cannot say "will." The same goes for turning a correlation into a cause, a plan into a result, one customer into "customers," or a vendor claim into a market fact.
- Find the hinge. Name the one finding that, if wrong, would flip the recommendation. If it rests on a vendor claim, a single origin, or an unverified gap, say so next to the recommendation, and scale the ask to match, for example a pilot, a condition, or a checkpoint before the full commitment.
- If the evidence does not support a recommendation yet, do not write one. Make the apex what is known, what is missing, and the next step that would settle it.

### Horizontal logic (grouping within a tier)

Every sibling group at the same level must obey four rules.

1. MECE (mutually exclusive, collectively exhaustive) means no overlapping buckets and no glaring blind spots.
2. The Same-Kind Rule means every item in a group is the same logical type (all causes, all actions, all risks, all findings, or all options, never a mix).
3. Choose inductive or deductive deliberately. Inductive grouping is the default for readers, clients, and executives: group independent, parallel reasons that jointly prove the parent claim. It is faster to skim and more resilient to interruption. A deductive chain (major premise, minor premise, therefore conclusion) should be used sparingly. It works for short proofs with skeptical audiences, but avoid stacking long multi-step deductive chains across sections.
4. Order ideas using one of Minto's four logical sequences:
   - Degree or priority (most common) puts the most important, highest-impact, or most urgent first.
   - Time or chronological order follows sequential steps, phases, or cause-and-effect timelines (for example, a 30/60/90-day plan).
   - Structural order follows natural component parts (regions, channels, product families, or the main parts of the work).
   - Deductive order moves from premise to conclusion.

Do not force a rule of three when the real logic has two or four distinct points. Never pad a group for symmetry, and never dump 5 to 7 ungrouped bullets at the top tier (cluster them into 2 to 4 themes).

## Step 4: Write action titles, not topic labels

Every major report heading, deck slide headline, and email subject line should state a takeaway whenever the format allows, not a passive label.

If a reader scans only your subject line, section headings, or slide headlines in order, they should understand the full argument without reading a single body paragraph or table. Standard structural headers like "Executive summary," "Recommendation," or "References" are fine when a template requires them, as long as the content headings inside the body carry the argument.

Action-title example:

- Weak topic label: "Technical SEO findings"
- Strong action title: "Blocked AI crawlers and missing schema hide 60% of service pages from AI search"

## Step 5: Match depth to the format and build decision-ready credibility

Consult [references/formats-and-examples.md](./references/formats-and-examples.md) for full templates and before-and-after rewrites across:

- Reports, audits, and strategy briefs
- Emails and short memos (mobile-scannable, decision-first, explicit ask and deadline). For a high-stakes email, also run the pre-send recipient-lens check in the reference.
- Slide decks and ghost decks (one takeaway per slide, action-title storyline)
- Proposals and business cases (SCQA framing, option comparison, clear recommendation)
- Status updates (headline status first, blockers and decisions needed, then details)
- Spreadsheets (Summary tab with the answer first, one table per tab, inputs separate from formulas, a Sources tab)
- Quick MECE and logic diagnostics

For conversational content such as blog posts and LinkedIn posts, adapt the principles flexibly. Use strong hooks, clear upfront takeaways, and crisp logical grouping without turning social or editorial writing into stiff consulting prose.

### Exhibits in reports

The one-takeaway-per-exhibit rule applies to reports as well as decks. Include a chart or table only when it proves the heading it sits under, and say in the heading or caption what the reader should see in it. Make the data point that proves the heading the most visually dominant element, and remove gridlines, legends, and labels that do not help prove it. Keep labels, units, and time periods consistent across every exhibit in the same report, and skip decorative visuals.

### Concrete numbers over weasel words

Replace vague qualifiers ("grew significantly," "strong traction," "much faster," "a lot of customers") with the real figure, date, or named evidence behind them. If you do not have the figure, say what is known and name the gap (keeping the exact unverified state from `grounded-research` in a working draft), rather than inventing a number or hiding behind an adverb.

Before: "Support tickets dropped significantly after the new help center launched."

After: "Support tickets dropped after the new help center launched."

The draft gives no figure, so the rewrite removes the vague qualifier and leaves the claim as stated. If the ticket counts are available, add them.

### What would change this recommendation, and the skeptic FAQ

For proposals, audits, and strategy briefs, turn the hinge finding from Step 3 into the assumption or threshold that would flip your recommendation, and state it alongside the material limitations. A line like "This recommendation assumes renewal rates hold; if they fall below last year's level, option B is the better choice" tells the reader you have tested your own conclusion.

Add a short FAQ or pre-mortem of two or three questions that answers the hardest objections a skeptic will raise, such as cost, risk, timing, or why the alternatives were rejected. Keep each answer to one or two sentences.

### Compact decision roles (multi-stakeholder decisions only)

Skip formal role charts on quick emails and routine updates. On proposals and strategy briefs with several stakeholders, compress decision clarity into one plain line naming who decides, who gives input, and who executes once approved. For example: "The operations director decides, finance and the store managers give input, and the scheduling team rolls it out once approved."

## Step 6: Pre-delivery QA check

Before delivering any report, brief, memo, deck, proposal, or email, verify all seven gates. On a quick pass, run only gates 1, 6, and 7:

1. Answer-first check. Can a busy reader get the conclusion or ask in the first 15 to 30 seconds, does the opening (BLUF or SCQA) fit the message, and does it still work for each secondary reader if it is forwarded without context?
2. "So What?" check. Did every key section move past describing data to stating implications, business impact, and actions?
3. Synthesis and strength check. Are middle-tier arguments unified claims rather than lists of facts, and is no claim or headline more certain than its evidence?
4. MECE and same-kind check. Are sibling points non-overlapping, comprehensive, of the same logical type, and ordered intentionally?
5. Action-title check. Do the headings or slide titles read together as a coherent storyline?
6. Recommendation specificity check. Does every recommendation name a concrete action, and where possible an owner and timeframe? Replace "consider," "explore," or "look into" with the specific action the evidence supports. If the evidence does not name one, keep the source's scope and flag the missing decision (for example, "consider improving retention" becomes "improve retention; the specific action is not yet chosen and needs the owner's confirmation"). Never invent a program, tactic, or owner. For multi-stakeholder decisions, is it clear who decides?
7. Credibility and wording check. Are vague qualifiers replaced where a figure exists, are footnote markers still attached to their claims, and is every unverified gap still disclosed? Is any claim stated with more certainty than its source? For proposals and briefs, is the hinge finding named and are the skeptic's hardest questions answered?

For high-stakes work (published, or informing a legal, medical, financial, or hard-to-reverse decision), have a separate agent or person read the draft against the Evidence Brief before the wording pass. Give them the draft and the brief, not your reasoning. Ask for the strongest objection, any claim that outruns its evidence, and any gap that was dropped. If no separate reviewer is available, do it yourself in a new pass and call it self-reviewed in the reply.

Then run [human-prose](../human-prose/SKILL.md) for the final wording and rhythm pass, along with any voice or brand rules that apply to this work. If the deliverable is a deck, report, or chart, finish with [clean-visuals](../clean-visuals/SKILL.md).

Maintained by [Treanor Digital](https://www.treanordigital.com).
