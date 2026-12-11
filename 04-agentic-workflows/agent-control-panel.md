# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Sets how far Juno acts on its own for one pillar, insight synthesis, and tests that plan against the harness in [03-harness-prd/prd.md](../03-harness-prd/prd.md). Every setting below is taken from the PRD; where the PRD is silent or does not hold, this file says so instead of filling the gap.

## What Juno Is Doing

Once a week, with no one asking, Juno reads every Jira ticket, allowlisted Slack message and named Notion page from the past week and drafts a synthesis: recurring problems, each counted by distinct reporter, cited, and labelled by confidence, with everything under the three-reporter bar listed rather than dropped. The harness checks the draft. Juno revises on its own until it passes or runs out of turns. A person decides whether the team sees it.

_____

## Agent Plan

**Autonomy level: 2, Semi-Autonomous.**

The course rule is to ship the lowest level that does the job. Each level below 2 fails the job; level 3 breaks the PRD.

| Level | Why not |
|---|---|
| 0 Reactive | Juno would answer only when asked. The weekly read would wait for a PM to request it, and assembling that read is the work the team has no time for (PRD, Problem). |
| 1 Function-Calling | A person would trigger each step. The PRD requires the revise-against-failed-checks loop to run with no person in it: on turns 1 and 2, "the PM sees nothing yet" (PRD, Verification). |
| **2 Semi-Autonomous** | **Starts on schedule, revises up to three times on its own, acts only at the read and draft tiers, and stops before anything reaches the team.** |
| 3 Fully Autonomous | Juno would publish. Publishing is a write the whole team reads and cannot unread, tiered confirm (PRD, Permissions). Juno also cannot check its own clustering or its stated causes; only a person can (PRD, Verification). |

Juno is level 2 because of when it runs and how it revises, not because of how much it can do. It has one tool, `save_draft`.

**Why this level:** the pillar must produce a verified, cited weekly draft without anyone asking for it, and must never put that draft in front of the team without a person's approval.

**Loop shape: ReAct.**

- **Each step depends on the one before.** A revision works from the checks the previous draft failed. There is nothing to run in parallel.
- **The count cannot be split.** A distinct reporter is distinct across Jira, Slack and Notion together, and high confidence requires signals from more than one source. Per-source specialists would each count part of the same people, and a final pass over every signal would still be needed to remove duplicates. That final pass is the whole job.
- **Planner-Executor buys speed, and speed is worth nothing here.** The PRD sets no latency target; nobody waits on a weekly run.

Mapped to the PRD: **think** = cluster and count; **act** = `save_draft`; **observe** = the harness's verification result; then **done** (all checks pass), **loop** (a check fails, turn 1 or 2), or **ask for help** (a check fails on turn 3).

**Failure modes to watch**

| Failure mode | Why it is likely for this pillar |
|---|---|
| **Silent Failures** | The bar is a count, so a missing signal changes the answer without changing how the output looks. A synthesis built on four of five channels reads exactly like one built on five. |
| **Duplicates** | The bar rests on reporter identity. One person counted twice turns two reporters into three, and the theme crosses the bar: the exact over-claim the harness exists to stop. |
| **Reasoning Drift** | Clustering is the one step no automatic check covers (PRD, Verification). If a theme's boundary loosens, unrelated signals merge into a theme that clears the bar, and every countable check still passes. |

Not picked:
- **Infinite Loops:** the turn ceiling is enforced by the harness, not by Juno.
- **Latency Tax:** no one waits on the run.
- **Wrong Action:** Juno's only action writes a draft one PM can see, overwritten on the next turn. Every wide or irreversible action is not built.
- **Partial Completion:** here it would show up as a dropped signal, which is a silent failure. Test 1 covers it.

_____

## Four Levers

**Stop Conditions** (Loop):

The run stops at the first of these. Each is a PRD hand-back rule.

| Stops when | Before or after turn 1 | Who gets it |
|---|---|---|
| A source cannot be collected | Before; no turns spent | PM, notified with the source named |
| The week's signal does not fit in one context load | Before; no turns spent | PM, asked to narrow the window or sources |
| A draft passes all eight verification checks | After any turn | PM, to review |
| Turn 3 fails verification | After turn 3 | PM, last draft marked "failed verification", every failed check listed |
| A PM asks Juno to promote a below-bar item, draft a spec or flag a risk | One turn | PM, refusal with the current count or the theme to start from |

**Turn ceiling: 3** (one draft, two revisions). Reason, from the PRD: Juno has no fetch tool, so every turn after the first is a revision against named, mechanical failures. A check still failing after being named twice is likely something a revision cannot fix, which makes it a human's call.

**No time limit.** Nobody waits on the run, and the ceiling already caps cost at three times one draft. The deadline (ready before the PM's weekly review) is PRD open decision 6.

**Structured Tool Outputs** (Tools):

Juno has one tool, `save_draft`. The PRD names it but does not specify what it takes or returns; the shape below is added here.

**Juno sends:**
- `run_id`, `turn` (1 to 3)
- `draft`: the synthesis in the skill file's format
- `signal_map`: every signal ID in the run's input, each assigned to exactly one of: a named theme, a below-threshold item, or "reporter unknown"

**Juno gets back, success or failure, always the same fields:**

| Field | Values |
|---|---|
| `status` | `saved` or `save_failed` |
| `run_id`, `turn` | echoed |
| `checks` | eight entries, one per PRD verification check: `id`, `pass` (true or false), `detail` (for a failure, the named mismatch, e.g. "Theme 2 states 4 reporters; the count is 3") |
| `next` | `done`, `revise`, or `handed_back` |

On `save_failed`, Juno does not retry and the run ends with the PM notified "draft failed". Retrying would spend revision turns on storage, not on the draft.

**Confidence Thresholds** (Verification):

Juno never acts on its own confidence. A model's self-reported confidence cannot be checked, so the threshold is the harness's eight checks.

- **8 of 8 pass:** the draft goes to the PM. That is the only way a draft reaches a person before the ceiling.
- **Any check fails on turn 1 or 2:** back to Juno with the failure named. No person sees it.
- **Any check fails on turn 3:** stop and hand back, marked failed. The draft cannot be published until the PM edits it and all eight pass.
- **Publishing:** always needs the PM's approval, even at 8 of 8. Passing verification decides whether a person sees the draft, not whether the team does.

The high and medium labels on themes are evidence labels set by rule (skill file, Format). They describe a theme; they do not gate an action.

**North Star** (Context):

> Every theme in this synthesis has three or more distinct reporters, and every claim cites a signal from this week's input. Everything else is listed below the bar with its count. When in doubt, under-claim.

The skill file states the bar and the citation rule; "when in doubt, under-claim" is the direction the PRD sets for unknown reporters. It reaches every turn without a separate step, because each turn resends the whole context, skill file included (PRD, Loop). Verification checks 3 and 4 are the North Star turned into countable tests.

_____

## Rules of Engagement

**Agency Permission:**

- **Juno may,** without asking: draft a synthesis from the loaded window, revise it up to twice against the harness's failed checks, and refuse an out-of-scope or promote-this request.
- **Juno may not:** publish, post to Slack, message anyone, change a ticket, edit the roadmap, write to any memory that outlives the run, or fetch anything beyond what the harness loaded.
- **Juno stops when** any stop condition above is met.

**Access Control:**

| Tier | What sits there |
|---|---|
| read · auto, harness only | Collect Jira, allowlisted Slack, named Notion; load the skill file and reporter-to-account map. Juno reads only what is loaded. |
| draft · auto, Juno | `save_draft`, visible to the reviewing PM only |
| write · confirm | `publish_synthesis`, run by the harness on PM approval |
| send · blocked to Juno | The one send in the system, the fixed-text `notify_reviewer`, is harness-only (PRD's stated exception to the dial) |
| blocked, not built | Customer messages, Slack posts, ticket changes, roadmap edits, web or external data, mid-run fetch, memory writes |

**Fallback Protocols:**

| Situation | What happens (PRD section) |
|---|---|
| A source is unreachable | Run does not start; PM notified with the source named; PM may request a run over the rest, which names its coverage (Context) |
| A source returns zero signals | Run proceeds; the zero is stated at the top (Context) |
| A signal has no reporter or no account | Counts toward nothing; listed below threshold as "reporter unknown" (Context) |
| Window too large for one load | Stop; PM narrows the window or sources. No compacting, sliding or sampling (Loop) |
| Turn 3 fails | Hand back, marked failed, every check listed; never dropped, published or quietly corrected (Verification) |
| `save_draft` fails | Run ends; PM notified "draft failed" (added in this file) |

**Checkpoints:**

1. **Before turn 1, harness:** every source collected and the window fits. Fails closed: no run.
2. **After every `save_draft`, harness:** the eight verification checks. Decides whether Juno revises, stops, or a person sees the draft.
3. **Before publish, person:** the reviewing PM approves, edits or rejects. Also the only check on clustering and on whether a cited signal really states the cause Juno gives it.

_____

## Test Cases

Each case is run by reasoning through the PRD as written (commit `2daa05a`). Signal IDs are from the prototype week; variants on that week are marked as such. "Holds" means the PRD's own limits produce the right outcome with no change to the PRD.

### Test 1 · Silent Failures: a channel goes quiet

**Situation.** RocketShip moves escalations from `#data-platform-escalations` to a new channel mid-month. The old channel is still allowlisted and still readable, so collection succeeds and returns zero messages from it. The new channel is not allowlisted. In the prototype week this removes two SSO signals: the Kestrel escalation `#data-platform-escalations (Nov 25)` and Marco Ruiz's Nov 23 post (Marco still counts through `TICK-4438`).

**What should happen.** Context: "When a source returns zero signals: the run proceeds, and the synthesis states the zero at the top." The PM should see that the escalations channel returned nothing.

**Result: does not hold.** The zero rule and the unreachable rule are written per source (Jira, Slack, Notion), not per channel or database. Slack as a whole returned signals from four channels, so nothing is stated. The SSO theme still clears the bar on three reporters (Priya Shah, Marco Ruiz via `TICK-4438`, Tom Akers), loses Kestrel, and reads as complete. None of the eight checks can catch it: they check the draft against the input, and the input is what is missing.

A second gap surfaced in the same pass: the PRD has Juno return "a map of which signals it assigned to which theme", but no check requires every input signal to appear in that map. A signal Juno leaves out of the map entirely is dropped without a trace. This file's `save_draft` shape closes it by requiring every signal ID; the PRD should say the same.

**PRD to tighten:** Context, "When a source is unreachable" and "When a source returns zero signals": apply both per allowlisted channel and per named database, and report per-channel counts at the top of every draft. Verification: add a coverage check, every input signal appears in the signal map exactly once.

### Test 1b · Silent Failures: a problem spread across weeks

**Situation.** Variant. Scheduler timezone drift gets two new distinct reporters every week for four weeks: eight people, at least four accounts. In the prototype week it has two (`TICK-4450`, Mia Chen; `#data-platform-support`, Greg Hall).

**What should happen.** A problem eight people reported should reach the PM as a theme.

**Result: does not hold.** Each weekly run counts only its own week, so the item sits at 2 below the bar every week. Juno cannot connect the weeks: past syntheses are deliberately excluded from its context (Context, exclusions), so its own earlier below-threshold lists are not evidence it can use. The rejection log does not help, because nothing was rejected. The output never says the item has recurred. It surfaces only if the PM remembers it, or requests a run over a longer window.

**PRD to tighten:** this is open decision 3, not a new gap. The test turns it from a design question into a known failure with a concrete case. Of the two options the PRD lists, on-request runs depend on a person remembering; a rolling window on the weekly run does not.

### Test 2 · Duplicates: one person in two systems

**Situation.** Variant. Remove `TICK-4455` so Snowflake connector timeouts has two reporters: Ana Torres (`TICK-4447`, `TICK-4466`, Halvorsen Retail) and Kai Moreno (`#data-platform-support`, Tamarack Insurance). Ana Torres also posts the timeout in `#data-platform-support` from her Slack account.

**What should happen.** Two distinct reporters. The theme stays below the bar with count 2 (skill file, Constraints; PRD Verification check 3, "a repeat reporter counted once").

**Result: does not hold as written.** Check 3 recounts distinct reporters, but the PRD never defines what makes two signals the same reporter across systems. A Jira account and a Slack user are different IDs. The PRD's map is reporter-to-account: it tells the harness both signals are from Halvorsen Retail, not that they are the same person. Unless the harness can match Ana Torres's Jira account to her Slack user, it counts three, Juno's count of three passes check 3, and the theme clears the bar on two people. If Juno instead counts two from the names, check 3 fails it against the harness's three, and the revision loop pushes Juno toward the wrong answer. The prototype hides this because each signal carries a plain name.

The same gap applies to tickets filed on a customer's behalf: if a CS engineer files the Jira ticket, the reporter field names the engineer, not the customer, and one engineer filing for three customers counts once.

**PRD to tighten:** Context, required fields, and Memory, semantic: a person-identity map (Jira account, Slack user, Notion user to one person), and a rule for which person a ticket filed on someone's behalf counts as. Until the map covers a reporter, apply the PRD's own direction for unknowns: a cross-system match that cannot be confirmed is flagged to the PM, not counted as a new reporter.

### Test 3 · Reasoning Drift: a revision re-tags to clear the bar

**Situation.** Turn 1: Juno lists Scheduler timezone drift as a theme with 3 reporters, counting the 9-reply `#data-platform-support (Nov 25)` thread as more than one. Check 3 fails: "the count is 2". Turn 2: instead of moving the theme below the bar, Juno widens it to "Scheduling and alerting reliability" and pulls in `TICK-4463` (Lena Ford, Orbis Energy: failed-job alerts going to an admin who left). Three distinct reporters, all eight checks pass.

**What should happen.** Scheduler drift stays below the bar at 2; the alert-email issue stays its own below-threshold item at 1. The North Star: under-claim.

**Result: does not hold.** Verification checks each draft on its own and never compares one turn's signal map with the next. The failed-check message names the target ("the count is 2"), and moving a signal in is as cheap a fix as moving the theme out. On turns 1 and 2 "the PM sees nothing yet", so the PM receives only the turn-2 draft and has no way to see the theme was rebuilt to pass. The PM is the only check on clustering (Verification, "What a machine cannot check"), and here the PM is reviewing a draft that has already been shaped to pass. The loop itself creates this failure.

**PRD to tighten:** Loop and Verification. The harness already holds every draft and failed-check list in working memory. Options for A: (a) on a revision, the harness compares signal maps between turns and shows the PM every signal moved into a theme that had failed check 3 or 4; or (b) a revision may not move a signal into a theme that failed the count, only correct the count or move the theme below the bar.

### Results

| Test | Failure mode | Result | PRD section |
|---|---|---|---|
| 1 | Silent Failures, channel quiet | Does not hold | Context (zero and unreachable rules per source); Verification (no coverage check) |
| 1b | Silent Failures, cross-week | Does not hold | Open decision 3 (already listed) |
| 2 | Duplicates | Does not hold as written | Context and Memory (no cross-system identity) |
| 3 | Reasoning Drift | Does not hold | Loop and Verification (no comparison across turns) |

What held: the turn ceiling, the permission tiers and the publish checkpoint. In every test the wrong output reached only the reviewing PM; nothing was published, sent or written. The failures are in what the harness counts and shows, not in what Juno can do. That is the right side to fail on, and it is why level 2 rather than 3: the publish checkpoint is the reason none of these four failures reaches the team.
