# Grounded research: grading, templates, and audit format

Companion to [SKILL.md](../SKILL.md). Read it when grading a doubtful source, writing an Evidence Brief, formatting citations, or running an audit. Examples are illustrative.

## 1. Grading doubtful sources

- Could a skeptical reader open the same page and see the same figure? If not, it is not proof.
- Does the publisher benefit from the claim ("fastest," "cuts costs 40%")? Then it is Tier 3 until an independent source confirms it.
- Sponsored, partner, and contributor content is Tier 3 even on a major masthead. Look for `/sponsored/`, `/partner-content/`, "paid post," or "produced with."
- Tier is topical. A national paper can be Tier 2 on what a regulator announced and weak on what a preprint means.

Signs that many links share one origin: a shared wire credit, near-identical phrasing, the same odd-precision figure, or a burst of stories after one press release.

A proxy is allowed only when the real measure is unavailable, and the brief must say what it stands in for.

## 2. Plain wording for the finished deliverable

The exact tags belong in the Evidence Brief, working drafts, and a spreadsheet's Sources tab. Everywhere else, including the References block, replace them. Never drop the gap or make it sound more certain.

| Working tag | Plain wording |
| --- | --- |
| `not found after searching` | "We looked for a source for this and did not find one." |
| `access-limited` | "The source is behind a paywall or login, so we could not confirm this." |
| `conflicting sources` | "Sources disagree on this figure," then both figures and dates |
| `not checked` | "We have not verified this." |
| `self-reported` | "The company reports..." |
| `[4 URLs, 1 origin]` | "Four articles repeat the same original source." |

`human-prose` makes this swap. If it is not in the chain, the last skill to run does it.

## 3. Rewriting weak claims

| Before | After |
| --- | --- |
| "Studies show our approach cuts onboarding time by 40%." | "The vendor's 2025 case study reports a 40% cut in onboarding time for 18 customers.[^1] No independent study confirming it was found." |
| "The mid-tier plan costs about $50." | "The live pricing page, checked 2026-12-25, lists the mid-tier plan at $49 per user per month, billed annually.[^2]" |
| "72% of companies use the product." | "72% of respondents in the vendor's customer survey said they use the product weekly.[^3] The survey did not cover other companies." |

## 4. Evidence Brief template

```
# Evidence Brief: [question]

Date checked: [YYYY-MM-DD]
Decision this informs: [choice the reader faces]
Restated question: [if the original was loaded]
Hypothesis: [one falsifiable sentence], [confirmed / killed / undecided]
Would be disproved by: [result], [searched, and what was found]

## Findings

| So what | Claim (figure, population, period, unit, certainty) | Tier and origins | Source, locator, and exact passage | Limits |
| --- | --- | --- | --- | --- |

## Evidence against and limitations
- [counter-evidence search and result, conflicting figures, sponsor bias, sample limits]

## Unverified gaps
- [claim]: [state]. [what would settle it]

## References
[^1]: [Publisher]. [Title]. [period]. [URL]. Checked [YYYY-MM-DD]. [Section, table, or page].
```

One claim per row. Quote the supporting passage for any claim the conclusion depends on, and keep it short.

## 5. Citations

- Markdown: `[^1]`. HTML: `<sup><a href="#ref-1">1</a></sup>` linked to `id="ref-1"`, because browsers print `[^1]` as literal text. PowerPoint, Word, and PDF: real superscripts or endnotes.
- Spreadsheet: a Sources tab with title, tier, origins, date pulled, locator, URL, and gaps.
- Chart and table source line: `Source: [Publisher], [Title], [period].` Add `Checked [YYYY-MM-DD]` for outside sources that can change, not for the client's own records. Vendor labels go after it.
- Remove `utm_` tracking parameters and dead links.

## 6. Audit format

The reader is an editor or owner deciding what to fix. State each problem once, in one table, with wording they can paste. Do not add a summary table and then repeat the same items in detail.

```
# Fact-check: [document]

[Verdict: publish, fix first, or hold. How many claims are wrong, how many have no source, and the two that matter most.]
[What it was checked against, and when.]

## Fix before publishing
| # | Severity | Draft says | What the source says | Replace with |
| --- | --- | --- | --- | --- |
| 1 | Critical | "[exact line]" | [fact, source, locator] | "[paste-ready wording]" or cut |

## Needs a source, or cut
| Draft says | What would settle it |

## Checks out
- [claim] ([source])

## Decisions and questions
- [what only the editor or writer can answer]
```

Severity:

- Critical: false or fabricated, and it would change a decision, a price, a legal statement, or the headline claim. Use it sparingly, because if most items are critical the ranking tells the editor nothing.
- High: misquoted, outdated, or overstated, or a vendor claim or repeated press release presented as independent.
- Medium: missing population, period, or unit, or no source.
- Low: incomplete citation or missing date.

Rules:

- Check the headline and the framing ("time is short," "independent coverage") as claims too.
- For a claim that is half right, say which part is wrong.
- Offer replacement wording only from a source you opened.
- No source found means unsupported, not false. Do not guess at how an error happened.
- Note facts that will go stale before publication.
- The cover note names every problem at least briefly, so someone who reads only the note misses nothing serious.

Maintained by [Treanor Digital](https://www.treanordigital.com).
