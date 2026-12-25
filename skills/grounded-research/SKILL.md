---
name: grounded-research
description: Investigate a research question, fact-check a draft, run competitive analysis or market sizing, or source claims for a report, deck, or article, using hypothesis-first scoping, a 4-tier source rubric, live verification, and a cited Evidence Brief.
---

# Grounded research

Use this skill when investigating a question, fact-checking a draft, running competitive analysis or market sizing, or sourcing claims for a report, deck, or article. It is Step 1 of the stack: establish what is true and provable, then hand the Evidence Brief to [answer-first](../answer-first/SKILL.md) for structure, [human-prose](../human-prose/SKILL.md) for wording, and [clean-visuals](../clean-visuals/SKILL.md) for visual delivery.

The working rule is simple: every factual claim needs a named, checkable source, or an explicit `could not verify` label. Research exists to confirm or kill a hypothesis, not to dump everything that turned up.

## Modes

research is the default mode. Investigate a question and produce a verified Evidence Brief using the six steps below.

audit mode fact-checks an existing draft, deck, or article without rewriting it. Extract each factual claim, check it against the source hierarchy, and rank unsupported, outdated, or misquoted claims by severity (`Critical`, `High`, `Medium`, `Low`). Use the audit output format in [references/source-tiers-and-templates.md](./references/source-tiers-and-templates.md).

## Step 1: Hypothesis-first, 80/20 scoping

Start with a Day-1 hypothesis: one falsifiable sentence stating what you currently believe and what decision it would change. Then build a small MECE issue tree of the 2 to 3 facts that would confirm or kill that hypothesis. Stop collecting once those facts are settled or marked unverified.

Write falsifiable go/no-go criteria before searching. A go criterion is a concrete threshold, such as "list price for the mid-tier plan is at or below $49 per month on the live pricing page." A no-go criterion is the result that would kill the hypothesis.

List the "what would have to be true" assumptions behind the hypothesis. Each assumption is a research target. If an assumption cannot be checked, label it as an assumption in the brief rather than treating it as a finding.

Skip background that does not move a go/no-go criterion. An info dump is a failed scope, even when the pages are accurate.

## Step 2: Source hierarchy and live verification

Grade every source before using it. Full pass and fail examples live in [references/source-tiers-and-templates.md](./references/source-tiers-and-templates.md).

- Tier 1 (Primary): official documentation, regulatory filings, raw datasets, peer-reviewed or original primary studies, and direct live tool or site measurements.
- Tier 2 (Reputable secondary): established journalism, industry analysts, or technical reviews that cite and link primary data.
- Tier 3 (Vendor / biased sources): vendor blogs, agency case studies, and sponsored surveys. Usable only when explicitly labeled as vendor claims, never as neutral fact.
- Tier 4 (Banned as proof): anonymous SEO roundup listicles, content-farm summaries, undated AI-generated blogs, and unverified social posts.

Trace-to-origin rule. When a secondary article quotes a statistic ("72% of buyers..."), open the underlying primary study and check its date, sample size, methodology, and sponsor. If you cannot open the primary source, cut the stat or label it `could not verify`.

Live-page and freshness rule. Open and verify live primary pages. Do not trust search snippets, cached summaries, or a model's memory of a page. Record the exact date checked for volatile facts (pricing, stats, policies, specs). Drop dead or 404 links.

Prefer the newest primary source that still matches the claim's timeframe. If two primary sources disagree, keep both numbers and say so.

## Step 3: Zero-BS and anti-hallucination guardrails

Every factual claim gets a named, checkable source or an explicit `could not verify` label. Vague attribution ("experts say," "industry reports show," "studies prove") is not a source.

Replace vague qualifiers with concrete figures, units, timeframes, and denominators. "Grew significantly" becomes the actual figure and period, or a plain statement of what is known plus the missing figure.

Label estimates, inferences, and substitute or proxy sources in the sentence that uses them. A proxy is allowed only when the real measure is unavailable, and the brief must say what the proxy stands in for.

Never fabricate numbers, names, quotes, dates, or URLs. If a figure, quote, or link cannot be checked, omit it or mark it unverified. Do not invent a plausible citation to fill a gap.

Strip tracking parameters such as `utm_source=` from cited URLs.

## Step 4: Adversarial verification and pre-mortem

Run at least one deliberate counter-evidence search for each material finding: criticism, limitations, opposing studies, failed replications, and edge cases. Record what you searched and what you found, including a null result.

Surface conflicting numbers, sponsor bias, and material limitations bluntly. Do not cherry-pick the figure that supports the Day-1 hypothesis and bury the rest.

If the counter-evidence is strong enough to flip a go/no-go criterion, change the finding. A pre-mortem that never changes a conclusion is decoration.

## Step 5: Evidence Brief and citation handoff

Lead each finding with a plain "so what?" takeaway, ready for `answer-first`. The takeaway states the implication, not the search path.

Separate raw citations from the narrative. In the body, use numbered superscript footnotes (`[^1]` or numbered superscripts). Put a clean References block in the appendix so `clean-visuals` can pull exact source lines (`Source: [name], [date or period].`) directly.

Use the Evidence Brief template in [references/source-tiers-and-templates.md](./references/source-tiers-and-templates.md): Hypothesis and Go/No-Go Criteria, Verified Findings Table, Disconfirming Evidence and Limitations, Unverified Gaps, and Numbered References Block.

Keep unverified gaps visible. A missing figure is a finding about the evidence, not a hole to paper over.

## Before and after

Before: "Industry reports show that most buyers now prefer self-serve onboarding, and pricing is around $50."

After: "On the live pricing page checked 2026-12-25, the mid-tier plan is $49 per user per month.[^1] A 2024 vendor survey of 412 of its own customers reported that 61% preferred self-serve onboarding; treat that figure as a vendor claim, not a market rate.[^2]"

The rewrite adds only figures that were opened and checked. It labels the vendor survey and records the date checked. The figures above illustrate the rewrite pattern. A real brief should quote the sources' own numbers.

## Step 6: Pre-delivery QA check

Before delivering a research brief or an audit, verify all seven gates:

1. Scope check. Is there a Day-1 hypothesis, a 2 to 3 fact issue tree, falsifiable go/no-go criteria, and explicit "what would have to be true" assumptions?
2. Source-tier check. Is every proof source Tier 1 or Tier 2, or a labeled Tier 3 vendor claim? Are Tier 4 sources absent as proof?
3. Trace and freshness check. Were quoted statistics traced to the primary study, were live pages opened, were volatile facts dated, and were dead links dropped?
4. Claim integrity check. Does every factual claim have a named source or a `could not verify` label, with concrete figures, units, timeframes, and denominators, and with estimates, inferences, and proxies labeled?
5. Adversarial check. Was at least one counter-evidence search run, and are conflicting numbers, sponsor bias, and material limitations stated bluntly?
6. Handoff check. Does each finding lead with a "so what?" takeaway, do body claims use numbered footnotes, and is there a clean References block with source lines `clean-visuals` can reuse?
7. Audit severity check (audit mode). Are unsupported, outdated, or misquoted claims ranked `Critical`, `High`, `Medium`, or `Low`, each with the quoted line, the defect, and the fix?

Leave a short Research QA record with the deliverable:

```
Research QA record
Mode: [research / audit]
Hypothesis: [one sentence]
Gate 1: pass or fail. [note]
Gate 2: pass or fail. [note]
Gate 3: pass or fail. [note]
Gate 4: pass or fail. [note]
Gate 5: pass or fail. [note]
Gate 6: pass or fail. [note]
Gate 7: pass, fail, or skipped. [note]
Counter-evidence search: [query and result]
Unverified gaps: [list, or none]
Date checked: [YYYY-MM-DD]
```

Maintained by [Treanor Digital](https://www.treanordigital.com).
