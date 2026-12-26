# Player Voice roadmap

**Analyst profile** — I’m a mid-level BI analyst with 1.5 years of experience. In this project, I’ll trace a complaint from a Steam review through SQL to a Power BI measure, verify the result under different filters and explain what the evidence supports.

**Goal** — Help a product manager decide which complaints about Cyberpunk 2077, The Witcher 3 and their DLCs deserve investigation after a patch. Demonstrate one defensible finding in four minutes.

See [AGENTS.md](AGENTS.md) for how to collaborate, the zero-cost architecture and proposed analytical rules.

## 0. Understand the decision

See [Business context v1.0](docs/business-context.md) for the stakeholder question, decision criteria, limitations and intended outcomes.

> Simulated product manager brief — We just shipped an update. At our next triage meeting, what player feedback, if any, should we ask the team to investigate first? What makes you say that?

- [x] Describe the decision in your own words. Identify what would justify investigating now, monitoring or asking for more evidence.
- [x] List what you would want to know before opening Steam. Separate those questions from assumptions about the available data.
- [ ] Inspect a small exploratory sample of positive and negative reviews with the user. Compare the text with the available fields. Mark what is observed, inferred or missing. Do not estimate prevalence from hand-picked examples.
- [ ] Pick one question and trace it from review to proposed measure. Explain the denominator, comparison period, possible alternative explanations and what would change the recommendation.

**Done when** the analyst can explain what Steam reviews can establish, what they cannot and which question to test first.

### My decision criteria as the analyst

I want to identify the main difficulties players report after an update and help the product manager decide which to investigate first.

- **Investigate immediately** when credible reports describe a problem that prevents play or causes irreversible loss of progress. A sharp rise in reports adds urgency, but a low share can still justify investigation.
- **Consider investigating next** when the share of reviews reporting a less severe issue rises sharply and no severe issue takes priority.
- **Monitor** when the reported impact on gameplay is minor and the share of reviews reporting the issue remains stable. Reassess if that share rises or players report more serious consequences.
- **Request more evidence** when feedback is ambiguous, for example when I can't tell whether a reviewer still experiences a problem.

**Open question** — For less severe issues, how large a change warrants investigation given the review counts?

### What we learned before opening Steam

**The decision** — If QA can investigate only one issue today, which one should come first, and what evidence would change that choice? All examples below are synthetic. We haven't examined real reviews yet.

**My reasoning as the analyst**

- I give extra weight to issues that stop people from playing. In the first exercise I chose crashes over save-loading failures because crash mentions rose sharply and crashes can interrupt play. I'd still want to know whether players could recover their saves.
- I want to read what players actually said. A keyword helps me find a topic. Even in a negative review, “They fixed the crashes, but the AI is still terrible” is a crash mention with no current crash complaint.
- I initially considered comparing groups by playtime. For now, keep hours played at review as a data column only. We still need to check whether that field is available and how often it's missing. Hours played alone can't tell us when a problem started.

**Why I need both counts and shares**

This earlier exercise uses only negative reviews. It illustrates how the denominator affects the result. We lack the positive reviews needed to recalculate it for all reviews. Count each negative review mentioning crashes once, then divide by all negative reviews in that period, including those with no recognized topic.

| Synthetic scenario | Negative reviews mentioning crashes | All negative reviews | Crash mention share | Change from before |
|---|---:|---:|---:|---:|
| Before the update | 25 | 500 | 5% | — |
| After A | 120 | 500 | 24% | +19 percentage points |
| After B | 120 | 3,000 | 4% | −1 percentage point |

In A, crashes became much more prominent. In B, more reviews mentioned crashes, but other negative feedback grew faster. Neither scenario tells us how often the game crashed or whether the update caused it.

**Suggested checks before making a recommendation**

- **Check the text** before prioritizing a spike. Look for current complaints and assess their impact on gameplay.
- **Monitor** when the reported impact is minor and the share is stable. Revisit if the share rises or players describe more serious consequences.
- **Ask for more evidence** when the wording is ambiguous or coverage is incomplete. To assess overall reception, include positive reviews too. With 3,000 negative reviews, the recommendation rate could be 90% with 27,000 positives or 40% with 2,000 positives.

**Next question for real Cyberpunk 2077 reviews** — Can we distinguish a current crash complaint from praise for a fix, a denial or an unclear mention? Read positive and negative examples together, check playtime at review and record uncertain cases before choosing topic rules.

### Decision notes

Add a short entry at each meaningful choice. Keep early hypotheses separate from later findings.

| Question | Evidence | Alternatives | Decision and reason | Remaining uncertainty |
|---|---|---|---|---|
| What if a nearby patch limits the comparison? | In a synthetic scenario, 5,000 reviews arrived in four complete days before the next patch. | Suppress comparisons under a week or show them without a warning. | The analyst chose equal windows and a warning that the short comparison shows initial reactions only. | Review volume cannot establish persistence. Check actual patch spacing and counts on both sides. |
| Should playtime appear in the report? | No current triage decision requires playtime groups. | Show recommendation rate or topic share by playtime. | The analyst chose to keep playtime at review as a column only and defer dashboard use. | Revisit if a specific investigation needs it. |
| How will we judge success? | The overview can support triage. Reviewers’ playtime alone cannot establish engagement across all players. | Judge the analysis by subsequent changes in feedback and playtime. | The analyst chose to assess whether the product manager can justify a priority and communicate a next step. Feedback and engagement are intended outcomes. | Actual impact depends on follow-up actions and further measurement. |
| What can we conclude from a rise in crash mentions? | In a synthetic example, mentions rose while recorded crashes per 1,000 active players stayed flat. | Infer a higher crash rate from review mentions. | The analyst chose to document the lack of internal evidence and use reviews to prioritize investigation. | Incident rates and technical causes require additional evidence. |
| How long should we compare feedback around an update? | Each 14-day period covers two weekly cycles. Review volumes remain unknown. | Seven days may overemphasize initial reactions. A month may include unrelated events. | The analyst chose 14 days per side provisionally to allow time for recurring reports while keeping the assessment timely. | Check daily counts, coverage and whether reports persist into week two. Severe reports can prompt earlier action. |
| When should a minor issue move beyond monitoring? | In a synthetic example, complaints rose from 200 to 1,500 out of 10,000 reviews per period, up 13 percentage points. | Continue monitoring because gameplay remains possible. | The analyst would consider investigation given the sharp rise, with severe issues taking priority. | This example sets no general threshold. |
| Can severity alone justify investigation? | In a synthetic scenario, 3 of 10,000 reviews (0.03%) reported permanent loss of progress. | Wait for more reports. | The analyst chose immediate investigation because the loss is severe and other players could be at risk. | QA still needs to verify the issue and determine who may be affected. |
| How should playtime influence triage? | In a synthetic exercise, 20 of 100 reviews under 10 hours reported crashes (20%), compared with 80 of 1,000 over 100 hours (8%). | Give complaints different priority based on hours played. | The analyst initially considered using playtime to guide investigation while judging complaints by their impact and prevalence. | These shares cannot establish crash frequency per hour or when crashes occurred. |
| How should the portfolio describe my role? | I have 1.5 years of BI experience. | Describe a future career goal. | I chose to present my current role as a mid-level BI analyst. | This wording change leaves the technical scope unchanged. |
| Which reviews count toward topic share? | A positive review can describe a problem and a negative one can praise a fix. | Restrict the analysis to negative reviews. | The analyst chose all reviews. This measures how often a topic appears across the full selection. | Inspect the text before interpreting mentions as complaints. |
| Which issue should QA investigate first in the synthetic exercise? | Crash mentions rose from 25 to 120 and save-loading mentions from 0 to 8, with 500 negative reviews per period. | Investigate save loading first or request more evidence. | The analyst chose crashes because of the sharp rise and concern about gameplay disruption. | Posting a review does not establish severity. Check whether crashes recur or block progress. These figures are illustrative. |

**Data flow** — Steam → Python → DuckDB (raw, staging, reporting) → local CSV files → Power Query → Power BI Desktop. Run the pipeline locally, then click Refresh in Desktop. Use a single folder parameter for the exports and explicitly set column types, especially review IDs as text.

## Product coverage

Start with Cyberpunk 2077, then repeat the same workflow for The Witcher 3 and each expansion. Keep a configurable catalog with Steam app ID, parent game ID, name and product type.

| Game | Base app ID | Initial expansion apps |
|---|---|---|
| Cyberpunk 2077 | 1091500 | [Phantom Liberty](https://store.steampowered.com/app/2138330/) (2138330) |
| The Witcher 3 Wild Hunt | 292030 | [Hearts of Stone](https://store.steampowered.com/app/378649/) (378649), [Blood and Wine](https://store.steampowered.com/app/378648/) (378648) |

- [ ] Inventory smaller and free DLCs for both games. Check each for an independent Steam review feed. Document unavailable feeds and track explicit mentions in base-game text separately.
- [ ] Validate pagination, playtime availability, review counts and date ranges per app. Keep checkpoints and coverage separate. Use all available reviews for smaller feeds.
- [ ] Add linked game and product selectors to the same report. Default to one product at a time. Attribute each review to the app it was posted on, regardless of which DLC it mentions.
- [ ] Map patches to affected apps. For expansion launches, compare base-game reviews around launch and summarize expansion reviews from launch onward. Never treat a missing pre-launch baseline as zero.

## 1. Prove the data path

- [ ] Configure game ID 1091500, English, all purchase types and a documented off-topic review policy. Keep local data, logs and populated report files out of Git.
- [ ] Fetch two consecutive pages of recent reviews using the Steam cursor. Inspect review IDs, recommendation, text, creation and update timestamps and playtime at review.
- [ ] Load the sample into DuckDB, export a daily summary and import it into Power BI Desktop.

**Done when** the daily counts and positive totals agree across Python, SQL and Desktop. Record the observed date range before choosing a patch.

## 2. Build a repeatable import

- [ ] Save original JSON privately. Log page and row counts, retry temporary failures with increasing delays and advance checkpoints only after successful loads.
- [ ] Backfill in creation order, newest first. Aim for 20,000–50,000 reviews, giving complete comparison windows priority. Use a separate update-ordered pass for edits.
- [ ] Flatten fields in SQL, convert timestamps to UTC and minutes to hours. Preserve unknown playtime, retain observed versions and select the latest per review ID.

**Done when** replaying a batch adds no duplicates, an interrupted load resumes safely and an edited test review updates the current row while retaining its previous version.

## 3. Choose a patch and validate coverage

- [ ] Inspect daily counts and import logs for gaps. Record game ID, patch name, release date and official notes URL in a small CSV.
- [ ] Use 14 complete UTC days per side by default. Shorten both sides equally to fit between adjacent updates affecting the product, excluding all release days. Test a four-day window and suppress comparisons with zero usable days or missing coverage.
- [ ] Check for missing IDs, invalid timestamps and duplicate current rows. Calculate both sample sizes and recommendation rates independently in SQL.

**Done when** one patch has two complete windows and a test with missing coverage suppresses the comparison.

## 4. Check what players mention

- [ ] Write transparent keyword rules for performance, crashes, bugs, story, gameplay, graphics, value and controls. Allow multiple topics per review.
- [ ] Review a sample of tagged and untagged text, document errors and refine rules. Check for duplicate pairs and unmatched IDs.
- [ ] Rank changes in topic share. Divide distinct reviews mentioning each topic by all distinct reviews in the selection, including both recommendations and untagged reviews. Verify that selecting a topic leaves the denominator unchanged.

**Done when** a two-topic review counts once overall and once per topic. Inspect examples for actual complaints because a mention can express praise.

## 5. Establish a credible baseline before optimizing

- [ ] Before building either version, map each proposed visual to a question, supporting evidence and possible action. Revise the sketch together, then use the same agreed design for both benchmarks.

- [ ] Freeze a local input snapshot and record its date, filters, row counts, hardware and software versions. Keep the snapshot private.
- [ ] Build a working wide Import model with one row per review, topic flags and more calculations in DAX. Use the same report page, interactions and business definitions in both versions. Avoid artificial slowdowns.
- [ ] Verify both versions against SQL for totals, overlapping topics, missing playtime and incomplete periods. Save expected results before tuning.
- [ ] Capture model memory in DAX Studio, full Desktop refresh elapsed time and per-visual DAX query time in Performance Analyzer. Keep visual rendering time separate. Record the exact steps and retain sanitized evidence.
- [ ] Run each scenario five times per version under matching conditions. Report median and range, separating cold and warm queries. Compare the default view, a patch selection and a topic filter. Report regressions and unchanged results too.

**Done when** the baseline is reproducible and correct. Finish the comparison after phase 6. If several changes land together, attribute the result to the combined redesign.

## 6. Build the one-page report and compare models

Use one overview shared by both games and their DLCs. The only optional second page is a hidden review-detail drill-through. The layout below is a hypothesis to revisit after exploration. Mockup values are illustrative.

| Position | Content and interaction |
|---|---|
| Header | Player Voice · Steam Review Intelligence. One grouped product picker and a date range. Default to the last 90 complete UTC days when available. Display actual coverage. |
| KPI row | Total reviews, recommendation rate and negative reviews. Compare counts in percent and rate in percentage points against the preceding equal-length period. Label the baseline once. Omit changes for incomplete periods or undefined denominators. |
| Middle left, two thirds | Daily recommendation rate line and review volume columns with labeled axes. Mark the selected patch. Show counts in tooltips and leave the rate blank on days without reviews. |
| Middle right | Rank topics by share of all distinct reviews mentioning each topic in the selected range. Show counts and explain overlap. Include the patch-window change in share in the tooltip when available. |
| Bottom | Local patch picker for the selected product and range. Show days per side (up to 14), rates, counts and percentage-point change. Flag shortened windows as initial reactions only. If either window falls outside the range or lacks coverage, explain why the comparison is unavailable. |
| Footer | Last refresh in UTC, language and purchase scope. Enable View review details after a topic selection if drill-through is implemented. |

- [ ] Keep overall KPIs stable on topic selection. Pass product, dates and topic to details. Test that the distinct review count matches the topic bar and Back restores the overview.
- [ ] Show date, recommendation and feedback only. Exclude Steam IDs and personal details. Use cleared excerpts or labeled synthetic examples for public materials.
- [ ] Export FactReviews, BridgeReviewTopic, topic, date, game and language dimensions, plus a disconnected patch selector.
- [ ] Show review count, recommendation rate, negative count, coverage, filters and refresh time.
- [ ] Plot daily recommendation rate and volume with a patch marker. Show both sample sizes, the change in percentage points and topic mention shares across all reviews.

**Done when** DAX agrees with the SQL checks, including under filters, and incomplete comparisons remain hidden.

## 7. Document decisions as the project develops

Start these records during phase 1. Update them when measurements change a decision.

- [ ] Write three one-page architecture decision records. Include constraints, alternatives, trade-offs, decision, evidence and when to revisit.
  - Import vs DirectQuery vs Direct Lake. Choose Import for local CSV exports. Explain what infrastructure the alternatives would require.
  - Wide table vs star schema with a topic bridge. Evaluate correctness, usability and measured cost.
  - DuckDB SQL vs DAX. Stage stable transformations in SQL and keep filter-sensitive calculations in DAX. Document when dbt would justify extra setup.
- [ ] Write 1–2 pages of BI standards covering naming, DAX formatting, display folders, project layout, Power Query types and parameters, accessible visuals and missing-data labels.
- [ ] Diagram lineage from Steam and patch CSV through DuckDB and Power Query to report visuals. Maintain a measure dictionary with definition, grain, numerator, denominator, filter behavior, units, blank handling and validation case.
- [ ] Explain studio-scale changes such as centralized storage, orchestration, access controls, monitoring and testing with concurrent users. Separate proposals from tested results.

**Done when** another developer can trace a KPI back to source and explain why it changes under a filter.

## 8. Present the finding and package the portfolio

- [ ] Select one trend, inspect anonymized examples and recommend a specific follow-up. Explain self-selection, later edits and why timing alone cannot establish causation.
- [ ] Prepare a README with setup steps, architecture, tests, limitations, report screenshot and a link to the walkthrough. Check all public materials for personal data.
- [ ] Rehearse the demo with a timer and keep detailed import tests and model checks available for follow-up questions.

**Done when** a fresh local run reproduces the report, both games and all three expansions have been checked through the same configurable pipeline and viewers can understand the result without a Power BI account.

### Release checklist

- [ ] Lead the GitHub README with the product decision, finding and measured trade-offs. Include architecture, setup, refresh, validation and limitations. Test the instructions from a clean checkout.
- [ ] Write a 1–2 page PDF case study covering the decision, outcome, approach, evidence and lessons. Distinguish a proposed investigation from demonstrated product impact.
- [ ] Record a 3–5 minute walkthrough, targeting four minutes. Open with the result, show the dashboard and one measured trade-off, then close with the recommended investigation.
- [ ] Review [Steam terms](https://steamcommunity.com/dev/apiterms) and [review documentation](https://partner.steamgames.com/doc/store/getreviews) before public release. Keep raw text, identifiers, populated models and unsanitized traces private. Use clearly labeled synthetic demo data wherever sharing rights remain unclear. Avoid [Publish to web](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-publish-to-web).
- [ ] Link screenshots, case study, video and repository from one portfolio entry. Check links while signed out before adding the entry to the CV and application.

## References

[Steam review endpoint](https://partner.steamgames.com/doc/store/getreviews) · [DuckDB licensing](https://duckdb.org/faq) · [Power BI Desktop download](https://learn.microsoft.com/en-us/power-bi/fundamentals/desktop-get-the-desktop) · [Power BI sharing limits](https://learn.microsoft.com/en-us/power-bi/fundamentals/service-features-license-type)
