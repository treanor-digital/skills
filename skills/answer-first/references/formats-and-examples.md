# Answer first: formats, templates, and examples

Companion reference to [SKILL.md](../SKILL.md). Read this when drafting a specific deliverable type or tightening a weak draft into clear executive communication. The method applies to any business or personal work, and the examples below are generic.

## 1. Reports, audits, and strategy briefs

Use this skeleton for leadership reports, competitive assessments, business cases, client audits, and strategy briefs:

1. Executive summary (SCQA and governing thought):
   - 2 to 3 sentences covering Situation, Complication, and Question.
   - An explicit recommendation or bottom-line paragraph stating the governing thought (and, for client work, the priority fix and expected business outcome).
   - 2 to 4 numbered action pillars, ordered by priority, return, or sequence.
   - Benefits, when the recommendation has measurable impact. State the expected impact in numbers (revenue, cost, time, share, score) only when those figures are in the source or Evidence Brief, and tie them to a goal the reader already owns. If a figure is missing, state the expected direction and mark the figure as not provided.
   - Decision needed. End with what the reader must decide or approve, who decides, and by when. This mirrors the ask and deadline in emails. For multi-stakeholder decisions, add one line naming who decides, who gives input, and who executes once approved.
   - What would change this recommendation. Name the key assumption or threshold that would flip the call, in one line, when the recommendation rests on one.

   Weight the summary toward the answer. Situation and Complication get a sentence or two each. Most of the space goes to the recommendation, benefits, and decision. The executive summary is a decision document, not a project recap.

   Final cut test. Reread the executive summary and remove any line that does not help the reader decide on or agree with the recommendation. Process narration ("we reviewed," "we analyzed") goes to the methodology or appendix.

   Placement. The executive summary comes right after the cover or title page, before any table of contents.

   Write it first, polish it last. Draft the executive summary from the dot-dash outline before building the body, keep only the analysis that supports it, then spend real revision time on it at the end. It is the page most readers will read in full.
2. Body sections (1 section per supporting pillar):
   - Lead each section with an action title or an immediate bold takeaway sentence. State the business implication, not a generic label.
   - Open the section with the synthesized claim, then present the MECE sub-points, scores, tables, or exhibits proving it.
   - Put methodology caveats, raw data breakdowns, URL lists, technical logs, crawl dumps, and secondary evidence in footnotes or an appendix, never ahead of the takeaway.
   - Use concrete numbers instead of weasel words. "Grew significantly" becomes the actual growth figure, or a plain statement of what changed if no figure exists.
   - Name the limitations that matter, where they matter. If a constraint could change the decision (small sample, a key assumption, a data gap, possible bias), state it in one plain line right next to the finding it affects, and in the executive summary if it touches the recommendation. Saying it first builds credibility and stops readers hunting for holes. Minor limitations stay in the appendix.
3. Options and strategic paths (when a decision is needed):
   - Present options in a structured comparison table (criteria as columns, options as rows) with an explicit recommended path.
4. Action plan, roadmap, and decision gates:
   - Chronological (30/60/90-day) or owner-assigned steps with measurable go or no-go gates, clear deliverables, and owners.
5. Questions a skeptic will ask (proposals, audits, and strategy briefs):
   - Answer the 2 or 3 hardest objections in a short FAQ or pre-mortem after the recommendation or action plan. Typical questions are what it costs, what could go wrong, why not wait, and why the rejected options lost.
6. Sources, limitations, and open gaps:
   - Named primary and secondary sources, the full list of limitations and assumptions, and explicit disclosure of unverified gaps. Keep the exact unverified state from `grounded-research` when one is present (`not found after searching`, `access-limited`, `conflicting sources`, `not checked`) while drafting, and state the same gap in plain language in the finished deliverable. Keep footnote markers attached to their claims.

### Before and after, SaaS renewal report opening

Before (bottom-up process dump):
> Over the past three weeks, we pulled the renewal export from the billing system, reviewed support tickets, and spoke with the customer success team. The export has 1,840 renewal records. Renewal rates fell this year, and the drop was largest among small accounts that never finished onboarding. Based on all of this research, we think the company should focus on onboarding rather than discounts.

After (SCQA and governing thought):
> Renewals are down this year, and the drop was largest among small accounts that never finished onboarding. The question is whether to respond with discounts or with better onboarding.
>
> Recommendation: Focus on getting small accounts through onboarding, and do not lead with discounts.

The rewrite uses only what the draft said. It adds no renewal percentages, account counts, or timelines that were not in the source.

### Before and after, client website and AI search audit opening

Before (bottom-up audit log):
> Over the past week we crawled 142 pages on your website, checked robots.txt, ran Lighthouse performance checks, reviewed schema markup, and tested 20 queries in ChatGPT and Perplexity. We found that GPTBot is blocked in robots.txt, only the homepage has Organization schema, and several service pages are under 300 words. Based on these findings, we put together a list of recommendations below.

After (SCQA and governing thought):
> Three issues stand out on your website. GPTBot is blocked in robots.txt, only the homepage has Organization schema, and several service pages are under 300 words. The question is which fixes to make first.
>
> Recommendation: Unblock GPTBot in robots.txt, add Organization schema beyond the homepage, and expand the thin service pages.

The 142-page crawl, the Lighthouse checks, and the 20 test queries move to the methodology note, because they describe the process rather than the decision. The draft does not report how often the site appeared in the 20 queries or how competitors performed, so the rewrite does not claim either.

## 2. Proposals and business cases

Structure every proposal as a decision document, not a company brochure:

1. Opening (SCQA and recommended path). Mirror the audience's exact business situation, name the cost of inaction, and state the recommended package, scope, or path upfront.
2. Why this plan works (2 to 4 MECE pillars). Group deliverables around business outcomes, not a random list of tasks.
3. Options and pricing or comparison table. Clear options (for example, Good / Better / Best, or phased) with one explicitly recommended tier or path.
4. Timeline and immediate next step. Clear start date, inputs needed, measurable gates, and the exact approval ask, including who approves when several people are involved.
5. What would change this recommendation, plus a short skeptic FAQ. State the assumption behind the recommended option and answer the two or three objections the buyer is most likely to raise.

## 3. Emails and short memos

Busy readers and executives read emails on mobile in under 30 seconds. Keep sentences short, avoid overusing colons, and never bury the ask at the bottom of a narrative paragraph.

For short, routine emails with a receptive reader, use BLUF. For bad news or a skeptical recipient, use a short SCQA opening instead.

### Pre-send recipient-lens check

Before sending a high-stakes email, read the draft from the busy recipient's point of view: what will they assume, what decision or detail is missing, and what could be misread? Fix the substance, not optics.

### BLUF template

- Subject line (action and context): [Action or decision needed], [specific topic] ([deadline if applicable])
- Opening (1 to 2 sentences): The answer or the ask, stated directly.
- Supporting points (2 to 4 MECE bullets): Ordered by priority or sequence. Keep each bullet to 1 to 2 crisp sentences with the concrete proof point.
- Next step (1 sentence): Who needs to decide or act, and by when. Attach or link supporting detail rather than pasting walls of raw data.

### SCQA template (bad news or skeptical readers)

Keep the subject line format above, then open with one sentence each for Situation and Complication, and state the recommendation or ask right after. The rest follows the BLUF template.

### Goal-aligned pushback (under 4 sentences)

When pushing back on a decision, frame the disagreement around protecting the other person's goal, not opposing them. State the call clearly, give the concrete reason tied to their outcome, and propose the alternative in under 4 sentences. Keep real caveats intact. Never strip legitimate uncertainty.

### Before and after, operations email

Before (chronological narrative):
> Hi Dana,
> I wanted to share an update on the returns project. Earlier today I got the October returns export and spent some time sorting it in a spreadsheet. It turns out most returns came from two product lines, and a lot of them listed "wrong size" as the reason. Because of this, I think we should update the size guide on those two product lines before the holiday rush. Let me know your thoughts when you get a chance.

After (BLUF email):
> Subject: Recommendation: Update the size guide on two product lines before the holiday rush
>
> Hi Dana,
>
> I recommend updating the size guide on the two product lines that account for most returns before the holiday rush.
>
> The October returns export shows:
> - Most returns came from two product lines.
> - A lot of those returns listed "wrong size" as the reason.
>
> Next step: Can you let me know if you agree, so the update lands before the holiday rush?

The draft gives no return counts or percentages, so the rewrite keeps "most" and "a lot of" rather than inventing figures. If the counts are known, replace those words with the numbers. The draft also does not offer to write the guide, attach a file, or set a reply date, so the rewrite does not either. Add an owner and a date if you have them.

### Before and after, client email

Before (chronological narrative):
> Hi Sarah,
> Hope you had a good weekend. I finished going through the crawl data from Friday and also checked how your site shows up on Perplexity and Google AI Overviews. It looks like your WordPress security plugin is blocking GPTBot and ClaudeBot, and your pricing and service pages don't have structured data yet. I put together the full audit PDF and a couple of package options. Let me know when you have time to chat about it.

After (answer-first client email):
> Subject: Your AI visibility audit: two fixes for crawler access and structured data
>
> Hi Sarah,
>
> Your audit PDF is attached. The two issues it found are that your WordPress security plugin is blocking GPTBot and ClaudeBot, and that your pricing and service pages don't have structured data yet.
>
> The PDF also includes a couple of package options. When do you have time to talk through the fixes and pick a starting scope?

The draft does not mention competitors or a roadmap, so the rewrite does not add them.

## 4. Slide decks and ghost decks

1. Draft the ghost deck first. List every slide number with its action title (dot) and proof exhibit (dash) in plain text before touching layout or visuals.
2. One core message per slide. If a slide needs two unrelated charts to make two separate points, split it into two slides.
3. Action-title storyline test. Copy every slide headline into a blank list and read them top to bottom. They must form a complete, logical executive summary.
4. Exhibit supports the title. Highlight the exact bar, row, metric, or trend line in the chart or table that proves the headline, and make it the most visually dominant element. Remove gridlines, legends, and labels that do not help prove the point. Do not make the reader hunt for the takeaway.
5. Executive summary slide. One slide, two at most, placed right after the title slide and before any agenda or contents slide. No charts (small icons at most). Follow the same Situation, Complication, recommendation, benefits, and decision order as a report summary. Write each point as a bolded full-sentence takeaway followed by its supporting numbers as short sub-bullets. Reading only the bolded sentences, top to bottom, should tell the whole story.
6. Every number is traceable. Every chart, table, and KPI carries a short source line on the slide in the shared format `Source: [Publisher], [Title], [period]. Checked [YYYY-MM-DD].` Longer provenance (dataset, filters, method) goes in the speaker notes, so the presenter can answer "where's that from?" on the spot. A limitation that could change the decision goes on the slide in one short line, next to the number it affects. Every other caveat goes in the speaker notes for a live deck, or the appendix for a reading deck. In PowerPoint `.pptx` and Word `.docx`, render footnotes as real superscripts or endnotes, and in HTML as linked `<sup>` numbers, never as literal `[^1]` syntax.

### Example action-title storyline (5-slide retail sequence)

1. Governing thought: The retailer should move its spring promotion budget from print circulars to email and local search, because print brought in fewer store visits per dollar this year.
2. Pillar 1: Print circulars produced fewer store visits per dollar than email or local search this year.
3. Pillar 2: Email drove the most repeat visits from existing loyalty members.
4. Pillar 3: Local search ads reached new shoppers near each store at a lower cost per visit than print.
5. Action plan: Shift the spring budget in two steps, and review store visits per dollar after the first four weeks.

## 5. Status updates

Lead with health and decisions required, not a diary of tasks completed. A status update is usually short and routine, so BLUF applies: the status and the decisions needed come first.

1. Overall status (Green / Yellow / Red, or On Track / At Risk / Blocked) plus a 1-sentence headline takeaway.
2. Decisions, blockers, or inputs needing attention now (owner and date needed).
3. Key progress since last update, grouped by outcome or milestone rather than an activity log. Lead each item with what changed or shipped, not background.
4. Next milestones (chronological, with dates).

When there are several projects or workstreams, give each its own status line and repeat this order inside each. Keep bullets short and the tone plain.

### Before and after, project status update

Before:
> Hi team, here is this week's update. On Monday we finished setting up the staging environment, and on Tuesday and Wednesday we worked through the product import. We ran into a problem because the supplier's product feed is missing weights for some items. On Thursday we started on the checkout page. We are waiting on the supplier to send the missing weights.

After:
> Status: At risk. The supplier's product feed is missing weights for some items, and the product import cannot be finished until they arrive.
>
> Decision or input needed: The supplier needs to send the missing weights.
>
> Progress since last update: The staging environment is set up, the product import is partly done, and work on the checkout page has started.

## 6. Spreadsheets

A spreadsheet is a communication too. A reader who opens it should get the answer without hunting for it.

1. Summary tab first. Name it Summary. Put the takeaway (the governing thought) in one sentence at the top, then the 3 to 5 numbers that prove it, pulled by formula from the other tabs. Add any decision or ask underneath.
2. Tab order follows the pyramid. Summary, then analysis tabs, then raw data, then Sources last.
3. One table per tab. Start at cell A1, freeze the header row, and avoid merged cells and blank rows or columns inside the table, so it sorts, filters, and imports cleanly.
4. Headers carry units. For example "Revenue (USD)" or "Sessions (monthly)". Write dates as YYYY-MM-DD.
5. Inputs stay separate from calculations. Put assumptions and inputs on their own tab, or mark input cells with one fill color and explain it in a short legend on Summary. Formulas reference inputs and never hard-code numbers.
6. Sources tab. Map each Evidence Brief reference to a row: dataset or title, origin count, source tier, date pulled, locator, URL, and known gaps, including any of the four unverified states. Record filters applied.
7. Charts prove a takeaway. Add one only when it supports a Summary point, and title it with the takeaway, not a label.
8. Consistent number formats. Use thousands separators, the same decimal places within a column (two at most unless precision matters), and conditional formatting only to flag what needs attention.
9. Plain names. Short, plain tab names, and a file name that follows the business's file naming convention.

### Examples

- Weak Summary line: "Monthly sales by channel"
- Strong Summary line: "Online sales grew in every month this quarter while store sales stayed flat"

- Weak Summary line: "Audit scores"
- Strong Summary line: "Three fixes (AI crawler access, service schema, and rewrites of the top service pages) raise the AI visibility score"

The strong lines above illustrate takeaway wording for a workbook that contains those findings. A real Summary line should quote the workbook's own figures.

## 7. Quick MECE and logic diagnostics

Use these checks when a draft feels cluttered or repetitive:

- Overlap check (mutually exclusive). Could a single piece of evidence sit equally well under bullet A and bullet B? If yes, your buckets overlap. Redraw the boundary (for example, internal vs. external, revenue vs. cost, channel vs. product, short-term vs. long-term, or, for website audits, technical access vs. on-page content vs. off-site authority).
- Gap check (collectively exhaustive). Ask "What obvious counterargument or dimension would a reader immediately raise?" If it is missing, add a bucket or explicitly state the scope boundary.
- Same-kind check. Read only the nouns or verbs leading each sibling bullet. Are they all the same category (all reasons, all actions, all risks, or all recommendations)? Fix mismatches before polishing wording.
- Process vs. conclusion check. Delete sentences like "First we looked at..." or "After reviewing the spreadsheet, we noticed..." from the opening paragraph. Move methodology notes to a footnote or scope box, and start with the finding and recommendation instead.

Maintained by [Treanor Digital](https://www.treanordigital.com).
