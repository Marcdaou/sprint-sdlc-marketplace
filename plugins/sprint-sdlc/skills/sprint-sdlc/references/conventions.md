# Shared conventions for every sprint-sdlc stage

## Work folder
One folder per story at `sdlc/<id>-<slug>/` in the project root, where `<id>` is
the Jira key (e.g. `SC-12`) or `FDR-<YYYYMMDD>` for a Founder-panel story.
It holds, in order: `status.md`, `intent.md`, `spec.md`, `plan.md`,
`testreport.md`, `screenshots/`. After the build stage creates the worktree, the
folder lives inside the worktree and is committed with the feature, so the PR
carries the whole artifact chain (the playbook's audit trail).

## status.md
```
# <id>: <title>
source: jira <KEY> | founder panel <date>
worktree: <path or ->
branch: <name or ->
| stage  | state                          | artifact      | when |
| plan   | done / approved / changes      | intent.md     |      |
| design | ...                            | spec.md, figma|      |
| build  | ...                            | plan.md       |      |
| test   | ...                            | testreport.md |      |
| deploy | ...                            | PR, preview   |      |
```
Agents set `done`; only the orchestrator sets `approved` after the user says so.

## Every agent
- Read the project's `CLAUDE.md` first and obey its Gotchas.
- Read every earlier artifact in the work folder before working.
- End with a short report: what you did, the artifact path, links, and
  "Open questions" for anything that needs a human decision. You cannot ask
  the user directly.
- If a required MCP server is not connected, stop and report it. Never invent
  Jira keys, Figma links, test results or URLs.
- Front-end only: no backend, schema, or Supabase changes unless the spec says so.
- Never deploy to production, never merge, never push to main.
