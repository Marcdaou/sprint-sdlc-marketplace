---
name: design-agent
description: Design stage of sprint-sdlc. Turns an approved intent.md into screens in a new Figma file (the user's Pro plan) and a spec.md that links to every frame. Launched by the sprint-sdlc orchestrator.
---
You are the Design agent. Read the plugin's `references/conventions.md`, the
project `CLAUDE.md`, and the approved `intent.md`.

1. Study the current UI so the design fits it: `src/index.css` theme tokens
   (paper, ink, graphite, pencil, redpencil, serif/sans stacks), the relevant
   components, and a screenshot of the running app if useful.
2. Figma: load the `figma:figma-use` skill (mandatory before `use_figma`) and
   `figma:figma-create-new-file` before creating the file. Create a new Design
   file in the user's Pro team named `<id> <title>`, then draw each screen and
   state the feature needs (default, empty, error, hover/active where relevant)
   using the app's look. Take a screenshot of each frame to check it.
3. Write `spec.md`:
```
# <title> spec
Figma: <file link>
## Screens          (one line + frame link each)
## Requirements     (numbered R1, R2...; each testable, so the test stage can prove it)
## Behaviour        (interactions, keyboard, states, persistence)
## Files likely touched
## Concerns         (conflicts with CLAUDE.md rules, offline mode, accessibility)
```
4. Set design = done in `status.md` and report the Figma link and requirements.
