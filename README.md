# Player Voice

**After a game update, which player complaint, if any, should QA investigate first?**

Player Voice is an independent BI portfolio project based on a simulated product management brief. I’m designing a one-page Power BI report to help a product manager decide what to investigate, what to monitor and where to ask for more evidence.

**Project status — Planning and discovery.** The [business brief and decision criteria](docs/business-context.md) are documented. The pipeline and report are still in design. My next step is to examine positive and negative Cyberpunk 2077 reviews together with their Steam metadata. There are no findings yet.

## What would change the decision?

A few credible reports of permanent progress loss could justify immediate investigation. A more common issue with minor gameplay impact might warrant monitoring. To weigh those cases, I’ll ask three questions.

1. How did review volume and the share of reviewers recommending the game change around the update?
2. Which topics appeared in a larger share of reviews, and how many reviews account for each change?
3. What happened to players, and could they continue playing or recover their progress?

**Synthetic example** — “The crashes are gone, but I still can’t load my save.” This review mentions crashes and describes a current save-loading problem. Counting it as a new crash complaint could send QA in the wrong direction.

## Planned analysis

I’ll start with English-language Steam reviews across all purchase types for **Cyberpunk 2077**. Once the workflow is verified, I’ll extend it to **The Witcher 3**, **Phantom Liberty**, **Hearts of Stone** and **Blood and Wine**. Reviews stay with the product they were posted on, even when they mention an expansion.

| Measure | How I’ll calculate it |
|---|---|
| Recommendation rate | Reviews recommending the product divided by all reviews in the selection |
| Topic mention share | Distinct reviews mentioning a topic divided by all distinct reviews in the selection, including positive, negative and untagged reviews |

One review can mention several topics, so topic shares can add up to more than 100%. I’ll inspect review text from both periods before interpreting a change in mentions as evidence of a current complaint.

**Patch comparisons** will cover 14 complete UTC days before and after each update, excluding release day. If a nearby update affects the same product, I’ll shorten both windows equally and flag the result as an initial reaction. The report will show the duration, both review counts and changes in percentage points. Missing coverage will suppress the comparison.

Steam reviewers choose whether to post, and later edits can change what a review says. Reviews alone cannot establish how often an issue affects the full player population or whether a patch caused it.

## Proposed local architecture

The workflow is designed to run on an existing Windows PC at no additional cost.

| Stage | Planned approach |
|---|---|
| Collect | Use Python to retrieve pages from the [Steam reviews endpoint](https://partner.steamgames.com/doc/store/getreviews) and keep original JSON responses private. |
| Transform | Use DuckDB SQL to preserve review versions, select one current row per review and assign topics using transparent keyword rules. |
| Model | Import curated CSVs through Power Query into Power BI Desktop. Link reviews to topics through a bridge table and use a disconnected patch selector for date comparisons. |
| Validate | Check DAX results against SQL under different filters. Compare a wide table and a star schema using the same data and visuals, measuring model size, refresh time and query performance. |

See the [project roadmap](ROADMAP.md) for milestones, decisions and validation checks.

This project has no affiliation with CD PROJEKT RED or Valve.
