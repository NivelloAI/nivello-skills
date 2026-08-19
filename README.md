# nivello-skills

Nivello's agent skills for Claude Code: plan features into your Nivello board, then let agents work them one issue at a time — with state handed between sessions through agent memory.

| Skill | What it does |
|---|---|
| `/spec-feature` | Grills you about a feature, drafts a deliverable → epics → issues tree with blocked-by edges, publishes it atomically after your approval, and stores the spec summary in the deliverable's agent memory. |
| `/implement` | Takes an issue key or an epic, claims the next workable issue from the frontier, reads the inherited memory (deliverable → epic → issue), implements to the acceptance criteria, then hands off: memory rewritten, issue closed with a summary. |

## Prerequisites

1. The `nivello` CLI: `npm i -g nivello`
2. A personal access token (Nivello → **Settings → API Tokens**), then `nivello auth login` or `NIVELLO_TOKEN`
3. A bound repo: `nivello init` (writes `.nivello.json`)

Using other skill suites (e.g. mattpocock-skills) instead or as well? `nivello init --with-agent-docs` generates `docs/agents/issue-tracker.md`, which teaches any tracker-agnostic skill the same operations.

## Install

This directory is both a plugin and its own single-plugin marketplace (`.claude-plugin/marketplace.json`), so it installs from a GitHub repo or a local path — no official marketplace listing required:

```
claude
> /plugin marketplace add <owner>/<repo>          # or a local path to this directory
> /plugin install nivello-skills@nivello
```

Alternatives: `claude --plugin-dir <path-to>/nivello-skills` for development, or copy `skills/spec-feature` and `skills/implement` into your repo's `.claude/skills/`.

## The loop

```
/spec-feature a billing export for enterprise customers
  → grilling → plan approved → CORE-51..CORE-58 on the board, edges wired

/implement <epicId>
  → claims CORE-51 → in_progress → implements → memory handoff → closed
  → CORE-52's Blocked badge clears on the board, ready for the next session
```
