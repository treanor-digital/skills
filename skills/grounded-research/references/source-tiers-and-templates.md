# Grounded research: source tiers, templates, and audit format

Companion reference to [SKILL.md](../SKILL.md). Read this when grading a source, tracing a quoted statistic, rewriting a weak claim, drafting an Evidence Brief, formatting citations, or writing an audit. The method applies to any business, marketing, or technical research, and the examples below are generic.

## 1. Four-tier source rubric

Grade the source that actually supports the claim, not the page that repeated it. A Tier 2 article that quotes a Tier 1 study is only as good as the study you opened.

| Tier | Use as | Passes | Fails |
| --- | --- | --- | --- |
| Tier 1: Primary | Neutral proof | Official product docs, a live pricing or policy page, a 10-K or other regulatory filing, a government or standards dataset, a peer-reviewed paper, an original study with methods published, a direct measurement you ran (page load, query result, crawl) | A blog post that "summarizes" the filing; a screenshot of a dashboard with no date; a remembered price from last quarter |
| Tier 2: Reputable secondary | Supporting proof, after the primary is checked | Established journalism, an industry analyst note, or a technical review that cites and links the primary data | A secondary piece with no link to the underlying study; a recap that changes the original denominator |
| Tier 3: Vendor / biased | Labeled vendor claim only | A vendor blog, agency case study, or sponsored survey, quoted as "the vendor reports..." with sponsor, sample, and date named | The same vendor figure restated as "buyers prefer..." or "the market is..." |
| Tier 4: Banned as proof | Never proof | Nothing in this tier is proof. It can be a lead that points you to a primary source | Anonymous "Top 10 tools" listicles, content-farm summaries, undated AI-generated blogs, unverified social posts, forum comments treated as fact |

Quick tests:

- Can a skeptical reader open the same page or file and see the same figure? If no, it is not proof.
- Does the source have a named publisher, a date, and a method or measurement? If no, drop it or keep it only as a lead.
- Does the publisher benefit from the conclusion? If yes, it is Tier 3 until a Tier 1 or Tier 2 source confirms it.

## 2. Trace-to-origin

When a secondary article quotes a statistic, open the underlying primary study. Record date, sample size, methodology, and sponsor. If any of those four is missing and material, say so. If the primary cannot be opened, cut the stat or mark it `could not verify`.

Worked example:

Secondary line: "A 2024 industry report found that 72% of buyers prefer self-serve onboarding."

Trace:

1. Open the linked report, not the recap.
2. Record: published March 2024; n=412; online survey of the vendor's own customers; sponsor is the vendor.
3. Check the wording: the study asked current customers of one product, not "buyers" in the market.
4. Rewrite: "A March 2024 vendor survey of 412 of its own customers reported that 72% preferred self-serve onboarding.[^1] Treat this as a vendor claim, not a market rate."

If the recap links only to another recap, keep tracing. Stop when you reach the study, filing, dataset, or live page, or when the trail dies. A dead trail means the stat does not ship as fact.

## 3. Before and after claim rewrites

Rewrite claims so a reader can see the figure, the denominator, the timeframe, and the source tier. Do not add numbers the sources do not contain. The figures below illustrate the rewrite pattern. A real brief should quote the sources' own numbers.

### Vague market claim

Before: "The category is growing quickly and most teams are adopting the tool."

After: "Category revenue in the 2025 public dataset was $1.8 billion, up 11% from 2024.[^1] Team adoption could not be verified from a primary source."

### Vendor statistic used as neutral fact

Before: "Studies show our approach cuts onboarding time by 40%."

After: "The vendor's 2025 case study reports a 40% cut in onboarding time for 18 customers.[^2] No independent study confirming that figure was found."

### Stale pricing

Before: "The mid-tier plan costs about $50."

After: "The live pricing page, checked 2026-12-25, lists the mid-tier plan at $49 per user per month, billed annually.[^3]"

### Misquoted denominator

Before: "72% of companies use the product."

After: "72% of respondents in the vendor's customer survey said they use the product weekly.[^4] The survey did not measure companies outside that customer list."

### Unverified social proof

Before: "Users on social media say support replies in under an hour."

After: "Support reply time could not be verified. Social posts are not a measurement. The vendor status page, checked 2026-12-25, does not publish a reply-time SLA.[^5]"

## 4. Evidence Brief template

Use this skeleton in research mode. Keep the body short. Put raw citations in the References block.

```
# Evidence Brief: [question]

Date checked: [YYYY-MM-DD]
Mode: research

## Hypothesis and Go/No-Go Criteria

Day-1 hypothesis: [one falsifiable sentence]
Decision this would change: [the choice the reader faces]

Issue tree (2 to 3 facts that would confirm or kill the hypothesis):
1. [fact]
2. [fact]
3. [fact, if needed]

Go criteria:
- [concrete threshold]

No-go criteria:
- [result that kills the hypothesis]

What would have to be true:
- [assumption]
- [assumption]

## Verified Findings

| Claim | So what | Source tier | Date checked | URL | Caveats |
| --- | --- | --- | --- | --- | --- |
| [figure, unit, denominator, timeframe] | [implication for the decision] | [1 / 2 / 3 labeled] | [YYYY-MM-DD] | [live URL] | [sample, sponsor, proxy, conflict] |

Lead each finding in the narrative with the "so what?" takeaway, then the figure, then the footnote.

## Disconfirming Evidence and Limitations

- Counter-evidence search: [query]
- Result: [what you found, or none found]
- Conflicting numbers: [both figures, both sources]
- Sponsor bias: [who paid, and how that could tilt the claim]
- Material limitations: [sample, geography, date, method]

## Unverified Gaps

- [claim that could not be verified, and what source would settle it]

## References

[^1]: [Publisher]. [Title]. [YYYY-MM-DD or period]. [URL]. Checked [YYYY-MM-DD].
[^2]: [Publisher]. [Title]. [YYYY-MM-DD or period]. [URL]. Checked [YYYY-MM-DD]. Vendor claim: [sponsor, sample].
```

Findings table rules:

- One claim per row.
- The Claim cell holds the figure, unit, denominator, and timeframe.
- The So what cell is the takeaway `answer-first` can lift.
- Source tier is `1`, `2`, or `3 labeled`. Tier 4 does not appear.
- Date checked is required for pricing, stats, policies, and specs.
- Caveats hold sample size, sponsor, proxy use, and conflicts.

## 5. Citation and footnote formatting

Body footnotes:

- Use markdown footnotes (`[^1]`) when the output format supports them.
- If the format cannot render footnotes, use numbered superscripts in the body and the same numbers in the References block.
- Number footnotes in order of first appearance.
- One footnote can support one claim. Do not hang a paragraph of mixed claims on a single vague citation.

References block:

- Place it in the appendix, after Unverified Gaps.
- Each entry names the publisher, title, publication date or period, URL, and date checked.
- Label Tier 3 entries `Vendor claim:` and name the sponsor.
- Drop dead or 404 URLs. If a page moved, cite the live URL you opened.

Chart and table source lines, for handoff to `clean-visuals`:

```
Source: [Publisher], [Title], [period]. Checked [YYYY-MM-DD].
```

Examples:

```
Source: Vendor pricing page, mid-tier plan, checked 2026-12-25.
Source: National statistics office, category revenue table, 2025.
Source: Vendor customer survey, March 2024, n=412. Vendor claim.
```

Keep units, timeframes, and source names consistent between the findings table, the footnotes, and the `Source:` lines.

Strip `utm_source=` and similar tracking parameters from every cited URL.

## 6. Audit Mode output format

In audit mode, do not rewrite the draft. Extract claims, check them, and rank defects by severity.

Severity:

- `Critical`: a fabricated, unsourced, or false claim that would change the recommendation, a price, a legal or policy statement, or a headline number.
- `High`: a misquoted statistic, a stale volatile fact (pricing, policy, spec), a Tier 3 figure presented as neutral, or a dead primary link on a material claim.
- `Medium`: a missing denominator, timeframe, or unit; a secondary source used without tracing to origin; a limitation omitted next to a finding it affects.
- `Low`: a tracking parameter on a URL, a missing date checked on a stable fact, or a citation that is checkable but incomplete.

Output shape:

```
# Research audit: [document name]

Date checked: [YYYY-MM-DD]
Mode: audit

## Summary
- Critical: [n]
- High: [n]
- Medium: [n]
- Low: [n]
- Claims checked: [n]
- Could not verify: [n]

## Findings

### Critical
1. Quoted line: "[exact line from the draft]"
   Defect: [unsupported / outdated / misquoted / fabricated / unlabeled vendor claim]
   Checked against: [source, tier, date checked, URL]
   Fix: [cut, replace with the verified figure, or label could not verify]

### High
1. ...

### Medium
1. ...

### Low
1. ...

## Unverified Gaps
- [claim that could not be checked, and why]
```

Audit rules:

- Quote the draft line exactly.
- Name the defect in one phrase.
- Give the verified replacement only when you opened the source.
- Do not silently "improve" the author's claim with a number you did not check.
- If the draft is clean, say so and list the claims checked.

Maintained by [Treanor Digital](https://www.treanordigital.com).
