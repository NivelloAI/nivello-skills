---
name: implement
description: "Pick up the next workable Nivello issue (or a named one), claim it, implement it, and hand off state through agent memory. Use when the user wants an issue from Nivello implemented."
disable-model-invocation: true
---

Work exactly one Nivello issue end to end: claim → load context → implement → hand off. All tracker operations use the `nivello` CLI; add `--json` to every command you parse.

## 0. Preflight

Run `nivello me`. If it fails, stop and tell the user: mint a token under **Settings → API Tokens**, `nivello auth login` (or `NIVELLO_TOKEN`), then `nivello init` in the repo.

## 1. Pick the issue

- Given an issue key (`CORE-42`): use it.
- Given an epic id: `nivello epic frontier <epicId> --json` — the frontier is the workable set (open, unassigned, no open blockers) in board order. Take the first.
- Given nothing: ask the user which epic or issue to work.

An empty frontier means nothing is workable — report which issues are blocked or claimed and stop.

## 2. Claim FIRST

```
nivello issue claim <KEY>
```

Claiming is the very first write — the assignee IS the claim, and the command is atomic. On `already_claimed`, another session got there first: take the next frontier issue, or stop if none. Never work an issue you failed to claim.

## 3. Load the inherited context

Read, in this order:

1. `nivello issue view <KEY> --json` — description, acceptance criteria, comments, dependencies.
2. `nivello memory view <KEY>` — a previous session's handoff notes, if any.
3. The epic's memory (`nivello memory view --epic <epicId>`) and the deliverable's memory (`nivello memory view --deliverable <id>` — the deliverable id is `deliverableId` on `nivello epic view <epicId> --json`). The deliverable memory usually holds the spec summary written by `/spec-feature`.
4. The repo's own conventions (CLAUDE.md, existing patterns near the code you will touch).

Then mark the work started: `nivello issue edit <KEY> --status in_progress`.

## 4. Implement

Satisfy the issue's acceptance criteria — nothing more. Follow the repo's conventions; write tests where the repo has them (use /tdd at pre-agreed seams if available); run the relevant test suite before calling anything done. Commit per the repo's rules.

If you discover a genuine blocker mid-way (missing dependency, undecided design):

1. Create or identify the blocking issue, then `nivello issue block <KEY> --by <BLOCKER>`.
2. Write your partial-progress notes to memory (step 5's format).
3. `nivello issue comment <KEY> --body "<what blocks this and what's done so far>"` and stop honestly — do not close, do not push through with guesses.

## 5. Hand off

Overwrite the issue's agent memory with a curated handoff document — this is what the next session (or a reviewer's agent) reads first. Full overwrite, not an append; keep it current, not a log:

```
nivello memory set <KEY> --file notes.md
```

Include: what was built and where, decisions made and why, anything deliberately skipped, and loose ends. If you learned something that affects the whole epic (a shared gotcha, a changed approach), update the epic's memory too.

Then close with a summary the humans will read:

```
nivello issue close <KEY> --comment "<what shipped, where, how it was verified>"
```

Closing flips the frontier: issues this one blocked become workable. Report the key, the commits, and what the frontier looks like now (`nivello epic frontier <epicId>`). Never close or modify any other issue.
