# review-fix-loop

> Review. Fix. Repeat. Stop when clean.

A Claude Code skill that reviews your code, fixes what it finds, and keeps going until there's nothing left to fix.

---

## The problem with code review at scale

When a diff gets large, review agents start missing things. Not because they're bad — because bugs hide in 9,000 lines of mixed context. An agent reviewing auth, payments, and vector search simultaneously can't give any of them the attention they need. You end up with 7+ rounds of review, each one catching things the last one missed.

The insight: **context size per agent matters more than total diff size.** A 300-line change touching 4 unrelated modules needs the same fix as a 9,000-line one. Give each concern its own agent, keep the context tight, and bugs have nowhere to hide.

---

## What it does

It reads your diff, figures out how many independent concerns are touched, and picks the right execution path automatically:

**One concern** → flat loop: review agents run in parallel, fix, re-review, repeat until clean.

**2–3 concerns** → module-scoped: each concern gets its own agent pair — one for test coverage, one for code review — running in parallel. Then a final gate on the merged result.

**4+ concerns** → full MSAL: same as above, plus a dedicated cross-cutting phase (integration, API surface, build/docs) before the final gate.

At every path, it uses the same discipline: fix agents audit the whole file for the bug pattern (not just the reported line), behavioral fixes require covering tests, and nothing is marked clean without verification.

---

## Install

You'll need two things first:

**pr-review-toolkit** — the review agents
```
https://github.com/anthropics/claude-code/tree/main/plugins/pr-review-toolkit
```

**superpowers** — the fix and verification skills
```
https://github.com/obra/superpowers
```

Then drop the skill into Claude Code:

```bash
mkdir -p ~/.claude/skills/review-fix-loop
cp SKILL.md ~/.claude/skills/review-fix-loop/SKILL.md
```

---

## Usage

In any repo with local changes, just say:

```
review and fix everything before I open a PR
```

```
run the review loop
```

```
keep reviewing until clean, max 2 iterations
```

The skill will check that its dependencies are installed, analyze your diff, announce which path it's taking, and run until it's done.

---

## Based on

The module-scoped approach (MSAL) comes from real experience running review loops on a +8,874 line feature branch. The full writeup on what worked, what didn't, and the methodology improvements that came out of it lives in the docs of the project this was built for.

---

## License

MIT
