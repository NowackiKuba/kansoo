---
name: ka-split
description: Split a feature brief into small local tickets in tickets/. Use whenever the user wants to break a feature, brief or scope into tickets or tasks, or says "split this into tickets", "break it down", "make tasks from this". Runs after ka-grill in Kansoo.
model: claude-sonnet-5-6
disable-model-invocation: true
---

# ka-split

Turn an agreed scope into tickets that can each be planned, built and reviewed on their own.

You always propose the split yourself, in both modes. The user only confirms it.

## Workflow files

`tickets/` and `.ka/` are excluded from git, so they exist only in the main checkout. Run `ka-root` once and read and write every `tickets/...` and `.ka/...` path in this skill under the directory it prints, never relative to the current directory. In a worktree they are missing, or are links that `wt new` made to the main checkout.

## Input

The brief in `.ka/briefs/<slug>.md`. If there is none, ask the user to run `ka-grill` first or to paste the agreed scope. Do not invent scope.

Use the mode recorded in the summary. If none is recorded, ask once: "think or ship?" Copy the mode into every ticket; later steps read it from there.

## How to split

- One ticket = one reviewable PR. If a ticket would touch many unrelated areas, split it.
- Prefer vertical slices (a thin working feature end to end) over horizontal layers ("all entities", then "all endpoints"), unless a shared foundation must land first.
- Put foundations (migrations, shared types) in their own early ticket.
- Never cut a ticket for docs a code ticket makes stale: those go in the brief's `## Docs to update`, and `ka-review` applies them. Cut a docs-only ticket only for docs that are wrong independent of any ticket's diff (drift already in the code, ADR corrections), and mark it `docs-only` in its title.
- Every ticket must have acceptance criteria that can be checked by a test or a clear manual step.
- Size: S (under half a day), M (about a day), L (more). Split every L.
- **Covers** points to the grill decisions and edge cases this ticket implements, by name. Never restate or paraphrase them: the brief stays the single source, and `ka-plan` reads it directly.
- Every in-scope grill decision and edge case appears in at least one ticket's Covers. List any that do not when you show the split.

## Ticket format

Number tickets after the highest existing number in `tickets/`. File: `tickets/NNN-<slug>.md`.

```markdown
# NNN: <title>

**Feature:** <grill slug>
**Mode:** think | ship
**Size:** S | M
**Depends on:** NNN, NNN | none
**Status:** todo

## Goal

<one or two sentences>

## Covers

- Decision: <grill decision, named as in the brief>
- Edge case: <grill edge case, named as in the brief>

## Acceptance criteria

- [ ] ...

## How to verify

<optional: only when the ticket has user-facing behaviour. Numbered manual steps to check the change in the UI or API.>

## Out of scope
```

Show the list (number, title, size, dependencies) and ask for confirmation before writing the files.

The skills keep `**Status:**` up to date through `ka-status`; never edit it by hand.

Next step: `ka-plan` on a ticket `ka-status` marks `<- ready`.
