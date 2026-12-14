---
name: ka-pr
description: Write a pull request description from the project's PR template, based on the ticket, plan, review and diff, and open the PR. Use whenever the user says "open a PR", "write the PR description", "pull request", or when commits are ready to open a PR. Runs before ka-notes in Kansoo.
model: haiku
disable-model-invocation: true
---

# ka-pr

A PR description lets the reviewer understand the change before reading the code.

## Steps

1. Find the PR template via the `CLAUDE.md` docs map, or at `.github/pull_request_template.md`. Use it exactly; fill every section. If there is no template, use the default below.
2. Read the ticket, the plan, the review result, `git log <base>..HEAD` and `git diff --stat <base>...HEAD`. Open the full diff only for a section that needs it, such as Risks.
3. Fill the template:
   - What and why, in plain language, short
   - How to test, as concrete steps
   - Risks, migrations, config or env changes, breaking changes
   - Anything the reviewer should look at closely
4. Do not describe what the diff already shows line by line. Do not run tests, typecheck, lint or builds: `ka-review` already ran them on this diff. Report check results from the review result, and do not claim checks it does not show.
5. Accept the ADRs this change implements: an ADR in `docs/adr/` with `**Status:** Proposed` that the brief, plan or diff names. Set it to `**Status:** Accepted`, commit that alone as `docs(adr): accept NNNN <title>`, and list it in the description. Skip an ADR the review flagged as no longer matching the code; mention it under Risks instead.
6. Open the PR without waiting for confirmation: push the branch if it is not pushed yet, write the description to a temp file and run `gh pr create --base <default branch> --title "<conventional title>" --body-file <file>`. If the work has a ticket, end the title with its number in parentheses: a tracker ticket (e.g. Linear or Jira) as `feat(auth): add login (ABC-123)`, or a local `tickets/NNN-slug.md` from `ka-split` as `feat(auth): add login (007)`. No ticket, no number. If a PR for the branch already exists, update it with `gh pr edit --title "<title>" --body-file <file>` instead. Report the PR URL.
7. If the work has a local ticket, run `ka-status NNN done`.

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
