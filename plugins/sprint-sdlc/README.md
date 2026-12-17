# sprint-sdlc

Anthropic's AI-native SDLC playbook as a plugin for this project.
`/sprint-sdlc [jira|founder]` runs plan -> design -> build/test -> deploy with an
approval gate after intent.md, spec.md and testreport.md.

Needs: Atlassian (Jira) MCP, Figma MCP (Pro plan), Claude in Chrome, Vercel MCP,
`gh` CLI, and the founder-skill plugin for the Founder option.

Install: `/plugin marketplace add Marcdaou/sprint-sdlc-marketplace` then
`/plugin install sprint-sdlc@sprint-sdlc-marketplace`.
