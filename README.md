# nivello-skills

Nivello's agent skills for Claude Code: plan features into your Nivello board, then let agents work them one issue at a time — with state handed between sessions through agent memory.

| Skill | What it does |
|---|---|
| `/spec-feature` | Grills you about a feature, drafts a deliverable → epics → issues tree with blocked-by edges, publishes it atomically after your approval, and stores the spec summary in the deliverable's agent memory. |
| `/implement` | Takes an issue key or an epic, claims the next workable issue from the frontier, reads the inherited memory (deliverable → epic → issue), implements to the acceptance criteria, then hands off: memory rewritten, issue closed with a summary. |

## Quick start

```bash
npm i -g nivello            # the CLI the skills drive — https://www.npmjs.com/package/nivello
nivello auth login          # paste a token from Nivello → user menu → API Tokens
cd your-repo && nivello init
```

Then, inside Claude Code:

```
/plugin marketplace add NivelloAI/nivello-skills
/plugin install nivello-skills@nivello
```

Restart Claude Code (or run `/reload-plugins`) and `/spec-feature` and `/implement` are available in every session.

## Prerequisites

1. The `nivello` CLI: `npm i -g nivello` (Node 18+). Zero-install alternative: `npx -y nivello ...`
2. A personal access token (Nivello → user menu → **API Tokens**), then `nivello auth login` — or set `NIVELLO_TOKEN` for CI and cloud agents
3. A bound repo: `nivello init` (writes `.nivello.json` with the team; commit it so every session and teammate shares it)

Using other skill suites (e.g. mattpocock-skills) instead or as well? `nivello init --with-agent-docs` generates `docs/agents/issue-tracker.md`, which teaches any tracker-agnostic skill the same operations.

## Install

This repository is both a plugin and its own single-plugin marketplace (`.claude-plugin/marketplace.json`), so it installs straight from GitHub — no official marketplace listing required:

```
claude
> /plugin marketplace add NivelloAI/nivello-skills
> /plugin install nivello-skills@nivello
```

Updating later: `/plugin marketplace update nivello` then `/plugin update nivello-skills@nivello`.

Alternatives:

- **Local checkout**: `/plugin marketplace add /path/to/nivello-skills` (same install command afterwards)
- **Development**: `claude --plugin-dir /path/to/nivello-skills`
- **No plugins**: copy `skills/spec-feature` and `skills/implement` into your repo's `.claude/skills/`

## The loop

```
/spec-feature a billing export for enterprise customers
  → grilling → plan approved → CORE-51..CORE-58 on the board, edges wired

/implement <epicId>
  → claims CORE-51 → in_progress → implements → memory handoff → closed
  → CORE-52's Blocked badge clears on the board, ready for the next session
```

## Links

- CLI on npm: https://www.npmjs.com/package/nivello
- Nivello: https://www.nivello.ai
