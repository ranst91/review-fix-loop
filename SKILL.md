---
name: review-fix-loop
description: Runs a full automated review-then-fix cycle on the current repo's local changes (staged, unstaged, or committed on a branch). Use this skill whenever the user wants code reviewed AND fixed — not just reviewed. Trigger on: "review and fix", "run the review loop", "keep reviewing until clean", "automated review cycle", "review my changes and fix them", "iterate until the review passes", "review this PR and fix the issues", "fix everything the review finds", "loop until no issues", "clean up my code before I open a PR". If the user wants issues found AND addressed without manually running review → fix → review themselves, this skill handles the entire cycle. It auto-detects whether changes span independent modules and scales from a simple flat loop (single concern) to a fully parallelized module-scoped approach (multiple independent concerns), using the MSAL methodology for multi-module work.
---

## What this skill does

Runs review-then-fix iterations until all Critical and Important issues are gone. Automatically chooses the right execution path based on how many independent concerns the diff touches:

- **1 concern** → flat loop: parallel review agents → fix → re-review
- **2–3 concerns** → lightweight MSAL: parallel module agents (1a coverage + 1b CR) → final gate
- **4+ concerns** → full MSAL: parallel module agents → cross-cutting phase → final gate

**Args:** Optional max iterations (default: 3 for flat loop, 5 per module for MSAL). Say "max 5 iterations" to override.

---

## Phase 0 — Dependency Check

Before doing anything, scan the available skills list in the system-reminder.

**Required from pr-review-toolkit**
(install: https://github.com/anthropics/claude-code/tree/main/plugins/pr-review-toolkit)
- `pr-review-toolkit:code-reviewer`
- `pr-review-toolkit:pr-test-analyzer`
- `pr-review-toolkit:silent-failure-hunter`

**Required from superpowers**
(install: https://github.com/obra/superpowers)
- `superpowers:receiving-code-review`
- `superpowers:writing-plans`
- `superpowers:executing-plans`
- `superpowers:verification-before-completion`

If any are missing, print exactly which ones are absent and where to get them, then stop:

```
⚠️  Missing required skills for review-fix-loop:

From pr-review-toolkit (https://github.com/anthropics/claude-code/tree/main/plugins/pr-review-toolkit):
  ✗ pr-review-toolkit:silent-failure-hunter

From superpowers (https://github.com/obra/superpowers):
  ✗ superpowers:writing-plans
  ✗ superpowers:executing-plans

Install the above and try again.
```

Do not proceed if anything is missing.

---

## Phase 1 — Gather Diff & Analyze Concerns

```bash
git diff --name-only HEAD    # list of changed files
git diff HEAD                # full diff content
git diff --staged
gh pr view --json number,url,title 2>/dev/null
```

### Concern analysis

Cluster the changed files into **independent concerns** — groups of files that share a logical purpose and don't depend on each other's internals. Use directory structure, package boundaries, and naming patterns as signals.

Examples of independent concerns:
- All files in `src/auth/` → one concern
- All files in `src/payments/` → another concern
- A single new feature's source + its tests → one concern

Examples that are NOT independent:
- A shared utility touched by several features → cross-cutting (handle separately)
- Changes to a single module's source + tests → one concern

**Count the concerns and decide the path:**

| Concerns | Path |
|---|---|
| 1 | Flat loop |
| 2–3 | Lightweight MSAL |
| 4+ | Full MSAL |

Print the decision:
```
Found 3 independent concerns: [auth], [payments], [shared-types]
→ Path: Lightweight MSAL
```

Also check for a PR — if one exists, note its number for posting findings after each round.

---

## Path A — Flat Loop (1 concern)

Use this when all changes are in a single logical area.

**Round N/MAX:** Invoke applicable review agents **simultaneously**:
- Always: `pr-review-toolkit:code-reviewer`, `pr-review-toolkit:silent-failure-hunter`
- Add `pr-review-toolkit:pr-test-analyzer` if test files changed or new features added

Give each agent the full diff and changed file list. For Round 2+, include "Previously flagged" findings so agents confirm resolution rather than re-raising everything.

Collect and categorize: **Critical** / **Important** / **Suggestion**

Print count: `Round 1 complete: 3 Critical, 2 Important, 5 Suggestions`

Post to PR if one exists.

**Convergence check:**
- Zero Critical + zero Important → `✅ Round N complete. Loop done.` → offer PR if none exists
- Max iterations reached → list remaining findings and exit
- Otherwise → fix cycle

**Fix cycle (in order, no skipping):**
1. `superpowers:receiving-code-review` — interpret findings correctly before touching code
2. `superpowers:writing-plans` — plan fixes in-context only, no plan files or documents
3. `superpowers:executing-plans` — implement with atomic commits
4. `superpowers:verification-before-completion` — confirm fixes landed before next round

Loop back to review.

---

## Path B — Lightweight MSAL (2–3 concerns)

Use this when changes span 2–3 independent modules with no shared-file conflicts expected.

### Phase 1a — Coverage (parallel, one agent per concern)

Dispatch one agent per concern **simultaneously**. Each agent:
1. Reads all source files in its concern (full content, not diffs)
2. Reads the test file(s)
3. Runs tests with coverage: `vitest run <test-file> --coverage` (or equivalent)
4. Identifies untested lines, branches, and error paths
5. Writes missing tests using red-green verification:
   - Write the test
   - Break the source to confirm the test catches it (RED)
   - Restore the source, confirm the test passes (GREEN)
6. Runs tests again — all must pass
7. Loops until coverage ≥ 90% lines / ≥ 85% branches, then reports CLEAN

**Boundary rule:** Coverage agents MUST NOT edit files outside their concern. If they find a bug in a shared file, they report it to the orchestrator instead of fixing it.

### Phase 1b — Code Review (parallel, one agent per concern)

Only after ALL Phase 1a agents report CLEAN. Fresh agents (not the coverage agents — separate context, no coverage responsibility):

Each agent:
1. Reads all source files in its concern
2. Traces every public method: inputs → processing → outputs → consumers
3. Checks error handling, type correctness, edge cases, protocol conformance
4. Fixes any findings
5. **Fix discipline:**
   - When fixing a bug at a specific location, grep the full file for the same pattern before declaring done
   - If a fix changes observable behavior, write or update a test covering that behavior (red-green)
6. Runs all tests — all must pass
7. Self-assesses: any paths un-reviewed? any fixes that need re-review? If yes → loop
8. Reports CLEAN when truly done (max 5 rounds)

**Orchestrator gate after each fix agent:** Did the fix change observable behavior? If yes, is there a new/updated test? If not, fix is not accepted.

### Final Gate

After all Phase 1b agents report CLEAN, merge all changes into one branch, then:

1. Run full test suite — all pass
2. Run build — clean, no type errors
3. Run lint and formatting checks
4. Invoke review agents on the **full diff** — this should find nothing if module agents did their job
5. If findings surface: spawn a scoped fix agent targeting only the specific files, then re-run the gate

---

## Path C — Full MSAL (4+ concerns)

Use this when changes span 4 or more independent modules.

### Phase 1: Module-Scoped Loops (parallel, max 6 concurrent)

Same as Path B Phase 1a + 1b, but for all modules. Use a priority queue — dispatch the 6 largest/most complex modules first, backfill as slots open.

Each module agent pair (1a coverage → 1b CR) runs in an isolated worktree to avoid conflicts.

Track progress:
```
Module 1 (auth): 1a DONE, 1b round 2/5
Module 2 (payments): 1a round 1/5
Module 3 (vector): 1a DONE, 1b CLEAN ✅
...
```

### Merge Gate 1

After all Phase 1 modules report CLEAN:
- Merge all worktree branches into one
- Resolve any conflicts (should be rare given module isolation)

### Phase 2: Cross-Cutting Review (parallel)

Three agents, dispatched simultaneously:

**Agent A — Integration:** Do the modules compose correctly together? Write integration tests that exercise multiple modules at once. Test shared entry points, config loading, health/status aggregation.

**Agent B — API Surface & Types:** Is the public API correct and consistent? Check all exports, type definitions across modules, and any `as any` that can be eliminated.

**Agent C — Build & Docs:** Does everything build and package correctly? Run full build, verify package exports, check that docs match actual API signatures.

Same loop structure: review → fix → loop until clean. Cap at 5 rounds. If not clean by round 5, escalate for human review.

### Merge Gate 2

After all Phase 2 agents report CLEAN, merge cross-cutting changes.

### Final Gate

Same as Path B final gate. If findings surface at this stage, spawn a targeted fix agent for the specific module, then re-run the gate. This should be rare (0–1 iterations expected).

---

## Orchestrator Responsibilities

The orchestrator (main conversation) does NOT do review or fix work itself. It:

1. Runs Phase 0 and Phase 1 (diff + concern analysis)
2. Decides the path and announces it
3. Dispatches agents and monitors completion
4. Runs merge gates between phases
5. Routes unexpected final-gate findings to targeted fix agents
6. Keeps a running ledger visible to the user:

```
Round 1: 3 Critical, 2 Important → fixing
Round 2: 1 Critical, 0 Important → fixing
Round 3: 0 Critical, 0 Important → DONE ✅
```

The orchestrator's context stays small — it loads diffs for analysis and agent reports, never full source files.

---

## Fix Discipline (applies at all paths)

These rules apply to every fix agent, at every path:

1. **Audit the full file for the bug pattern.** When a finding identifies a bug at a specific line, grep the file for similar patterns before declaring done. Fix all instances, not just the reported one.

2. **Gate on behavioral fix tests.** If a fix changes observable behavior, a new or updated test covering that behavior is required. No exceptions. The orchestrator verifies this before accepting the fix.

3. **No plan files.** Planning happens in-context only — no PLAN.md or other artifacts.
