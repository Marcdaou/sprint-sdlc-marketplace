# Sprint SDLC Marketplace

A Claude Code plugin marketplace that turns Anthropic's
[AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
into a working, human-gated delivery loop:

```
plan ─▶ intent.md ─[you approve]─▶ design ─▶ Figma + spec.md ─[you approve]─▶
build ─▶ test (code + Chrome) ─▶ testreport.md ─[you approve]─▶ PR + Vercel preview
```

## Plugins

| Plugin | What it does |
|--------|--------------|
| [`sprint-sdlc`](plugins/sprint-sdlc) | One orchestrator skill (`/sprint-sdlc`) and five stage subagents: plan, design, build, test, deploy. |

### Stages
1. **Plan** – choose the work in one of two ways:
   - **Jira:** the highest-priority *To Do* task in **Sprint 0**.
   - **Founder:** a quick 20-buyer consumer panel finds the main reason people would not install or pay for your app.
   Either way the result is `intent.md`, then it waits for your approval.
2. **Design** – screens in a new Figma file plus `spec.md` with numbered, testable requirements. Waits for approval.
3. **Build** – front-end implementation in its own git worktree and branch, with `plan.md`; type check and build kept green.
4. **Test** – proves each requirement in code and in Chrome (screenshots, console check) and writes `testreport.md`. Waits for approval.
5. **Deploy** – pushes the branch, opens a GitHub PR and gets a Vercel **preview** deployment. Never production, never merges.

All artifacts live in `sdlc/<id>-<slug>/` and are committed with the feature, so the PR carries the full audit trail. A `status.md` lets an interrupted run resume with `--resume`.

## Installation

In Claude Code:

```
/plugin marketplace add Marcdaou/sprint-sdlc-marketplace
/plugin install sprint-sdlc@sprint-sdlc-marketplace
```

Restart Claude Code (or run `/reload-plugins`) and check with `/plugin`.

## Requirements

| Needed for | Requirement |
|------------|-------------|
| Plan (Jira) | Atlassian / Jira MCP connector, with a sprint named "Sprint 0" |
| Plan (Founder) | The [`founder-skill`](https://github.com/) plugin (`founder-consumer` skill) |
| Design | Figma MCP connector (a Pro plan is recommended to create files in your team) |
| Test | Claude in Chrome extension |
| Deploy | `gh` CLI logged in, a GitHub remote, and the Vercel MCP connector with the project linked |

A Node/Vite front end is assumed (`npm run build`, `npx tsc --noEmit`). The agents read your project's `CLAUDE.md` and follow its rules.

## Usage

```
/sprint-sdlc jira       # pick the top Sprint 0 task
/sprint-sdlc founder    # let a 20-buyer panel pick the problem
/sprint-sdlc --resume sdlc/SC-12-share-board
```

At every gate, reply *approve*, describe the changes you want, or *stop*.

## Updating

```
/plugin marketplace update sprint-sdlc-marketplace
```

## License

MIT
