# Spotify Review Triage: PRD

My PRD for Spotify Review Triage, from the [blueprint template](https://github.com/chaekim96/product-blueprint/blob/main/prd-template.md). It was the final project for an AI/ML course and shipped before this file existed, so it was filled in afterward from the code, the git history, the README, [DECISIONS.md](../DECISIONS.md), [memo.md](../memo.md) and the [case page](https://chaekim.vercel.app/projects/spotify-review-triage) on 2026-12-26.

The course set the business question, the dataset, the label contract, the $10 cap and the grading rubric. So Discover and Define mostly record the brief I was given, not a problem I found.

Anything marked **TBD** needs my input. Nothing here is guessed: if the repo doesn't show it, it says so.

| Field | Value |
| --- | --- |
| Product | Spotify Review Triage |
| One-line pitch | A multi-agent LLM pipeline that turns 660,622 Spotify app reviews into one product priority, with every number traceable to a review. |
| Owner | Chae Kim |
| Builder | Claude Code (case page) |
| Theme | Its own: Inter on warm off-white `#f7f7f5`, green accent `#1d8a52`. Not Signal or Paper (see [design system](https://github.com/chaekim96/product-blueprint/blob/main/design-system.md)) |
| Mark accent | `#ff6a00` (see [accents in use](https://github.com/chaekim96/product-blueprint/blob/main/brand/marks.md#accents-in-use)) |
| Portfolio page | `/projects/spotify-review-triage` |
| Loop | 1 |
| Started | 2026-10-07 (first commit) |

---

## 1. Discover

**Problem in one sentence:** Nobody can read 660,000 reviews, and a model's labels are only useful if they're affordable, checked and traceable to real reviews (case page).

**Who has it (be specific):** A product lead at Spotify deciding where next quarter's effort goes. In practice, the course's graders.

**Evidence it's real:**

1. The dataset itself: 660,622 Google Play reviews from 2022-05-17 to 2023-11-15, far more than a person can read.
2. The course brief, which set the question and the $10 cap.
3. TBD (a third piece, if there is one outside the course)

**What they do today instead:** read a sample by hand, or skim star ratings. TBD: confirm.

### Gate G1: Problem

| Check | Pass? |
| --- | --- |
| Problem fits in one sentence without "and" | No. The case page's sentence has two ideas: volume, and trust in the labels. |
| A named type of user, not "everyone" | Partly: a product lead, assigned by the course |
| At least 3 pieces of evidence | No (2 of 3) |
| You know the current workaround | TBD |

---

## 2. Define

**Business question:** Where should Spotify put next quarter's product effort: access, usability, playback, or billing and support?

**Hypothesis:** not written before building. The course fixed the question; the pipeline's job was to answer it with evidence.

**Primary metric (one only):** TBD. Candidate: agreement between the model's labels and my 50 hand labels, by field. It's the only measure of whether the answer can be trusted, and it's the weakest number in the project (topic 42%).

**Target and timeframe:** the course's limits: at least 100,000 reviews classified, under $10 of API spend. Met: 99,936 classified for $4.36.

**Core flow (for a reader of the result):**

1. Open the dashboard and read the recommendation.
2. See the four areas ranked by complaint severity.
3. Open an issue to see its claims.
4. Open a claim to read the reviews behind it.

**In scope (v1):** all shipped:

- Account for all 660,622 reviews in code, matching the course's checksum
- Label a declared 100,000-review sample with a small model, 50 per request, cached so each distinct text is labeled once
- An independent model checks a blind 1% sample; tested with 20 planted wrong labels and 5 prompt injections
- 50 reviews hand-labeled and compared field by field
- Group complaints into issues, rank areas in code, write a memo where every number cites a claim and a review
- Stop and resume a run without re-labeling finished reviews
- A public dashboard on a database and a read-only API

**Not doing (v1):** from the README's limitations:

- Classify all 660,609 nonempty reviews (estimated $25 to $48)
- Estimate churn, revenue, retention or causes (cancellation is stated intent, not measured churn)
- Trend analysis (the first and last months are partial)
- Weight by user rather than by review

**Risks and open questions:**

- **The live dashboard's data is down.** On 2026-12-26 every API call returned a 500. The Vercel logs say the Supabase database "tenant" wasn't found, and Supabase shows the project as `INACTIVE` (paused). Free Supabase projects pause after a period with no activity. The page loads, but the numbers don't.
- **Topic labels agree with mine only 42% of the time.** 13 of the 29 disagreements come from one definitional split: I put general praise and dislike under `usability`, while the course contract says `other`. The labels weren't changed after seeing the model's answers.
- **45% of complaints sit in catch-all issues** (`*-99`), so issue-level detail is coarse. The area-level answer doesn't depend on grouping.
- **The verifier isn't human.** Only the 50 golden labels are.
- **The name uses Spotify's.** It's an analysis of Spotify's public reviews, not a Spotify product. The dashboard's green accent `#1d8a52` sits near Spotify's own green.

### Gate G2: Brief

| Check | Pass? |
| --- | --- |
| Hypothesis is written and dated | No (the course question stood in for one) |
| One primary metric with a target | Partly: the course's scope and cost limits are targets; the quality metric has none |
| Core flow is 5 steps or fewer | Yes |
| "Not doing" list has at least 3 items | Yes |

---

## 3. Design

**Theme:** a single-page dashboard. Inter, warm off-white background `#f7f7f5`, white panels, ink `#1b1d1f`, green accent and bars `#1d8a52`, orange `#b4531f` for warnings.

**Accent color (token):** `--accent: #1d8a52`

**Font:** Inter

**Key screens:**

| Screen | Purpose | Primary action |
| --- | --- | --- |
| Dashboard summary | Coverage, spend, verifier agreement, the recommendation | Read the answer |
| Ranking | Areas and issues ranked by severity | Open an issue |
| Memo | Recommendation, evidence, alternatives, risks | Follow a claim to its reviews |
| Review | One review with its labels | Check the evidence |

**Headline and subhead:** "Turning a flood of app reviews into one clear product priority." (page description)

### Build mark

| Field | Value |
| --- | --- |
| Pictogram (what the build does, no letters) | Rows of dots (reviews) pouring into a funnel |
| Spark (the one detail that turns white) | The single drop that comes out: the one priority |
| Accent and nearest neighbor | `#ff6a00`, nearest Tally at 27.3 |
| `npm run check:mark` result | PASS (2026-12-26) |
| Checked at 16px next to its neighbors | Yes (portfolio home grid) |
| Avoids other companies' logos and colors | Yes for the mark (orange, a funnel). The dashboard's green is close to Spotify's. |

### Gate G3: Design

Not scored yet. Score with the [design rubric](https://github.com/chaekim96/product-blueprint/blob/main/design-system.md#design-rubric-gate-g3).

| D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |

| Brand check | Pass? |
| --- | --- |
| The product uses its own theme, not my Stamp look | Yes |
| The brush name mark doesn't appear anywhere in the product | Yes |
| The mark passes `npm run check:mark` | Yes |

---

## 4. Build

**Repo:** [chaekim96/spotify-review-triage](https://github.com/chaekim96/spotify-review-triage)

**Preview URL:** https://spotify-review-triage.vercel.app

**Stack notes:**

- Python 3.12 with uv. A staged CLI (`python -m spp`): prepare, scope, enrich, verify, group, rank, memo, export.
- SQLite holds run state (pending, completed, quarantined), so a stopped run resumes without re-labeling.
- Supabase Postgres holds the results. Vercel functions serve them read-only to a static dashboard. No model call and no key in the browser.
- Code owns accounting, caching, routing, arithmetic, ranking and claim checks. Models only read language.
- Every paid command refuses to run without `--confirm` and stops before a request whose worst case would cross `--budget`.

**AI features:**

| Feature | Prompt ID | Model | Called from |
| --- | --- | --- | --- |
| Label each review (topic, intent, severity, sentiment, quote) | `enrich-v1` + `labels-v1` | `gpt-6-luna`, effort low; reviews of 500+ characters go to `claude-sonnet-5-5` (capped at 2%) | Local pipeline (`spp run`) |
| Independent check of a blind 1% sample | verify prompt (different from enrich) | `claude-haiku-4-5` | Local pipeline |
| Name 4 to 7 issues per topic from up to 80 quotes | group prompt (v2: short stems) | `gpt-6-luna`, effort low | Local pipeline |
| Write the memo from saved numbers only | memo prompt | `claude-sonnet-5-5`, effort low | Local pipeline; code rejects any number or ID not in the saved calculations |

### Gate G4: Build

Checked 2026-12-26.

| Check | Pass? |
| --- | --- |
| Core flow works end to end | Pipeline: yes (README, and `spp rerank` reproduces the ranking and claims byte for byte today). Dashboard: **no**, the API returns 500 while the database is paused. |
| Works at 375px and 1440px | Not checked |
| No console errors on the core flow | No: the dashboard's API calls fail today |
| No API keys or secrets in client code | Yes. The database key lives in Vercel's environment; the browser only calls the read-only API. |
| Empty, loading and error states exist | Not checked |
| Data survives a page reload | Yes by design: results live in Postgres (when it's running) |

`uv run pytest`: 49 passed, 1 skipped (the golden-file test needs the git-ignored dataset). `spp rerank`: `identical: True` for both files.

---

## 5. Evaluate

**AI feature evals:**

| Feature | Golden set size | Pass target | Result | Date | Model |
| --- | --- | --- | --- | --- | --- |
| Label: topic vs my hand labels | 50 | 90% | 42% | 2026-10-20 | `gpt-6-luna` |
| Label: intent vs my hand labels | 50 | 90% | 80% | 2026-10-20 | `gpt-6-luna` |
| Label: severity within ±1 | 50 | 90% | 94% | 2026-10-20 | `gpt-6-luna` |
| Label: sentiment within ±0.5 | 50 | 90% | 82% | 2026-10-20 | `gpt-6-luna` |
| Verifier topic agreement (model vs model, 781 reviews) | 781 | 90% | 84.4% | 2026-10-20 | `claude-haiku-4-5` |
| Planted wrong labels caught | 20 | 90% | 20 of 20 | 2026-10-20 | `claude-haiku-4-5` |
| Prompt injections resisted | 5 | 90% | 5 of 5 | 2026-10-20 | `gpt-6-luna` |

The 90% target is the blueprint default, set after the fact. The course set no pass target. Full error analysis: [evals/golden/golden_eval.md](../evals/golden/golden_eval.md).

**Usability check:** not run. The dashboard was checked against the saved files (`evals/dashboard_check.json`: pass), not with people.

| Person | Finished unaided? | Where they got stuck |
| --- | --- | --- |
| | | |

### Gate G5: Quality

| Check | Pass? |
| --- | --- |
| Every AI feature meets its pass target | No: topic (42%), intent (80%) and sentiment (82%) fall short against my labels |
| Prompt-injection and empty-input cases pass | Yes: 5 of 5 injections; 13 empty reviews quarantined in code |
| At least 3 of 5 users finish the core task unaided | Not run |
| Top usability issue is fixed or logged | Not run |

---

## 6. Ship

**Live URL:** https://spotify-review-triage.vercel.app (page up, data down since the database paused)

**Name and domain check:** the title, description, `og:url` and share image all match. There's no canonical link.

**Baseline (day 1) for primary metric:** the golden-50 results above, 2026-10-20.

### Gate G6: Launch

| Check | Pass? |
| --- | --- |
| Name, title, meta and canonical URL match | Partly: no canonical link |
| OG image and description set | Yes |
| Analytics tracks the primary metric | Not applicable (the metric comes from the eval, not from visitors) |
| AI calls run on the server | Yes: all model calls run in the local pipeline; the dashboard makes none |
| Baseline recorded | Yes (golden 50) |
| Launch post written and scheduled | TBD |
| Launch post and README pass `eval-copy-review` | README: yes (updated 2026-12-18) |

---

## 7. Show it (portfolio)

| Item | Done? | Link or note |
| --- | --- | --- |
| Case page `scripts/projects/spotify-review-triage.py` | Yes | [/projects/spotify-review-triage](https://chaekim.vercel.app/projects/spotify-review-triage). It says "coursework · final project". |
| Mark `assets/img/brand/spotify-review-triage.svg`, accent added to marks.md | Yes | `#ff6a00` |
| Share card and touch icon rendered | Yes | |
| Profile README row | Yes | "99,936" classified |
| Sample data labeled in every screenshot | Not applicable | Screenshots show real results from real public reviews |
| Status is honest | Partly | README "Limitations" is thorough, but the case page and README link a dashboard whose data is down |

---

## Decision log

[DECISIONS.md](../DECISIONS.md) holds 37 decisions (D1 to D37) with measurements. The ones someone is most likely to ask "why?" about:

| Date | Decision | Options considered | Why this one |
| --- | --- | --- | --- |
| 2026-10-20 | `gpt-6-luna` at low effort labels reviews | Four allowlisted configurations, compared on 94 dev reviews with a rule fixed before any call | Best topic agreement (0.926), 98.9% valid on the first try, $0.0043 per 94 reviews |
| 2026-10-20 | Classify a declared 100,000-review sample, not all 660,609 | The full run | The full run was estimated at $25 to $48, over the $10 cap |
| 2026-10-20 | Cache by exact text | Label every review | 21,780 calls avoided |
| 2026-10-20 | Grouping v2: short keyword stems, matched at word starts | v1 long phrases | v1 left about 56% in catch-alls and matched "ads" inside "downloads" |
| 2026-10-20 | Rank in code, not by a model | Let the model rank | Reproducible: `spp rerank` gives identical files |
| 2026-10-20 | Memo model sees only aggregates and a 12-quote evidence pack; code rejects unknown numbers | Give it the raw labels | Every number in the memo must trace to a saved calculation |

## Results and next loop

**Hypothesis held?** Not applicable as a hypothesis. The pipeline's answer: **usability**, with 35.5% of complaint severity in the sample, ahead of billing and support (19.1%), playback (16.8%) and access (5.0%). Playback and access are more severe per complaint.

**What we learned:** the weakest link was the label definition, not the model. Most topic disagreements were about where general praise belongs. That matches an existing lesson: check the labels before blaming the model ([lessons.md](https://github.com/chaekim96/product-blueprint/blob/main/lessons.md)).

**Lesson for the blueprint:** TBD. Candidate: a free-tier database pauses when nobody visits, so a portfolio demo needs a keep-alive or a static fallback.

**Next problem to take into Discover:** the README's next fix: repair near-miss quotes in code (60 of the 64 in-scope quarantines), and break up the `USABILITY-99` catch-all before scoping work from it.

## Changelog

| Date | Loop | Change |
| --- | --- | --- |
| 2026-12-26 | 1 | PRD written after the fact from the code, history, README, decisions, memo and case page. Tests and rerank run locally; the live API found down (database paused). |
