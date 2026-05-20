---
name: design-system-voit-ds
description: Uses the VOIT Design System agent spec to create, review, and refactor implementation-ready web app UI with consistent tokens, components, accessibility, and agent-safe design rules.
---

<!-- TYPEUI_SH_MANAGED_START -->

# VOIT DS Skill

## Purpose

Use this skill to apply the VOIT Design System when creating, reviewing, or refactoring web app UI.

This file is the lightweight agent instruction layer. The detailed source of truth is `design.agent-optimized.md`.

## Required Source File

Before generating UI or design-system guidance, read and follow:

```txt
/design.agent-optimized.md
```

If the repository stores the file elsewhere, use the nearest equivalent path, such as:

```txt
/docs/design.agent-optimized.md
/docs/design.md
```

Do not duplicate the full token system inside this file. Use this skill to decide how to apply the full spec.

## When To Use This Skill

Use this skill when the task involves:

- building VOIT web app UI
- reviewing existing UI for design-system alignment
- creating or editing component specs
- mapping Figma styles to code
- writing implementation guidance for Claude Code, Codex, Cursor, OpenCode, Gemini CLI, or similar agents
- creating reusable frontend components
- improving accessibility, responsive behavior, or interaction states
- converting raw token exports into usable product rules

Do not use this skill for unrelated brand systems, marketing copy, backend logic, data modeling, or non-UI implementation unless the task explicitly connects to VOIT UI.

## Source Priority

When sources conflict, use this order:

1. Existing production code and reusable components
2. `design.agent-optimized.md`
3. Existing project-level `AGENTS.md`, `CLAUDE.md`, or repo instructions
4. VOIT Figma token names and local variables
5. This `SKILL.md`
6. Agent inference

If the correct decision is unclear, do not invent a silent solution. Use the closest existing pattern and mark the gap with:

```txt
TODO(design-system): [missing decision]
```

## Operating Rule

`SKILL.md` controls agent behavior.

`design.agent-optimized.md` controls design-system details.

Component implementation must use the detailed spec for:

- primitive tokens
- semantic tokens
- typography mapping
- spacing guidance
- radius guidance
- shadow and elevation mapping
- component anatomy
- component variants
- interaction states
- responsive behavior
- accessibility requirements
- Tailwind or CSS variable mapping
- QA checklist

## Design Intent

VOIT UI must feel:

- clear
- structured
- fast
- trustworthy
- precise
- minimal without feeling empty
- modern without becoming trendy

Use restrained visual decisions. Prefer consistency, legibility, and reusable patterns over decoration.

## Non-Negotiable Rules

Agents must:

- use semantic tokens before primitive tokens
- use primitive tokens only when no semantic token exists
- preserve existing production behavior unless explicitly asked to change it
- define all relevant component states
- include accessible HTML semantics
- include keyboard behavior for interactive components
- include visible `focus-visible` behavior
- include disabled, loading, empty, error, hover, active, and selected states when relevant
- validate mobile, tablet, and desktop behavior
- keep components reusable
- prefer system consistency over one-off local styling
- mark missing tokens, variants, or states with `TODO(design-system)`

Agents must not:

- invent colors, spacing, shadows, typography, or radii when existing tokens fit
- use arbitrary Tailwind colors such as `blue-600`, `slate-900`, or `gray-100` without token mapping
- hard-code raw hex values inside components unless building the token layer itself
- remove keyboard support
- remove visible focus indicators
- rely on color alone to communicate state
- create one-off component variants without marking them as proposed
- add gradients, glassmorphism, neon effects, decorative animation, or heavy shadows unless explicitly requested
- mix font families
- use display typography in dense product UI

## Token Application Rules

Use the semantic token layer from `design.agent-optimized.md` whenever possible.

Preferred usage patterns:

- primary text: `color.text.default`
- secondary text: `color.text.secondary`
- muted/helper text: `color.text.muted`
- primary action background: `color.action.primary.background`
- primary action foreground: `color.action.primary.foreground`
- default surface: `color.surface.default`
- subtle surface: `color.surface.subtle`
- default border: `color.border.subtle`
- focus border/ring: `color.border.focus`

If code does not yet expose semantic variables, create or map them before styling components directly.

Bad:

```tsx
<button className="bg-blue-600 text-white rounded-xl px-4 py-2" />
```

Better:

```tsx
<button className="bg-[var(--color-action-primary-background)] text-[var(--color-action-primary-foreground)] rounded-[var(--radius-button)] px-[var(--space-button-x)] py-[var(--space-button-y)]" />
```

## Component Generation Rules

When creating or editing a component, define or preserve:

- purpose
- anatomy
- variants
- sizes
- states
- semantic token usage
- keyboard behavior
- pointer behavior
- touch behavior
- responsive behavior
- empty state behavior, if applicable
- overflow behavior, if applicable
- accessibility acceptance criteria
- anti-patterns
- QA checklist

Required state coverage:

- default
- hover
- focus-visible
- active
- disabled
- loading, where applicable
- error, where applicable
- selected, where applicable
- empty, where applicable

## Supported Component Families

Use the detailed component rules in `design.agent-optimized.md` for:

- buttons
- inputs
- textareas
- selects
- checkboxes
- radios
- forms
- navigation
- tabs
- cards
- tables
- badges
- alerts
- toasts
- modals
- drawers
- popovers
- empty states
- loading states
- data display

If a component is missing from the detailed spec, build from the nearest existing component pattern and mark the missing guidance with `TODO(design-system)`.

## Accessibility Requirements

Target WCAG 2.2 AA.

All accessibility guidance must be testable.

Agents must ensure:

- interactive elements are keyboard reachable
- focus-visible states are visible and high contrast
- controls have accessible names
- inputs have labels or valid accessible labeling
- error states include text, not only color
- disabled states do not rely only on opacity or color
- modals trap focus and restore focus on close
- Escape closes dialogs, menus, popovers, and overlays where expected
- touch targets should be at least 44px where practical
- text and UI controls meet contrast requirements

## Responsive Rules

Use the responsive guidance from `design.agent-optimized.md`.

When generating UI, explicitly account for:

- mobile layout
- tablet layout
- desktop layout
- content wrapping
- long labels
- empty states
- overflow states
- dense data states

Do not assume desktop-only behavior.

## Output Structure For Design Guidance

When producing documentation, component specs, or implementation guidance, use this structure:

```md
# [Component or Pattern Name]

## Intent
## Anatomy
## Variants
## States
## Token Usage
## Responsive Behavior
## Accessibility Requirements
## Content Guidelines
## Anti-patterns
## QA Checklist
```

Keep guidance concise and implementation-ready.

## Output Structure For Code Tasks

When implementing UI, the agent should:

1. Inspect existing components and token setup.
2. Identify the relevant section of `design.agent-optimized.md`.
3. Reuse existing components where possible.
4. Add or map semantic tokens before adding local styles.
5. Implement states and accessibility behavior.
6. Verify responsive behavior.
7. Add `TODO(design-system)` only for missing system decisions.
8. Summarize what changed and what design-system rules were applied.

## Proposed Token Or Variant Rule

If a needed token, component, or variant does not exist, mark it as proposed.

Use this format:

```md
Proposed: `component.variant.name`
Reason: [why existing system does not cover this case]
Fallback: [closest existing VOIT DS token or component pattern]
```

Do not introduce proposed items silently.

## Anti-Pattern Checks

Before final output, check for and remove:

- arbitrary raw colors
- arbitrary spacing values
- arbitrary border radii
- unsupported shadows
- missing focus-visible states
- inaccessible clickable divs
- unlabeled inputs
- icon-only buttons without labels
- inconsistent button sizing
- one-off card styles
- visual-only error states
- desktop-only layouts
- display typography used for normal product UI

## Quality Gates

Final output must satisfy:

- semantic tokens are used first
- component states are complete
- accessibility requirements are testable
- responsive behavior is addressed
- new design decisions are marked `proposed` or `TODO(design-system)`
- existing app behavior is preserved unless explicitly changed
- implementation is reusable, not screen-specific
- guidance is concise enough for coding agents to follow

## Relationship To Repo-Level Agent Files

Use `AGENTS.md` or `CLAUDE.md` to point agents to this skill and the detailed design spec.

Recommended repo structure:

```txt
/SKILL.md
/AGENTS.md
/CLAUDE.md
/docs/design.agent-optimized.md
/docs/components/button.md
/docs/components/input.md
/docs/components/modal.md
```

Recommended `AGENTS.md` instruction:

```md
When working on VOIT UI, follow `/SKILL.md` first, then use `/docs/design.agent-optimized.md` as the detailed design-system source of truth. Use semantic tokens before primitive tokens. Do not introduce one-off visual styles unless explicitly requested.
```

Recommended `CLAUDE.md` instruction:

```md
For VOIT UI tasks, follow `/SKILL.md` and `/docs/design.agent-optimized.md`. Preserve existing behavior, use semantic tokens, implement complete states, and mark missing design-system decisions with `TODO(design-system)`.
```

## Acceptance Checklist

Before considering work complete, verify:

- `design.agent-optimized.md` was followed
- existing components were reused where possible
- semantic tokens were used before primitives
- no unsupported raw values were introduced
- all relevant states are implemented
- keyboard behavior works
- focus-visible behavior exists
- responsive behavior is handled
- accessibility requirements are testable
- unclear decisions are marked with `TODO(design-system)`
- proposed tokens or variants are clearly labeled

<!-- TYPEUI_SH_MANAGED_END -->
