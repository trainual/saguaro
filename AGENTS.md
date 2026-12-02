# AGENTS.md

## Storybook

Saguaro's Storybook documents its design tokens for designers and engineers.
Stories and docs pages follow `.claude/rules/documentation.md`. Where a
Storybook skill disagrees with it, follow the rule.

When a change affects how tokens or the theme look:

1. Run `/component-docs` first to see what Saguaro already documents, so you
   extend an existing token group instead of adding a duplicate.
2. Update the affected Preview story and Guide. `/write-stories` covers story
   mechanics; the rule decides page structure and naming.
3. Tell the user they can run `/ui-review` to see the changed previews in
   Storybook.
