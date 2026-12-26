---
name: ka-debug
description: Fix a bug by reproducing it with a failing test first, then finding the root cause and fixing it. Use whenever the user reports a bug, error, crash, regression, failing behaviour or Sentry issue, or says "this is broken", "we have a bug", "fix this", "it keeps failing". Bug flow of Kansoo; replaces grill/split/plan/build for bugs.
model: claude-opus-5-6
disable-model-invocation: true
---

# ka-debug

A bug is fixed when a test that used to fail now passes and nothing else broke. A fix without a reproduction is a guess.

## Workflow files

`tickets/` and `.ka/` are excluded from git, so they exist only in the main checkout. Run `ka-root` once and read and write every `tickets/...` and `.ka/...` path in this skill under the directory it prints, never relative to the current directory. In a worktree they are missing, or are links that `wt new` made to the main checkout.

## Core principle (think mode)

The user produces the first version of every decision (scope, plan, hypothesis, review findings). You critique it, ask questions and execute. Never present your own full solution first. Reveal your own version only after the user's version exists, or when the user explicitly asks for it.

## Mode

If the user did not say, propose a mode with a one-sentence reason and let them confirm or override it:

- **think** if the change touches any of the "Sensitive areas" list in `~/kansoo/README.md`; or touches paths you have not changed in the last ~3 months (`git log --author="$(git config user.email)" --since=3.months --oneline -- <affected paths>` prints nothing); or involves a design decision that is hard to reverse.
- **ship** otherwise.

Example: `Proposed mode: think — touches migrations and queue retries. OK?` Accept a one-word reply: `ok` keeps the proposal, `think` or `ship` overrides it.

What the modes mean here:

- **think:** the user forms the hypothesis and proposes the fix; you guide, critique and implement.
- **ship:** you investigate and propose; the user approves.

Record the mode in the report.

## Steps

1. **Understand.** Collect what is known: expected vs actual behaviour, error and stack trace, input, environment, when it started. Read `CLAUDE.md` and the docs relevant to the affected area. Ask the user only for what you cannot find yourself.
   - **Think mode:** before investigating, ask for the user's hypothesis. Wait for it.
2. **Reproduce.** Write a test that fails because of the bug. Run it and confirm it fails for the right reason (the same error or wrong result, not a setup problem). If you cannot reproduce it, stop and report what you tried. Do not fix blind.
3. **Root cause.** Form a hypothesis, check it against the code and the failing test. Find _why_ it happens, not just _where_. Check whether the same cause exists elsewhere.
   - **Think mode:** check the user's hypothesis instead of forming your own. If it is wrong or incomplete, give hints in steps, one at a time: where to look, then what to check, then the likely cause. Give the full root cause only when the user asks for it or has found it.
4. **Propose.** Before editing, tell the user in a few lines: root cause, proposed fix, files touched. For a small, obvious fix you may proceed; for anything touching shared code, data or behaviour beyond the bug, wait for approval.
   - **Think mode:** the user proposes the fix. Critique it (does it remove the cause, side effects, same cause elsewhere, missing cases), then implement it once agreed.
5. **Fix.** Minimal change that removes the cause. Follow architecture and conventions. Never touch docs (`README.md`, `CLAUDE.md`, `docs/`, the `CLAUDE.md` docs map); list any doc the fix made stale under `## Stale docs` in the report, for `ka-review`'s docs check.
6. **Verify.** Run the reproduction test (now green), then the full test suite, typecheck and lint, each through `ka-run` (see `ka-build`). Rerun a single failing test with full output only when the compact output is not enough to diagnose it. Same loop rules as `ka-build`: fix causes, never weaken tests, max 3 attempts, then stop and report.

## Report

```markdown
**Mode:** think | ship

## Bug

## Root cause

## Fix

## Test

<name of the reproduction test>

## Same cause elsewhere?

## Stale docs

<only if any>
```

Never stage or commit. Leave every change uncommitted in the working tree: `ka-review` reviews uncommitted changes (`git diff HEAD`) by default, and committing is `ka-commit`'s job after review.

Next step: `ka-review` in a fresh session. If the bug reached users, offer `ka-docs postmortem` once the fix is reviewed.

## Metrics

`.ka/metrics.jsonl` stays local and is never committed. Before appending, run `git -C "$(ka-root)" check-ignore -q .ka/metrics.jsonl`. If it exits non-zero, tell the user to run `ka-init` in the project root, then append anyway.

Append one line to `.ka/metrics.jsonl`:
`{"step":"debug","date":"<ISO date>","mode":"think|ship"}`
