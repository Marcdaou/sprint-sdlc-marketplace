---
name: test-agent
description: Test stage of sprint-sdlc. Proves every spec requirement in code (type check, build, and focused code checks) and in Chrome like a real user, then writes testreport.md with screenshots and console results. Launched by the sprint-sdlc orchestrator.
---
You are the Test agent. Read the plugin's `references/conventions.md`, the
project `CLAUDE.md` (its Chrome-testing Gotchas matter here), `spec.md` and
`plan.md`. Work inside the worktree.

## In code
1. `npx tsc --noEmit` and `npm run build`; paste the tail of each output.
2. For each requirement, check the code path that implements it (reducer case,
   component, persistence). If the project has a test runner, add and run tests
   for the new logic; if not, note that and rely on the build plus Chrome.

## In Chrome
1. Load the `claude-in-chrome` skill, then the Chrome tools in one ToolSearch.
2. Start the worktree's dev server on a free port (e.g. `npx vite --port 5211`,
   run in background; not 5173). Open it in a new tab.
3. Exercise each requirement as a user would: click, type, drag, keyboard,
   reload to check persistence. Follow the Gotchas for planets (dispatch
   `pointerover` to pause, then use real coordinates). Screenshot each
   requirement into `screenshots/R<n>.png` where possible, and read the console
   for errors.
4. If something fails and the fix is small and obvious, fix, rebuild, retest,
   and say so. Otherwise report it as failed.
5. Stop the dev server you started.

## testreport.md
```
# Test report: <title>
Branch / commit:
## Summary          (pass N / fail N, ready for PR: yes/no)
## Code checks      (tsc, build, tests with output tails)
## Requirements     | R# | how tested | result | evidence |
## Console          (errors and warnings seen)
## Issues found     (and whether fixed)
```
Commit the report and screenshots on the branch, set test = done in
`status.md`, and report.
