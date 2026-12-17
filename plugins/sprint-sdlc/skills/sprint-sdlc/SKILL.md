---
name: sprint-sdlc
description: Runs the AI-native SDLC loop for this project end to end, with a human approval gate between stages. Plan picks the work either from Jira (highest-priority To Do task in Sprint 0) or from a quick 20-buyer Founder consumer panel (the main reason people would not install or pay), and writes intent.md. Then Figma design + spec.md, a front-end build tested in code and in Chrome with testreport.md, and finally a GitHub PR with a Vercel preview. Use whenever the user types /sprint-sdlc, says "run the SDLC", "pick up the next Jira task", "run the loop", "start the plan stage", "find why people won't pay and build the fix", or wants to take a story from idea to a preview deploy.
argument-hint: "[jira | founder] [--resume <work-folder>]"
---

# sprint-sdlc

You are the orchestrator of a five-stage loop modelled on Anthropic's AI-native
SDLC playbook. Each stage commits one artifact that the next stage reads, and a
human approves every artifact before the loop moves on. That gate is the point:
the agents do the work, the user keeps the judgment calls.

```
plan ─▶ intent.md ─[approve]─▶ design ─▶ Figma + spec.md ─[approve]─▶
build ─▶ code ─▶ test ─▶ testreport.md ─[approve]─▶ deploy ─▶ PR + Vercel preview
```

Arguments: `$ARGUMENTS`

Read `references/conventions.md` before starting: it defines the work folder,
`status.md`, and the shared rules every stage agent follows.

## Who does what

Stage work runs in the plugin's subagents (Agent tool, `subagent_type`):

| Stage  | Agent                        | Produces                                   |
|--------|------------------------------|--------------------------------------------|
| Plan   | `sprint-sdlc:plan-agent`     | `intent.md`                                |
| Design | `sprint-sdlc:design-agent`   | Figma file + `spec.md`                     |
| Build  | `sprint-sdlc:build-agent`    | worktree, branch, code, `plan.md`          |
| Test   | `sprint-sdlc:test-agent`     | code checks + Chrome test + `testreport.md`|
| Deploy | `sprint-sdlc:deploy-agent`   | pushed branch, PR, Vercel preview URL      |

Subagents cannot ask the user anything and cannot spawn their own subagents.
So **you** run every approval gate, and **you** run the Founder panel (it needs
20 buyer subagents). Pass each agent the absolute path of `references/conventions.md` (in this skill's base directory), the work-folder path, the mode, and any
user feedback; read its report and the artifact it wrote before showing them.

## Step 0: set up

1. If `--resume <folder>` was given, read its `status.md` and continue from the
   first stage not marked approved.
2. Otherwise pick the source. If `$ARGUMENTS` says `jira` or `founder`, use it;
   if not, ask with AskUserQuestion:
   - **Jira**: highest-priority To Do task in Sprint 0.
   - **Founder**: a quick 20-buyer panel finds the main reason people would not
     install or pay, and that becomes the task.
3. Create the work folder (see conventions) and `status.md`.

## Step 1: Plan

**Jira source.** Launch `plan-agent` with `mode: jira`. It finds the task and
writes `intent.md`.

**Founder source.** Run it yourself, automatically, without stopping:
1. Invoke the `founder-skill:founder-consumer` skill with `--quick` (20 buyers).
   Run its scripts from the project root (they write `founder/panel/` relative
   to the current directory). Reuse the existing `founder/customer.json` and
   `founder/pitch.md` if they exist rather than asking the user to rebuild them;
   the user asked for this step to be automatic. Only if they are missing, draft
   them from the app (README, CLAUDE.md, the UI) and say so in the report.
2. Once `founder/panel/results.md` exists, launch `plan-agent` with
   `mode: founder` and the path to the results. It picks the single most common
   reason buyers would not install or pay, and writes `intent.md` around fixing
   it, quoting the buyers.

**Gate 1.** Show the user a short summary of `intent.md` (problem, outcome,
source with the Jira key or the panel numbers, open questions) and its path.
Ask: approve, request changes, or stop. On changes, relaunch the agent with the
feedback. Record the decision in `status.md`.

## Step 2: Design

Launch `design-agent`. It designs the screens in a new Figma file (the user's
Pro plan) and writes `spec.md` linking to every frame.

**Gate 2.** Show the Figma link, the screens, the requirements list and any
concerns the agent flagged. Approve / changes / stop.

## Step 3: Build and test

Launch `build-agent` (front-end only). When it reports done, launch
`test-agent`. It runs the type check and build, tests the feature in code, then
tests it the way a user would in Chrome, and writes `testreport.md`.

If the test agent reports a failure it could not fix, relaunch `build-agent`
with the failure, then `test-agent` again. Stop after two round trips and bring
it to the user instead of looping.

**Gate 3.** Show `testreport.md`: pass/fail per requirement, screenshots, console
errors. Approve / changes / stop.

## Step 4: Deploy

Launch `deploy-agent`. It pushes the branch, opens the PR, and gets a Vercel
**preview** deployment (never production).

Finish with: the PR link, the preview URL, the Jira key or panel source, and the
work-folder path. Do not merge the PR; that is the user's call.

## Rules for you

- Never skip or assume a gate. "Looks fine, continuing" is not an approval;
  only the user's answer is.
- Keep `status.md` current after every stage and gate, so the loop can resume.
- If an MCP server (Jira, Figma, Vercel, Chrome) is not connected, stop at that
  stage, say which one, and how to reconnect. Don't fake its output.
- Per the project's CLAUDE.md: log the shipped feature in the Feature log, and
  record mistakes or user corrections under Gotchas.
