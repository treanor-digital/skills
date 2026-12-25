---
name: human-prose
description: Edit or audit AI-drafted reports, memos, emails, and web copy to remove statistical AI writing tells so the final text reads like natural human prose.
---

# Human prose

Use this skill as a final editing pass on any written deliverable before it is handed over. The goal is not to ban individual words. The goal is to catch the phrasing, rhythm, structure, and formatting habits that make AI-drafted text recognizable, so the finished piece reads like it was written by a thoughtful person.

This skill is Step 3 of the four-skill stack, after [grounded-research](../grounded-research/SKILL.md) and [answer-first](../answer-first/SKILL.md), and before [clean-visuals](../clean-visuals/SKILL.md). Keep footnotes, source labels (`self-reported`, vendor claim), material limitations, `Benchmark: not provided`, and the four unverified-state tags (`not found after searching`, `access-limited`, `conflicting sources`, `not checked`) exactly as written.

Quick pass: for a short email, apply the core wording rules and skip the full self-check list. Never skip source labeling or the no-invention rule.

The rules draw on the real-world patterns documented in Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), empirical 2026 stylometry research from Graphite and Mnemosyne Research Labs on how current models write, and the editing practices of working editors.

## Modes

rewrite is the default mode. Edit the draft with the minimum effective changes, keep the author's meaning and voice, and never add facts the draft does not contain.

audit mode does not change the text. Flag each AI tell by quoting the line and naming the pattern, for example `"...underscoring the need for change": trailing -ing analysis clause`, so the author can decide what to fix.

## Wording to watch

Skip inflated significance language such as "serves as a testament," "plays a pivotal role," "underscores the importance of," "represents a shift," or "marks a turning point." If a fact matters, state the concrete reason it matters.

Cut promotional, travel-guide tone from analytical or business writing ("boasts," "vibrant," "rich," "groundbreaking," "renowned," "seamlessly," "diverse array," "in the heart of").

Delete trailing -ing analysis clauses tacked onto the end of sentences ("...highlighting the importance of...", "...reflecting a broader trend...", "...ensuring a seamless..."). If the clause adds no new fact, remove it.

Watch for high-density clusters of AI vocabulary. Classic tells include "delve," "landscape," "tapestry," "foster," "nuanced," "multifaceted," "intricate," "realm," "leverage," "streamline," and "showcase." Newer models also lean on quiet evaluative filler such as "quietly," "steady," "deliberate," "measured," "dependable," "practical," "meaningful," "genuinely," and "load-bearing." Any single word can be right in context, but two or three in one paragraph signal machine prose.

Replace tradeoff-dodging phrases ("without sacrificing," "without losing," "without compromising," "without requiring") with the actual tradeoff, or cut them if no tradeoff is at stake.

Use contrast scaffolds and negative parallelism ("not just X, but Y," "not simply," "rather than relying," "rather than merely," "less like X and more like Y") only when you are drawing a real contrast, never as a default rhetorical crutch.

Use plain "is," "are," and "has" instead of dodging them with "serves as," "functions as," "features," or "maintains."

Drop false ranges ("from X to Y") when there is no real scale between the two items, and drop rule-of-three padding when you only have two real points.

Repeat the exact right term instead of cycling through awkward synonyms to avoid repetition.

Replace mannered metaphors with plain wording. Write "a setting worth changing" rather than "a dial worth turning."

## Structure, formatting, and rhythm

Structure is the strongest signal of AI writing, stronger than any individual word. AI drafts tend to lock every paragraph into a steady 18-to-24-word cadence. Mix short, direct sentences with longer ones, and let paragraph length vary too.

Cut repeated one-sentence dramatic openers such as "Speed wins." or "It worked." One can work; a habit of them reads as a template.

Cut the "fluff sandwich," where a vague opener sets up the real point and a vague restatement closes it. Keep the middle and drop the bread.

Skip announce-then-answer phrasing and signposting ("This section examines...", "Having established X...", "more on that below"). Say the thing instead of announcing that you will say it.

Skip the canned "Despite challenges... looking ahead" structure and stanceless conclusions such as "Ultimately..." or "Only time will tell." End on the last real point.

Avoid em dashes, and use colons sparingly. Commas, periods, and parentheses almost always read more naturally.

Use sentence case for headings ("Market channel structure," not "Market Channel Structure"). Do not place horizontal rules directly above headings, and do not use emoji as formatting, section dividers, or list markers.

Default to plain prose paragraphs over bullet lists with bold lead-in labels ("**Point A:** explanation"). Use lists only for genuinely parallel, scannable items, and save boldface for real emphasis. One exception is an executive summary where each bullet is a full-sentence takeaway backed by numbers.

Remove leftover chatbot framing before delivery: meta openers ("Here is a breakdown:") and polite sign-offs ("I hope this helps!"). Cut throat-clearing filler. Source labels, caveats, limitations, `self-reported` tags, `Benchmark: not provided`, and the four unverified-state tags are content, not hedging. Keep them.

## What makes prose feel human

Removing tells is only half the job. These checks keep the result natural rather than merely scrubbed.

The portability test: if a sentence could be pasted unchanged onto any other company's page, cut it or ground it in a real detail.

Never invent specifics. Do not fabricate a number, name, date, quote, or anecdote to sound human. If the source lacks detail, shorten the sentence plainly.

Use the minimum effective edit. Fix the tells without flattening strong human sentences into sterile, voiceless prose.

Start from real input, not a blank prompt. Polishing a generic AI-generated paragraph still reads like an AI wrote it. Whenever possible, start from the author's own rough notes, a real customer moment, a specific observation, or a clear opinion. If a draft is generic and lacks real material, ask the writer for two or three concrete details instead of smoothing over the gap.

Drop the impersonal textbook-explainer voice. Watch for detached third-person framing ("Businesses that...", "Modern teams need...", "In today's market...") that sounds like an encyclopedia entry instead of one person talking to another. Write directly to the reader when the format allows it.

This skill is an editorial pass for human readers, not a tool for getting past AI detectors.

## Sourcing and links

Replace vague attribution ("experts say," "industry reports show," "observers note") with a named, checkable source, or keep the exact unverified state from `grounded-research` when one is present (`not found after searching`, `access-limited`, `conflicting sources`, or `not checked`).

Strip tracking parameters such as `utm_source=` from any cited URL.

## Before and after

Before: "The redesigned checkout flow streamlines purchases without sacrificing accuracy, ensuring a seamless experience for every customer."

After: "The redesigned checkout makes buying simpler and keeps purchases accurate."

The source sentence gives no numbers, so the rewrite does not add any.

Before: "It is not just a website update, it is a pivotal shift in how local buyers discover services."

After: "The website update changes how local buyers find services."

Before: "Scheduling is important for any service business. Missed appointments cost shops time and money. Ultimately, scheduling plays a key role in success."

After: "Missed appointments cost shops time and money."

## Final self-check

Before delivering any draft, scan it once from top to bottom:

- Are any sentences carrying trailing -ing clauses, inflated significance phrases, tradeoff-dodging phrases, contrast scaffolds, or clusters of AI vocabulary?
- Does the structure repeat dramatic one-line openers, fluff sandwiches, signposting, or stanceless endings, and does sentence length vary naturally?
- Do any em dashes, bold-label bullet lists, Title Case headings, chatbot framing, or `utm_source=` parameters remain?
- Could any sentence pass the portability test unchanged, and was any specific invented to make the text sound human?
- Is every claim backed by a named source or the exact unverified state from `grounded-research` when one is present? Are footnotes, `self-reported` labels, and material limitations still in place?

If a flagged word is the exact technical term or the clearest way to say something, keep it. Good judgment beats a mechanical find-and-replace.

Maintained by [Treanor Digital](https://www.treanordigital.com).
