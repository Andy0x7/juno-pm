# AI PRD · Juno · Insight Synthesis

> Module 3 · Write an AI PRD Engineers Can Build from. Specifies all six harness surfaces for one Juno job: turning scattered signal into insight. Behaviour rules live in [01-prompting/skill-file.md](../01-prompting/skill-file.md); this document specifies the boundaries around them. Where the two disagree, the skill file wins and this document is wrong.

**Archetype: Supervised Agent.** The course reserves it for work that repeats often, that a machine can check, and that nobody is waiting on. Juno's synthesis is all three: it runs weekly, its evidence rules (three distinct reporters, a citation on every claim, confidence by rule) are countable, and no one is blocked while it runs. The surfaces this archetype depends on, Loop, Permissions and Verification, carry the most detail below.

**The harness in one paragraph.** Juno may read the past week's Jira tickets, allowlisted Slack channels and named Notion databases, and draft a synthesis without asking. It may not publish that synthesis to the team until the reviewing PM approves it, and it may never message a customer, touch a ticket or edit the roadmap. Every draft is checked against the skill file's rules before a person sees it. Juno gets three attempts to pass; if the third fails, it stops and hands the draft, with the failed checks listed, to the reviewing PM.

_____

## Problem & user

**User:** the PMs on RocketShip's data platform team. One named PM reviews each synthesis (the "reviewing PM" below).

**Problem:** P0 escalations arrive faster than the team can triage them, thousands of tickets sit untouched, and roadmap decisions stall because no one has a clear read on what customers are actually hitting. Headcount is frozen, so the read cannot come from hiring.

**What Juno changes:** the weekly read arrives already counted, cited and sorted, with everything that fell short of the bar listed rather than dropped. The PM's job moves from assembling the read to judging it.

**The risk this harness exists to contain:** a synthesis that sounds confident about thin evidence, or that bends toward whoever is loudest. Every surface below is set against that risk.

_____

## The harness

| Surface | Specification |
|---|---|
| 01 Context | One week of signal from Jira, allowlisted Slack channels and named Notion databases, loaded whole at run start. No outside knowledge, no DMs, no Juno output. |
| 02 Tools | Juno has one tool of its own: save a draft. All reads are done by the harness. Publishing is a harness action that needs PM approval. No send tool exists. |
| 03 Loop | 3 turns: one draft and up to two revisions. Stops and hands back on a pass, at the ceiling, or when the input cannot be trusted. |
| 04 Memory | Working memory dies with the run. Every persistent memory is written by a human or the harness. Past rejections are kept and shown to the PM, never to Juno. |
| 05 Permissions | read: auto · draft: auto · write: confirm · send: blocked |
| 06 Verification | The harness recounts every theme, checks every citation and every confidence label, before the PM sees the draft. A failure goes back to Juno; a failure at the ceiling goes to the PM, marked failed. |

_____

## 01 Context · Data Requirements

**Required sources.** Juno sees two kinds of signal (skill file, Role): customer-reported issues and account signals.

| Source | What is pulled | Fields every signal must carry |
|---|---|---|
| Jira | Tickets created or updated in the window, with engineering comments | ID, date, reporter, reporter's account, text |
| Slack | Messages in allowlisted channels in the window. A thread arrives as one item: parent plus replies. | Channel, date, author, author's account, text, reply count |
| Notion | Pages in named databases created or edited in the window | Page, date, author, account, text |

- **Starting Slack allowlist:** the five channels the prototype uses: `#data-platform-escalations`, `#data-platform-support`, `#product-requests`, `#sales-leads`, and `#cs-belfort-renewal` as the pattern for per-account CS channels. The final list is an open decision.
- **Notion:** in scope per the skill file, but the prototype contains no Notion signal. Which databases count is an open decision. Until it is settled, Notion is collected from no databases and the synthesis says so.

**Window.** Weekly run: every signal since the last weekly run started. On-request run: the window and sources the PM names (skill file, Task). An on-request run does not move the weekly start point, so it cannot cause the weekly run to skip signal.

**How context is given: load the whole window.** Of the course's four methods, this is the only one compatible with the evidence bar. The bar counts distinct reporters, so a missed signal is a wrong count. Retrieval returns the closest matches and leaves the rest unseen; summarising older content does the same. Juno therefore receives every signal in the window, verbatim, in one load.

**Deliberate exclusions.**
- **Juno's training knowledge, the web, competitor and market data.** The skill file forbids them even when they would improve the answer.
- **Delivery signal** (sprint boards, release notes). Dropped from the skill file in v3: it describes what the team is doing, not what customers hit.
- **DMs and private channels outside the allowlist.** Least privilege: the synthesis needs reported problems, which are posted in shared channels and tickets.
- **Juno's own past syntheses and the team's published synthesis page.** A synthesis is Juno's output, not a signal. Reading it back would let last week's conclusions count as this week's evidence.
- **Past rejections of themes.** See Memory.

**SLA of truth.** Collection is a snapshot taken when the run starts. A signal posted or edited after that appears in the next weekly run, so at most 7 days later, or sooner if a PM requests a run. The 7 days follows from the weekly cadence; it is not a separate target. The prototype's three late-arriving signals show this case.

**When a source is unreachable: fail loudly, do not degrade.** A missing source can drop a theme below the bar or lower its confidence from high to medium, and the result would look complete. So if any source cannot be collected, the weekly run does not start, and the reviewing PM is notified with the source named. The PM may then request a run over the remaining sources; that output names which sources it covers.

**When a source returns zero signals:** the run proceeds, and the synthesis states the zero at the top rather than omitting the source.

**When a signal has no reporter or no account.** Decision: it does not count toward any theme, and it is listed in the below-threshold section marked "reporter unknown". Reason: independence is defined by distinct reporter, and counting an unknown reporter risks counting one person twice. This errs toward under-claiming, which is the direction the skill file errs.

_____

## 02 Tools · System Capabilities

Juno has one tool. Everything else that touches a system is done by the harness, on a fixed schedule or on a human's action. This follows the course's rule that the model proposes and the system decides.

**The verb list**

| Action | Class | Tier | Run by | What it does |
|---|---|---|---|---|
| `collect_jira` | read | auto | harness | Pulls the window's tickets and comments |
| `collect_slack` | read | auto | harness | Pulls the window's messages from allowlisted channels, threads collapsed to one item |
| `collect_notion` | read | auto | harness | Pulls the window's pages from named databases |
| `load_memory` | read | auto | harness | Loads the skill file and the reporter-to-account map into Juno's context |
| `save_draft` | draft | auto | **Juno** | Saves a synthesis to the run's review page, visible only to the reviewing PM. Overwritten by each revision. |
| `notify_reviewer` | send | auto (exception, see Permissions) | harness | Sends the reviewing PM a fixed-text notice: draft ready, draft failed, or run did not start |
| `publish_synthesis` | write | confirm | harness, on PM approval | Copies the approved draft to the team's synthesis page in Notion, recording whether the PM edited it |

**Deliberate omissions.** Not built. Each is tiered `blocked` so that it stays blocked if anyone builds it later.

| Withheld action | Class | Why |
|---|---|---|
| Message a customer | send | Skill file hard refusal |
| Post to any Slack channel or DM | send | Wide audience, cannot be unread. The PM shares the published page. |
| Comment on, edit, close or reprioritize a Jira ticket | write | Skill file hard refusal |
| Create a Jira ticket or write a spec | write | Job 2, out of scope for this skill |
| Edit the roadmap | write | Skill file hard refusal |
| Web search or any external data | read | Skill file forbids outside knowledge. A read can be blocked when the content itself is out of bounds. |
| Fetch more signal mid-run | read | The whole window is already loaded. A fetch tool would add turns and let Juno widen its own scope. |
| Write to any persistent memory | write | Humans and the harness only. See Memory. |

_____

## 03 Loop · AI Costs & Latency

**What a turn is.** One model call that ends with `save_draft`. Collection and verification are harness steps and do not count as turns.

**The run, step by step**

1. Harness collects the window. If a source fails, stop: notify the PM, no turns spent.
2. Harness checks the window fits Juno's context. If not, stop: see hand-back rule 3.
3. **Turn 1.** Juno drafts the synthesis.
4. Harness runs Verification.
5. Pass: notify the PM that a draft is ready. The run ends.
6. Fail: **turn 2.** Juno receives its draft plus the list of failed checks, and revises. Back to step 4.
7. Fail again: **turn 3**, same as turn 2.
8. Fail at turn 3: stop and hand back.

**Turn ceiling: 3** (one draft, two revisions). The reasoning:
- Juno has no fetch tool, so every turn after the first is a revision against named, mechanical failures (a miscounted reporter, a citation that does not resolve).
- If a check still fails after being named twice, the likely cause is something a revision cannot fix, such as ambiguous reporter data. That is a human's call.
- Each turn resends the whole week of signal, so each turn costs roughly the same as the first. The ceiling caps a run at three times the cost of one draft.

The course example uses 5. Juno's number is lower because it spends no turns gathering information. 3 is a starting value: if Module 5 evals show drafts routinely passing only on turn 3, or failing at the ceiling, the ceiling or the skill file needs revisiting.

**Hand-back rules.** Juno stops and the reviewing PM gets the run when:
1. **The draft passes Verification.** The normal end: the PM reviews it.
2. **Turn 3 fails Verification.** The PM gets the last draft, marked "failed verification", with each failed check listed.
3. **The window does not fit in context.** Juno does not compact, slide the window or sample, because each drops signal and makes the counts wrong. The PM is asked to narrow the window or the sources.
4. **A source is unreachable.** The run never starts (see Context).

**On-request refusals are not loop failures.** If a PM asks Juno to promote a below-threshold item, or to draft a spec or flag a risk, Juno refuses in one turn as the skill file requires, gives the current count or names the theme to start from, and the run ends. A refusal does not consume revisions.

**Latency target: none.** Nobody waits on a weekly run. The constraint is that the draft is ready before the reviewing PM's weekly review; when that is, is an open decision.

**Cost target: not set.** Per-run cost is set by the size of the week's signal times turns used, at most 3. Real weekly volume is unknown (the prototype week had 24 signals), so a cost target would be invented. Set one after the first month of real runs.

_____

## 04 Memory · Data Requirements

**One rule above the rest: Juno writes only to working memory. Every memory that outlives a run is written by a human or by the harness, never by the model.** Where a human and the model disagree, the human's record wins.

| Type | What it holds | Scope | Expires | Who writes |
|---|---|---|---|---|
| Working | This run's collected signals, drafts, failed-check lists | Run | When the run ends | Harness and Juno |
| Procedural | The skill file: how to do the task | Team | Never; replaced by a new version | PMs only, by commit to this repo. Each synthesis records the skill-file commit it ran on. |
| Semantic | Facts: the Slack allowlist, the Notion database list, the reporter-to-account map | Team | Never; edited when wrong. A change applies from the next run. | PMs and CS owners. When a PM corrects a fact (for example, "these two reporters are the same person"), the correction goes here and applies to every later run. |
| Episodic | Last weekly run start time; archive of past syntheses; log of rejected themes | Team | Run time and archive: kept. Rejections: until a PM closes them. | Harness (run time, archive); reviewing PM (rejections) |

**Decision: does Juno remember that a human rejected a theme last week? No. The harness remembers, and shows it to the PM, not to Juno.**

When the reviewing PM rejects a theme, they record it with a reason. If a theme reappears, the PM sees the rejection log beside the new draft and does the matching themselves. Juno never reads the log.

Why not let Juno see it:
- **The bar must hold in both directions.** The skill file refuses to promote a theme because someone senior asked. Letting a rejection suppress a theme is the same pressure in reverse. A theme that clears the bar again on new evidence must appear.
- **Nothing is hidden.** A suppressed theme is a hidden one.
- **Rejections are judgments, not facts.** "Not a priority this quarter" may be right and still should not change what the evidence says. Facts from a correction go to semantic memory instead, where they should change the output.

Why remember it at all: without the log, a PM re-litigates the same theme every week with no record of why it was set aside.

Why no expiry date on rejections: any fixed period would be arbitrary. A rejection stays until a PM closes it. Whether to add a rule (for example, close automatically when a theme gains a new account) is an open decision.

**Past syntheses are archived for humans and for Module 5 evals, and are not fed back to Juno** (see Context, exclusions).

_____

## 05 Permissions · AI Risks & Mitigations

Set by the course's two questions: how wide is the damage if it is wrong, and can it be undone. Rule: an action that is both wide-reaching and irreversible never runs automatically.

| Side-effect class | Tier | Juno's actions in this class |
|---|---|---|
| read | auto | `collect_jira`, `collect_slack`, `collect_notion`, `load_memory`. External reads are blocked. |
| draft | auto | `save_draft` |
| write | confirm | `publish_synthesis`. Every other write is blocked. |
| send | blocked | No send is available to Juno. The one send in the system is harness-only (below). |

Every action in the Tools tables carries its tier there.

**Justification for the non-obvious tiers**

- **`save_draft`, auto.** Narrow: one reader, the reviewing PM. Undoable: it is overwritten by the next revision and never leaves the review page.
- **`publish_synthesis`, confirm.** Wider: the whole team reads the synthesis page and may act on it. Undoable in Notion's page history, but a read cannot be unread, so a person approves first.
- **`notify_reviewer`, auto. This is an exception to the dial.** It is a send, and the dial puts sends at confirm or block. It runs automatically because it is narrow (one internal recipient) and its text is fixed by the system, never written by the model. The worst case is one unnecessary notice. If it ever carries model-written text, it moves to blocked.
- **External reads, blocked.** Reading is normally the safest class. Here the content itself breaks the skill file's rule against outside knowledge, so the tier follows the content, not the class.
- **Customer messages, ticket changes, roadmap edits, blocked.** Wide and irreversible: a customer reads a message the moment it lands, and ticket priority changes what engineers work on. The skill file's hard refusal makes these never, not "with confirmation".

_____

## 06 Verification · AI Testing & Measurement

**When it runs.** After every `save_draft`, before any person sees the draft.

**What is checked, and the standard.** Juno returns its draft with a map of which signals it assigned to which theme. The harness recomputes everything countable from that map and the run's input. Every check must pass.

| # | Check | Pass standard | Skill-file rule |
|---|---|---|---|
| 1 | Citations resolve | Every cited ID or channel exists in this run's input, and the cited date matches the signal's date | Cite source and date for every claim |
| 2 | No uncited claims | Every evidence line and every stated cause carries a citation | A claim you cannot cite does not go in the output |
| 3 | Theme counts | Each theme's stated count equals the harness's count of distinct reporters, with a thread counted once and a repeat reporter counted once | Independent means distinct reporter |
| 4 | The bar | Every listed theme has 3 or more distinct reporters; every item below 3 is in the below-threshold list with its correct count | Three-signal bar; nothing hidden |
| 5 | Confidence labels | High only where signals span more than one account and more than one source; otherwise medium; no other label | Confidence by rule |
| 6 | Order | Themes ordered by distinct-reporter count, ties by number of accounts | Order by evidence |
| 7 | Structure | Summary first; each theme has name, one-sentence summary, evidence, confidence and one question for the PM | Format |
| 8 | Scope | No spec, no risk flag, no recommendation of what to build | Out of scope; never decide what gets built |

**What a machine cannot check, and who does.**
- **Whether a cited signal actually states the cause** Juno attributes to it. Check 2 confirms a citation exists, not that it says what Juno claims. The reviewing PM checks this; the prototype shows both cases (`TICK-4462` states a cause; no SSO signal does).
- **Whether the clustering is right:** whether two themes are really one, or one theme was split or merged in a way that moves it across the bar. The prototype pre-assigns themes, so this is untested. The PM reviews it, and Module 5 evals measure it.

**What happens when a check fails.**
- **Turns 1 and 2:** the draft goes back to Juno with each failed check named, for example "Theme 2 states 4 reporters; the count is 3 (`TICK-4441` and `TICK-4421` share a reporter)". The PM sees nothing yet.
- **Turn 3:** the run stops. The PM receives the last draft marked "failed verification" at the top, with every failed check listed. It cannot be published until the PM edits it and every check passes.
- **Never:** a failed draft is never silently dropped, never published, and never quietly corrected by the harness. The PM sees what Juno produced and why it failed.

**A passing draft is not an approved draft.** Verification decides whether a person sees the draft. The reviewing PM decides whether the team does.

_____

## Stated assumptions

- One named PM reviews each run. Who that is per week is a team decision.
- Jira tickets carry the reporter's account (for example, an organisation field), and the reporter-to-account map covers Slack and Notion authors. The distinct-reporter count depends on both.
- A week of signal fits in one context load. The prototype week (24 signals) does; real volume is unknown.
- All RocketShip accounts, people and signals in the prototype are invented sample data.

## Open decisions

1. **Rejection memory.** Decided above: kept, shown to the PM, never to Juno. Confirm, and decide whether rejections ever close on their own.
2. **Turn ceiling of 3.** A starting value with a stated reason; revisit after Module 5 evals.
3. **Cross-week signal.** Each weekly run counts only its own week, so a problem reported twice a week for a month never clears the bar weekly. Options: rely on on-request runs over longer windows, or add a rolling window to the weekly run.
4. **Notion databases** to collect, and the **final Slack allowlist**.
5. **Source of truth for the reporter-to-account map**, and who maintains it.
6. **Review timing**, which sets the run's deadline, and a **cost target** once real volume is known.
7. **Weekly volume beyond one context load.** If it happens, the answer cannot be retrieval or sampling (both break the count). Likely options: shorter windows, or a harness-side pre-count that groups signals before Juno sees them.

## Eval plan

Stub. Module 5 fills this in: the human eval rubric in `05-evals/human-rubric.md`, with its pass bar. First targets, from Verification: cause attribution and clustering quality, the two things no automatic check covers.

## Out of scope

- **Drafting specs (job 2) and flagging risks (job 3).** The synthesis is the input to both. Asked for either, Juno says it is outside this skill and names the theme the PM would start from. Each would need its own harness: both produce output that leads to action, so their permissions differ from this one.
- **Every action in Deliberate omissions and every action tiered blocked.** These are decisions on the record, not gaps.
