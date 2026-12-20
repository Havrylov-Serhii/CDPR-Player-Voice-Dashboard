# Player Voice — Business context

**Version 1.0** · Independent portfolio project based on a simulated product management request. No affiliation with CD PROJEKT RED or Valve.

## The decision

**Which player complaints, if any, should the product manager ask the team to investigate first after a game update?**

At the next triage meeting, the product manager needs to decide where to spend limited investigation time. A rise in reports can reflect a rise in overall review activity. A less frequent issue may still prevent people from playing.

The analysis will help the product manager weigh how widely reviewers describe a problem, how that changed around the update and how seriously it affects gameplay. The outcome should be a recommendation to investigate, monitor or gather more evidence.

## Questions for the triage meeting

1. How did review volume and the share of reviewers recommending the game change around the update?
2. Which topics appeared in a larger share of reviews, and how many reviews account for each change?
3. What do reviewers say actually happened? Can they continue playing or recover from the problem?
4. Is the issue reported in a larger share of reviews within a particular playtime group, and could that help QA narrow its investigation?

Use hours played at the time of review to guide follow-up. Playtime alone determines neither the priority of a complaint nor when the issue occurred.

## How to choose the next action

| Action | When to recommend it | Follow-up |
|---|---|---|
| Investigate immediately | Credible reports describe a problem that prevents play or causes irreversible loss of progress, even if few reviewers report it. | Ask QA to reproduce the issue and identify which players may be at risk. |
| Consider investigating next | The share of reviews reporting a less severe issue rises sharply and no severe issue takes priority. | Check that the reports describe the same current problem and identify what QA should test. |
| Monitor | The reported impact is minor and the share of reviews reporting the issue remains stable. | Reassess if the share rises or the reported impact worsens. |
| Request more evidence | The feedback is ambiguous or the available reviews leave the impact unclear. | Identify the missing detail and seek evidence that would change the decision. |

Judge the size of a change alongside the review counts in both periods. A rise in topic mentions alone cannot establish that complaints increased.

## Scope and evidence

Start with English-language Steam reviews of Cyberpunk 2077 across all purchase types. Planned coverage also includes The Witcher 3, Phantom Liberty, Hearts of Stone and Blood and Wine. Assess each product separately where it has its own review feed. An expansion mentioned in a base-game review stays attributed to the base game.

The initial comparison covers 14 complete UTC days before and 14 after each selected update, excluding release day. The aim is to capture recurring reports while keeping the assessment timely. Check daily review counts and coverage to see whether this window works for each product.

Show both review counts and withhold the comparison if either period is incomplete. Credible reports of severe problems can prompt immediate investigation while the team waits for the full comparison.

**How common is a topic?** Count each review mentioning it once and divide by all reviews in the same selection, including positive, negative and untagged reviews. A review can mention several topics. This approach captures problems reported by people who still recommend the game.

**Is it a current complaint?** Read examples from both periods before interpreting a change. A synthetic example illustrates the distinction. “The crashes are gone, but I still can't finish the quest” mentions crashes and reports a different problem. If the evidence only supports a rise in mentions, say so and leave the change in complaint frequency unresolved.

## Limitations

Steam reviewers choose whether to post, and this analysis covers only English-language reviews. Their reports cannot establish how many players experience an issue. Edits may reflect later experiences. Timing alone cannot establish that an update caused a problem.

This project uses public Steam reviews to prioritize investigations. We have no access to internal gameplay telemetry, crash logs or QA test results. Establishing how often incidents occur during play and what causes them requires additional evidence.

## Success criteria

The analysis succeeds if the product manager can use one overview to do three things at the triage meeting.

- Identify which issue deserves attention first or explain why no clear priority emerges.
- Support that judgment with review counts, changes in topic share and examples of the reported impact.
- Tell development and QA teams what to investigate or monitor and what evidence would change the recommendation.

## Intended business impact

Resolving issues identified through this analysis could improve player satisfaction, reduce the share of negative reviews and encourage players to spend more time playing. These are intended outcomes. A change in reviewers’ playtime alone cannot establish whether engagement increased across the player population.
