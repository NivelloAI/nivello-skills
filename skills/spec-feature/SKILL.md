---
name: spec-feature
description: "Discuss a feature with the user, then create it in Nivello as a deliverable with epics and issues, wired with blocked-by edges. Use when the user wants to plan, spec, or break down a feature into Nivello."
disable-model-invocation: true
---

Turn a loose feature idea into a published Nivello tree: **deliverable → epics → issues**, dependency-wired, ready for agents to implement. You publish nothing until the user approves the plan.

All tracker operations use the `nivello` CLI. Add `--json` to every command you parse.

## 0. Preflight

Run `nivello me`. If it fails, stop and hand the user the setup steps instead of guessing:

1. Mint a token in Nivello under **Settings → API Tokens**, then `nivello auth login` (or set `NIVELLO_TOKEN`).
2. `nivello init` in the repo to bind a team (writes `.nivello.json`).

A missing team context surfaces as `error: no team configured` — same remedy.

## 1. Gather and grill

Take the feature idea from the invocation or conversation. Then interview the user in rounds — number each question, give your recommended answer, wait for replies. Probe until the shape is solid:

- Who is it for, and what does "done" look like?
- What is explicitly out of scope?
- Constraints: existing systems, data, deadlines?
- The riskiest unknown — what would sink this?

Explore the codebase between rounds when answers depend on facts you can look up yourself. Stop grilling when another round would not change the tree.

## 2. Draft the tree

- **Deliverable**: the feature itself. Prefer creating one (`deliverable.title` + a 2-3 sentence description distilled from the discussion). If `.nivello.json` names a `deliverableId` or the user points at an existing deliverable, target that instead.
- **Epics**: 2–5 demoable milestones, each independently valuable. Not layers ("backend", "frontend") — slices ("checkout flow works end-to-end").
- **Issues**: vertical slices sized to one fresh agent session. Each description carries **What to build** and **Acceptance criteria** (checkbox list). No file paths or code in bodies.
- **blockedBy**: real dependencies only, using payload `ref` handles. A mostly-parallel tree is a good tree; a linear chain usually means the slices are wrong.

## 3. Quiz the user

Present the numbered plan — deliverable, then each epic with its issues and their `Blocked by` — and iterate until the user approves. **Nothing is published before approval.**

## 4. Publish (one atomic call)

Write the payload to a temp file and run:

```
nivello tree create --file tree.json --json
```

Payload shape:

```json
{
  "deliverable": { "title": "...", "description": "..." },
  "epics": [
    { "title": "...", "description": "...", "issues": [
      { "ref": "a", "title": "...", "description": "## What to build\n...\n\n## Acceptance criteria\n- [ ] ...", "tags": ["ready-for-agent"] },
      { "ref": "b", "title": "...", "blockedBy": ["a"] }
    ]}
  ]
}
```

Use `"deliverableId": "<uuid>"` instead of `"deliverable"` when targeting an existing one. The call is all-or-nothing — on failure, nothing was created; fix and retry.

If it fails with `leadership_required`: only leadership-team members may create deliverables. Ask the user to pick an existing deliverable (`nivello deliverable list --json`) and retry with `deliverableId`.

## 5. Record the spec, then stop

Write the agreed spec summary (the grilling conclusions: goals, non-goals, key decisions) into the deliverable's agent memory so implementing agents inherit the context:

```
nivello memory set --deliverable <id> --file spec-summary.md
```

Report the created keys (epic ids, `TEAM-N` issue keys) and stop. Do NOT start implementing — that is `/implement`'s job.
