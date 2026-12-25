# Answer first: formats and examples

Companion to [SKILL.md](../SKILL.md). Use the section that matches the deliverable. Skip any part that has nothing to say.

## 1. Reports, audits, and strategy briefs

1. Executive summary, right after the title and before any contents page. Most of it goes to the answer:
   - The situation in one or two sentences, then the recommendation.
   - Expected impact, in numbers only when the evidence has them.
   - The decision needed: what, who decides, and by when.
   - What would change the answer.
   - Cut every line that does not help the reader decide. "We reviewed" and "we analyzed" go to the method note.
2. Body, one section per supporting point. Lead with the takeaway, then the proof. Use a chart or table only when it proves the heading above it.
3. Options, if there is a choice: a table with the same criteria for each, and one recommended.
4. Action plan: step, owner, date, and how they will know it is done.
5. Hard questions: two or three, answered briefly.
6. Sources, limitations, and gaps in plain language. Raw data and logs go in an appendix.

Before:
> Over the past week we crawled 142 pages, checked robots.txt, ran Lighthouse, reviewed schema markup, and tested 20 queries. We found that GPTBot is blocked in robots.txt, only the homepage has Organization schema, and several service pages are under 300 words.

After:
> Unblock GPTBot in robots.txt first, then add Organization schema beyond the homepage and expand the thin service pages.
>
> Right now robots.txt blocks GPTBot, only the homepage has that schema, and several service pages are under 300 words.

The crawl details move to the method note. The draft never said how often the site appeared in the 20 queries, so the rewrite does not claim it.

## 2. Proposals

1. The client's situation in their terms, the cost of doing nothing, and the recommended path.
2. Why this plan works: two to four points tied to outcomes, not a task list.
3. Options and price in one table, with one recommended.
4. Timeline, what you need from them, and the exact approval, including who gives it.
5. What would change the recommendation, and the likeliest objections.

## 3. Emails

- Subject: the action or decision, the topic, and the deadline if there is one.
- First two sentences: the answer or the ask. For bad news, give the fact first and the ask right after.
- Two to four short supporting points.
- Close with who needs to do what, by when.

Before a high-stakes email, reread it as the recipient. What will they assume, what is missing, and what could be misread?

To push back, tie the disagreement to the other person's goal, give the reason, and offer the alternative, in under four sentences.

Before:
> Hi Dana, I wanted to share an update on the returns project. Earlier today I got the October returns export and spent some time sorting it. It turns out most returns came from two product lines, and a lot of them listed "wrong size" as the reason. Because of this, I think we should update the size guide on those two lines before the holiday rush. Let me know your thoughts.

After:
> Subject: OK to update the size guide on two product lines before the holiday rush?
>
> Hi Dana,
>
> I'd like to update the size guide on two product lines before the holiday rush. Most October returns came from those two lines, and a lot of them listed "wrong size" as the reason.
>
> Do you agree?

The draft gives no counts, so the rewrite keeps "most" and "a lot."

## 4. Slide decks

1. Write the ghost deck first: each slide's title as a full-sentence takeaway, plus the exhibit that proves it.
2. Read the titles in order. They should work as the executive summary.
3. One message per slide. Two unrelated points need two slides.
4. An executive summary slide comes right after the title: full-sentence takeaways, each with its numbers.
5. End on the decision and next steps, not "Questions?" or "Thank you."
6. Every number has a source line on the slide. A limitation that could change the decision also stays on the slide. Longer provenance goes in the notes for a live deck, or the appendix for a reading deck.

Example storyline:

1. Move the spring budget from print circulars to email and local search, because print brought in fewer store visits per dollar this year.
2. Print produced fewer visits per dollar than email or local search.
3. Email drove the most repeat visits from loyalty members.
4. Local search reached new shoppers at a lower cost per visit than print.
5. Shift the budget in two steps, and review visits per dollar after four weeks.

## 5. Status updates

1. Status (on track, at risk, or blocked) and the one reason.
2. Decisions or help needed, from whom, by when.
3. What changed or shipped, not a diary.
4. Next milestones with dates.

With several workstreams, repeat this order for each.

## 6. Spreadsheets

- A Summary tab comes first: the takeaway in one sentence, then the 3 to 5 numbers that prove it, pulled by formula, then any ask.
- Then analysis tabs, raw data, and a Sources tab last. The Sources tab lists title, tier, origins, date pulled, locator, URL, filters, and gaps.
- One table per tab, starting at A1, with a frozen header row and no merged cells or blank rows.
- Headers carry units ("Revenue (USD)"). Dates are YYYY-MM-DD.
- Inputs are separate from formulas and marked. No hard-coded numbers in formulas.

## 7. When a draft feels cluttered

- Could one fact sit under two headings? The groups overlap, so redraw the line.
- What would a skeptic raise that is missing? Add it, or state the scope.
- Are all items in a list the same kind of thing? If not, split the list.

Maintained by [Treanor Digital](https://www.treanordigital.com).
