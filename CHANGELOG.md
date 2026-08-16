# Changelog

All notable changes to the IDIRA Design System will be documented in this file.

## [0.1.0] — 2026-08-16

### Added

#### Components (29 implemented)
- **Button** — main / secondary / text variants; large / medium / small sizes
- **Accordion** — idle/collapsed, expanded, with action-menu, with start icon, multiple/single-expand modes
- **ActionMenu** — with dividers, without icons, interactive trigger, scrollable (max 7 visible items)
- **Card** — selectable / selected states
- **ChartDonut** — 1–4 categories, long title, custom colors, no-header controls
- **Checkbox** — checked, disabled, disabled-checked states
- **Dialog** — sizes S / M / L / XL / flexible; confirm-delete, with actions, no cancel, header icon, scrollable content
- **FilterButton** — selected state
- **Footer** — actions and finish variants
- **Header** — subtitle, label, back button, user avatar, Cora, notifications, help
- **IconButton** — multiple sizes and states
- **InputField** — multiline, error, disabled, read-only
- **Label** — approved / warning / error / info / low / status variants; outlined and shade modes
- **Listbox** — single select, searchable, multi-select, create-new, many-items scroll
- **NumberField** — with min / max constraints
- **Radio** — group and disabled states
- **SearchFilter** — controlled with clear button
- **SelectList** — many-items scroll, long content, disabled, error
- **SideNav** — modules layout
- **StatusLabel** — critical / high / medium / low / info / idle; filled and outline variants
- **Stepper** — interactive wizard, visited-middle state
- **SystemMessage** — info / success / warning / fail types
- **Table** — sorting, selection, actions, loading skeleton, empty state, compact rows, full-featured
- **Tabs** — horizontal and vertical (standalone and group); badges and disabled tabs
- **Tag** — clickable, removable, link, disabled
- **TextArea** — advisory text, error with advisory
- **TextLink** — disabled state
- **Toast** — title-only, closable, auto-dismiss, imperative provider
- **Toggle** — on/off with labels and disabled states

#### Foundations
- Dark theme (`#0f1722` background)
- CSS custom properties with `idira-` prefix
- RTL (right-to-left) support for Hebrew and other RTL languages
- React 19 + TypeScript strict mode
- Vite library build (`dist/index.cjs`, `dist/index.mjs`, `dist/types/`)
- Storybook 8.6 for visual development and documentation
- Figma Code Connect integration (`@figma/code-connect`)

### Technical
- Built with React ^19.1.0, TypeScript ~5.8.3, Vite ^6.3.5
- Storybook ^8.6.18 with `@storybook/react-vite`
- Recharts ^3.10.1 for chart components
- Peer dependencies: `react >= 18`, `react-dom >= 18`
