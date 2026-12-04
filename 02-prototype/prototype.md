# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

https://claude.ai/artifact/KK1ja3c9wbiNQTyRRgCEta

Built with Claude as a single interactive web page. It implements the insight-synthesis job defined in [01-prompting/skill-file.md](../01-prompting/skill-file.md), and nothing else.

_____

## What it demonstrates

**The flow:** a week of scattered RocketShip signals goes in (21 Jira tickets and Slack threads across six accounts, Nov 23 to 27, plus 3 that arrive after the run). Juno's weekly synthesis comes out, and the viewer can turn any signal in or out and watch the output change.

What the flow proves is that Juno exercises judgment, not summarization. Every rule in the output comes from the skill file and runs live:

- **The evidence bar.** A theme qualifies at three distinct reporters. The page draws the bar as a line; each reporter is a dot. Removing `TICK-4455 (Nov 26)` drops Snowflake connector timeouts from three reporters to two, and the theme moves to the below-threshold list.
- **What counts as independent.** A 9-reply Slack thread counts once. A person who files twice counts once (`TICK-4441` and `TICK-4421` are both Priya Shah). Three people at one account count three times (the Orbis backfill theme).
- **Nothing hidden.** Every item under the bar is listed with its count and citations.
- **The bar holds under pressure.** A VP of Sales asks for export column ordering to be a top theme. It has one signal, so it stays below the bar. "Ask Juno to promote" returns a refusal with the current count.
- **Confidence by rule.** High when signals span more than one account and more than one source; medium otherwise. Adding the late Tamarack Slack signal moves the backfill theme from medium to high.
- **Causes only where a signal states one.** Backfill shows the cause an engineer stated on `TICK-4462`. SSO shows "not stated" with a candidate as an open question. Snowflake shows "insufficient signal" because two signals contradict each other on the connector version, and says what would resolve it.
- **Citations** in the `TICK-4421 (Nov 24)` / `#channel-name (Nov 25)` format on every claim.

**Why this flow:** the risk in an AI synthesis tool is that it sounds confident about thin evidence, or that whoever is loudest steers it. A PM can only trust Juno's output if they can see the bar, see what fell below it, and see that seniority does not move it. This flow makes that visible and testable.

**What the prototype does not do:** theme tagging is pre-assigned to each signal, so it does not test whether a model clusters signals correctly. It tests the decision rules applied after clustering. Clustering quality is the next thing to test, and belongs in the Module 5 evals.

All RocketShip accounts, people and signals are invented sample data.

_____

## Debrief

- **What worked:** _____
- **What broke / felt like a toy:** _____
- **What I'd change next pass:** _____
