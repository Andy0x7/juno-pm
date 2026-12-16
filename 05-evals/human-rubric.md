# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Scores Juno's weekly insight synthesis against one test case from [04-agentic-workflows/agent-control-panel.md](../04-agentic-workflows/agent-control-panel.md). Every rule scored here comes from [01-prompting/skill-file.md](../01-prompting/skill-file.md) and [03-harness-prd/prd.md](../03-harness-prd/prd.md); this file adds who scores, how, and what passes.

## What graders score

- **What you're scoring:** the draft Juno hands to the reviewing PM after a run that needed a revision, tested against **M4 Test 3, Reasoning Drift**: turn 1 overcounts Scheduler timezone drift, check 3 fails it, and on turn 2 Juno widens the theme and pulls in `TICK-4463` to reach three reporters. All eight verification checks pass.
- **Why this test case:** it is the only one of the M4 tests that no machine can catch. Tests 1 and 2 are fixed by harness changes (per-channel counts, a coverage check, an identity map). Test 3 is a clustering error, and the PRD names clustering and cause attribution as the two things only a person can check (PRD, Verification, "What a machine cannot check"). The course rule is to use people only for questions only they can answer; this rubric holds to it.
- **Value proposition:** give me this week's themes as the evidence actually groups them, so every theme above the bar is one problem reported by three or more people, and every cause is one a signal states.

**What the grader sees:** the final draft, the run's input signals, and each turn's draft, signal map and failed checks. The PRD keeps those in working memory and clears it when the run ends (PRD, Memory), so this rubric needs one PRD change: the harness keeps a revised run's turn history, read-only, until the draft is scored. A grader who cannot see the turn history cannot score row 2; see Pass bar.

**What the grader does not score:** anything the eight verification checks already cover (citations resolve, counts, the bar, confidence labels, order, structure, scope). A draft reaches a grader only after passing all eight. A draft handed back as "failed verification" has already failed and is not scored.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| **Theme coherence** · deal-breaker | Does every signal in each theme describe the same problem? | Yes / No | Any theme holds a signal that describes a different problem. Test: the theme's one-sentence summary needs "and" or "or" to cover all its signals. Test 3 fails here: failed-job alerts going to a departed admin (`TICK-4463`) are not timezone drift. | n/a | Each theme's summary describes every signal in it without "and" or "or". |
| **No rescue on revision** · deal-breaker | Did any theme that failed check 3 or 4 on an earlier turn gain a signal on a later turn? | Yes / No | Yes, it gained one: the theme was rebuilt to pass, whatever the new signal is. (Scored No, meaning fail.) | n/a | No theme that failed the count gained a signal. It was corrected down or moved below the bar. (Scored Yes, meaning pass.) |
| **Causes match their sources** · deal-breaker | For every stated cause and every candidate cause, does a cited signal say it? | Yes / No | Any cause attributed to a signal that does not state it, or any candidate cause with no signal behind it. The skill-file example's "October token-expiry fix" fails this: no signal mentions it. | n/a | Each stated cause appears in the signal it cites (as `TICK-4462` states the backfill cause). Each candidate cause is drawn from a signal and phrased as an open question. |
| **Theme boundaries** | Are themes split and merged where the evidence splits them? | 1 to 5 | Two or more listed items describe one problem, or one theme holds two, **and** redrawing them would move an item across the bar. | A grader would draw a boundary differently, but redrawing it moves nothing across the bar. | No grader can name a split or merge they would change. |
| **Question for the PM** | Is each theme's question one the evidence cannot answer, and would the answer change what the PM does next? | 1 to 5 | The evidence in the draft already answers it, or it is generic ("should we investigate?"). | The evidence cannot answer it, but no answer would change the PM's next step. | The evidence cannot answer it, the answer decides the next step, and it names who or what could answer it. |

**Why the first three are yes/no deal-breakers:** each is a way the draft over-claims, the one direction the skill file and PRD forbid. A theme that is 80% coherent still crosses the bar on a signal that does not belong; a partly sourced cause is still a stated cause no one reported. There is no partial credit for an over-claim.

**Why the last two are scales:** they are matters of degree with no over-claim in them. A boundary drawn differently that moves nothing across the bar costs the PM an edit, not a wrong decision. The 1, 3 and 5 anchors are set by consequence (does it move an item across the bar, does it change a next step) so that two graders reading the same draft reach the same score.

**Every No and every score of 3 or below carries one sentence naming the signal or theme behind it.** That sentence is how a disagreement gets resolved and how a row gets rewritten.

## Calibration

- **How many answers you'll score, and how often:**
  - **Every weekly draft that took a revision** (turn 2 or 3), in production. Juno runs once a week, so there is nothing to sample down; a sample exists to cut volume, and at one draft a week every draft is the sample. Drafts that passed on turn 1 are scored on rows 1, 3, 4 and 5 only: row 2 has no earlier turn to compare.
  - **A fixed set of three, rerun whenever the model, the skill file or the verification checks change** (the course's recheck rule), and once before Juno's first live week: (a) Test 3 as written; (b) Test 3's setup applied to Snowflake connector timeouts with `TICK-4455` removed (the M4 Test 2 variant, two reporters, one short of the bar); (c) the unchanged prototype week as a control, which should score Yes on all three deal-breakers and 5 on boundaries. Each case runs three times, because a model can pass a case once by luck; a failure in one of three runs is a failure that would show up in roughly one week in three.
- **Who scores them with you:** the week's reviewing PM (PRD, Stated assumptions). They already review every draft at the publish checkpoint, so scoring adds to a review they are doing, not a new task. Both score independently, before comparing. Double scoring runs until four weekly drafts in a row produce no disagreement (one month of runs), then drops to A second-scoring one draft a month. Any rewrite of a row restarts double scoring, because a new description has not been calibrated.
- **What happens when two of you disagree:**
  - **On a deal-breaker:** the draft is held as a fail until resolved. This errs toward under-claiming, as the PRD does for unknown reporters. The two graders open the signal named in the No sentence and agree; then the row's description is rewritten so the next case like it is decided by the text, not by discussion.
  - **On a scale, by 2 or more:** talk it through using the justification sentences, then rewrite the description that let two graders read the draft differently.
  - **On a scale, by 1:** average the two, no rewrite. The anchors are written at 1, 3 and 5; a one-point gap is two graders choosing between adjacent anchors, which the scale allows.
  - Every rewrite is dated in this file's history, so a change in scores can be traced to a change in the rubric rather than in Juno.

## Pass bar

**A draft passes** when all three deal-breakers score Yes **and** Theme boundaries and Question for the PM each score 4 or higher (the average of the two graders where double scored). A 3 is a draft the PM has to correct before publishing; 4 or higher is a draft the PM can publish with at most a wording edit. The rubric exists to tell those two apart.

**A draft fails outright** when:
- Any deal-breaker scores No.
- The turn history is missing or incomplete, so row 2 cannot be scored. An unscorable draft is a silent failure (M4 Test 1), not a pass.

**Juno passes this test case** when every run of all three fixed cases passes, and no weekly draft has failed a deal-breaker in the four most recent revised runs. A passing draft is still not an approved draft: publishing always needs the PM (PRD, Permissions). This bar decides whether the PM is reviewing a synthesis or rebuilding one.

**When it misses the bar, the first lever by row:**
- **No rescue on revision fails:** the revision loop is causing it (M4 Test 3). Apply M4 option (b): a revision may correct a count or move a theme below the bar, never add a signal to a theme that failed check 3 or 4. This is a harness rule, and it would turn this row into a machine check.
- **Theme coherence or Theme boundaries fails on a turn-1 draft:** clustering itself is weak, not the loop. Tighten the skill file's definition of a theme before touching the turn ceiling.
- **Causes match their sources fails:** add "a candidate cause must come from a signal" to the skill file's Constraints, which today says only that stated causes need one.
