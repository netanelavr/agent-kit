---
name: kit-goal-craft
description: Write a paste-ready /goal prompt for a long autonomous improvement loop. Use when the user wants /goal to optimize a measurable outcome (cost, latency, recall, pass rate) in a repo, or asks whether /goal fits a task.
disable-model-invocation: true
---

# Goal Craft

Turn a task into a `/goal` prompt. `/goal` starts one long autonomous run: the agent loops (try a change, verify, keep or revert) until the goal is met or a stop condition is hit. It has no built-in time or token limit, so the prompt must carry its own boundaries, budget and stop condition.

**Up front:** the run needs a runnable environment it can measure from (local, staging, or a replay harness). Without one, the loop cannot work.

This skill only writes the prompt. It does not start the run.

Inspired by a team member's `/goal` workflow.

## What this is NOT

- Not planning a normal change (`kit-plan`) or proving one fix (`kit-prove`)
- Not editing skills or rules from replays (`kit-evolve`)

## Flow

### 1. Read the repo

Take the task and the repo. Read the repo to see how work can be verified there: tests, evals, local run, traces, logs.

### 2. Gate

If there is no automated way to measure "better" (for example a ticket without a checkable done), say `/goal` does not fit, name what is missing, and stop.

If measuring is possible but no trusted benchmark exists yet, recommend two stages and stop here until stage 1 is approved:

- **Stage 1:** a normal session (no `/goal`) that builds the benchmark runner and records the baseline. The user approves both.
- **Stage 2:** `/goal`, measuring only with that approved runner.

### 3. Check the seven required parts

Fill each part from the task and the repo. Ask only about the missing ones.

1. **Target** - a measurable target with a baseline.
2. **Quality floor** - a hard floor that is never traded away for the target.
3. **Benchmark** - a fast inner-loop canary set, the full set run only for canary winners, and an unseen holdout.
4. **Boundaries** - which repo or repos, the files and areas it must not touch, no prod. Boundaries block shortcuts that game the metric, such as switching to a cheaper model or removing tracing so cost looks lower.
5. **Loop** - one lever per hypothesis; keep only with zero regression, otherwise revert; log every attempt.
6. **Stop** - N consecutive hypotheses below an X% gain.
7. **Budget** - cost guardrails:
   - Compact runner output: one line per scenario with the metrics, never raw traces or logs. Read the worst trace only as a summary.
   - Narrow scope: a closed list of files and levers.

### 4. Output

Output one paste-ready `/goal` block with the sections below, in order. Remind the user that the run needs a runnable environment it can measure from.

```
/goal <one-line goal>

Target: <metric, baseline, target>
Quality floor: <never-trade conditions>
Benchmark: small canary <...>; full set <...>, run only for canary winners; holdout <unseen cases>
Boundaries: repo(s) <...>; do not touch <...>; no prod; no shortcuts that game the metric
Budget: report one line per scenario with the metrics, never raw traces or logs; read the worst trace only as a summary; only these files <...>; only these levers <...>
Loop: one lever per hypothesis; verify; keep only with zero regression, else revert; log every attempt
Stop: <N> consecutive hypotheses below <X>% gain
Finish: summary of attempts, kept changes and metrics, then open a draft PR (never mark it ready)
```

### 5. Run notes for the user

Give these with the block:

- Run `/goal` in a separate git worktree.
- Use the strongest agentic model available, not a fast or cheap one.
- There is no built-in time or token limit, so check in on the run.

## Examples

Condensed. See the full structure in step 4.

**(a) Chat agent cost and steps.** Task: lower the cost and number of steps of a chat agent. Metric: local or staging trace data (tokens, cost, steps).
- Target: lower average cost and steps per scenario from the measured baseline.
- Floor: no tool errors or regressions; no billing changes; no `package.json`.
- Benchmark: six scenarios - no-tool question, single tool, multi-step build, 3-turn edit, recovery, ambiguous request. Split into small canaries (3 scenarios x 3 turns), full set, and holdout.
- Boundaries: no model change, no tracing changes, no prod.
- Budget: one line per scenario with cost and steps; only the chat agent's prompt, tool descriptions and step logic.
- Stop: 3 consecutive hypotheses below a 5% gain.

**(b) Review prompt recall.** Task: improve automated PR review prompts. Metric: recall on a labeled set of past PR comments the auto review missed.
- Target: raise recall on the labeled missed comments.
- Floor: no new false positives on clean PRs.
- Benchmark: labeled missed-comment PRs split into canary and full set; holdout of unseen PRs.
- Boundaries: only the review prompt files; no changes to the benchmark runner or labels.
- Budget: one line per PR with found and missed comments; only the review prompt files.
- Stop: agree N and X% with the user.
