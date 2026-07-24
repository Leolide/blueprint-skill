# blueprint-usage skill

A standalone Claude skill for building UIs with **Blueprint.js 6.x** (`@blueprintjs/core`)
in Foundry / OSDK React apps.

The skill lives in [SKILL.md](SKILL.md). It covers:

- **Components** — the Blueprint 6 component set and when to reach for each
- **Token system** — `--bp-palette-*`, `--bp-surface-*`, `--bp-typography-*`,
  `--bp-intent-*`, and how they relate to OSDK's `--osdk-*` tokens
- **Color contexts** — `intent` props for Blueprint components, `--bp-palette-*`
  for custom elements, `--osdk-*` for OSDK widgets (never hard-coded hex/oklch)
- **CSS `@layer` setup** — basic and theme-override configurations
- **Figma → Blueprint** component mapping
- **Spacing / z-index rules**, accessibility, form patterns, and anti-patterns

## Scope

This is the **Blueprint library layer** only. It pairs with — but does not
replace — an OSDK data + layout guide (client/provider setup, hooks, `--osdk-*`
tokens, layout patterns). Where the skill says "the OSDK guide," substitute
whatever guide plays that role in your project.

## Origin

Extracted from the `fe-develop` skill (`FE-Agent-Skill-main`,
`commands/fe-develop-blueprint.md`) and made self-contained with skill
frontmatter.
