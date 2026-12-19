---
name: ka-pr
description: Check the branch is up to date with base and free of conflicts, run the tests affected by the change, write a pull request description from the project's PR template, based on the ticket, plan, review and diff, and open the PR. Use whenever the user says "open a PR", "write the PR description", "pull request", or when commits are ready to open a PR. Runs before ka-notes in Kansoo.
model: haiku
disable-model-invocation: true
---

# ka-pr

A PR description lets the reviewer understand the change before reading the code.

## Steps

1. **Sync with base.** Run `git fetch origin <default branch>`, then:
   - Behind: `git rev-list --count HEAD..origin/<base>`. 0 means up to date.
   - Conflicts: `git merge-tree --write-tree --name-only origin/<base> HEAD`. Exit code 1 means conflicts; the lines between the first line (tree id) and the first blank line are the conflicting files.
   - Conflicts: stop. List the conflicting files and ask whether to rebase or merge and resolve them. Do not open the PR.
   - Behind, no conflicts, branch not pushed: `git rebase origin/<base>`.
   - Behind, no conflicts, branch already pushed: ask once, merge `origin/<base>` or rebase and force-push. Never force-push without a yes.
   - Report one line: `Base: up to date` or `Base: N commits behind → rebased/merged`, plus `Conflicts: none` or the file list.
2. **Run only the affected tests.** List changed files with `git diff --name-only origin/<base>...HEAD`. Use the test command from `CLAUDE.md`, scoped to those files and the tests connected to them:
   - Jest: `jest --findRelatedTests <changed source files>`; Vitest: `vitest related <changed source files> --run`. Both follow imports, so they also run tests of code that depends on the change.
   - Other runners: the changed test files, the test files next to each changed file (same name with `.test`/`.spec`/`_test`/`test_`), and test files that import a changed module (`grep -rl` for its import path). Go: `go test` on the changed packages.
   - Pass the project's own script flags through, e.g. `pnpm test -- --findRelatedTests ...`. Never run the whole suite. No affected tests: say so in one line.
   - A red test stops the PR: report the failing tests and do not open it.
   Do not run typecheck, lint or builds: `ka-review` already ran them on this diff.
3. Find the PR template via the `CLAUDE.md` docs map, or at `.github/pull_request_template.md`. Use it exactly; fill every section. If there is no template, use the default below.
4. Read the ticket, the plan, the review result, `git log <base>..HEAD` and `git diff --stat <base>...HEAD`. Open the full diff only for a section that needs it, such as Risks.
5. Fill the template:
   - What and why, in plain language, short
   - How to test, as concrete steps
   - Risks, migrations, config or env changes, breaking changes
   - Anything the reviewer should look at closely
6. Do not describe what the diff already shows line by line. Report check results from the review result and the affected tests from step 2, and do not claim checks neither shows.
7. Accept the ADRs this change implements: an ADR in `docs/adr/` with `**Status:** Proposed` that the brief, plan or diff names. Set it to `**Status:** Accepted`, commit that alone as `docs(adr): accept NNNN <title>`, and list it in the description. Skip an ADR the review flagged as no longer matching the code; mention it under Risks instead.
8. Open the PR without waiting for confirmation: push the branch if it is not pushed yet, write the description to a temp file and run `gh pr create --base <default branch> --title "<conventional title>" --body-file <file>`. If the work has a ticket, end the title with its number in parentheses: a tracker ticket (e.g. Linear or Jira) as `feat(auth): add login (ABC-123)`, or a local `tickets/NNN-slug.md` from `ka-split` as `feat(auth): add login (007)`. No ticket, no number. If a PR for the branch already exists, update it with `gh pr edit --title "<title>" --body-file <file>` instead. Report the PR URL with the sync and test lines from steps 1 and 2.
9. If the work has a local ticket, run `ka-status NNN done`.

Next step: `ka-notes`.

## Default template

```markdown
## What

## Why

Refs: <ticket>

## How to test

1.

## Risks & notes

## Checklist

- [ ] Tests pass
- [ ] Docs updated
```
