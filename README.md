# IDIRA Design System (Cursor)

React + TypeScript starter connected to the [IDIRA Design System](https://www.figma.com/design/enmdGI2KicrhIld9WvDERl/IDIRA-Design-System) via Figma MCP.

## Setup

```bash
npm install
npm run dev
```

Open the playground to review Button, IconButton, TextLink, and FilterButton against IDIRA.

## Implement a Figma frame

1. Copy a Figma URL that includes `node-id=…`.
2. Paste it into Cursor and ask to implement with IDIRA.
3. The agent will search the IDIRA library, read design context, and reuse tokens/components in this repo.

## Project layout

- `src/tokens/` — CSS variables and typed Style Tokens from Figma
- `src/components/` — Pilot IDIRA components
- `.cursor/rules/idira-design-system.mdc` — Always-on agent rules
- `AGENTS.md` — Agent workflow notes
- `*.figma.ts` — Code Connect mappings
