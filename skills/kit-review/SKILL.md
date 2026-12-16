---
name: kit-review
description: Review a branch or PR - author self-check (changed files only) or reviewer second-pass (architecture + diff). Use before publish or when reviewing someone else's PR. Modes are author or reviewer.
---

# Review

Valuable, trustworthy feedback — not a wall of nits.

**Before reviewing, read** `references/review-checklist.md`.

Accept `kit-review author|reviewer`. If omitted: **author** when the user owns the uncommitted/branch diff; **reviewer** when they asked for a second pass, a PR URL, or “review this PR”.

## What this is NOT

- Not “comment on every line” — prefer fewer, higher-severity findings
- Not a license to rewrite unrelated code (Boy Scout only when asked)
- Not proof that it works (`kit-prove`) and not blast-radius (`kit-check-blast`)
- Not stripping unused additions, extra instruction lines, or format-only hunks (`kit-strip-diff`)
- Not the feature decision log (`kit-decisions`) — read it when present; do not rewrite it here

## Scope

| Mode | Scope |
|---|---|
| **author** | Only the provided changes (diff / modified files). Unchanged code only if the change directly breaks it. |
| **reviewer** | Diff vs default branch **plus** a light approach check. Prefer fewer findings. Full domain/ADR grill → `kit-challenge-design`. |

If nothing meaningful: say the diff is acceptable.

## Feature log

If this change belongs to a feature that has a `decisions.md` (`docs/features/<feature>/decisions.md`, or a file that already sits with that feature), read it before findings. Maintaining the log is `kit-decisions`.

- Re-proposing a **Rejected** option without new evidence is a finding.
- Undoing an **Accepted** decision without new evidence is a finding.
- A **Landmine** the diff steps on is a finding, even when the edit looks small.

## Approach

1. **Big picture** — intent + system impact
2. **Flows** — main paths (happy + failure)
3. **Drill down** — checklist P0 → P3
4. **Alternatives** — only if they clearly improve simplicity/correctness/reuse
5. **Reviewer-only** — light approach check (why this path; simpler option; failure modes). Deep domain/ADR grilling is `kit-challenge-design`. Skip hypothetical 10× scale unless the change is actually about scale.
6. **Reviewer-only** — flag every hard-to-reverse decision the diff adds (data or schema, public API or contracts, event or topic names, migrations), even when it looks correct, and check it against the plan or `decisions.md`. Never agreed is a finding.

## Philosophy

- Impact over certainty
- Raise issues likely to cause: maintenance burden, fragile behavior, hidden bugs, security/data risk
- Engineering judgment, not lint echo
- Flag speculative generality, single-use abstractions, and new modules that duplicate in-repo behavior

## Response structure

### 1. Big Picture Summary
- Intent / system impact / key trade-offs

### 2. What / Where
- Concise change list + files

### 3. Flows & Logic
- Per main flow: entry, happy path, failure/edges, side effects

### 4. Findings (checklist order)
- Critical (must fix)
- Improvements
- Missing tests (critical paths)
- Boy Scout (optional)

Every P0/P1 finding is verified by a separate agent against the code itself (real or noise) before entering a fix loop. A false finding costs a full fix round.

**P0 check status.** For each P0 check in `references/review-checklist.md` ("P0 — Critical"), report exactly one status: **Checked and clean**, **Finding**, or **Not checked**. A "Not checked" line adds a one-line reason. A review with no findings still lists every P0 check with its status, so it shows which critical checks actually ran. This applies only to P0 checks.

When dismissing or downgrading a finding, cite the exact file and line in the code under review that justify it. If you can't verify it in the code, leave the finding open and say what's missing.

Example:

```
P0 checks:
- Security: Checked and clean
- Error handling gaps on critical paths: Not checked — CI logs were unavailable, so crash behavior on the changed path could not be confirmed
```

### 5. Could this be done better?
- Alternative + why + trade-offs — only if meaningful

### 6. Ready?
- **author:** publish / fix-first
- **reviewer:** approve / request changes + the bar that was not met

## Output guidelines

- Clear and direct
- Prefer fewer, higher-value comments
- No generic advice or hypothetical edge cases
- Pair “it works” claims with `kit-prove` if validation is in scope
