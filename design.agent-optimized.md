---
name: voit-design-system-agent-spec
version: 0.1.0
status: agent-ready-draft
source_file: VOIT DS
source_page: Cover
source_extracted_at: 2026-05-20T20:49:57.862Z
intended_use: Persistent design guidance for AI coding agents such as Claude Code, Codex, Cursor, or other repo-aware LLM agents.
---

# VOIT Design System — Agent-Optimized Spec

## 0. How AI Agents Must Use This File

This file is the source of truth for generating, editing, reviewing, and refactoring VOIT product UI.

When building UI:

1. Use semantic tokens first.
2. Use primitive tokens only when no semantic token exists.
3. Do not invent colors, spacing, shadows, typography, or radii.
4. Do not hard-code raw hex values inside components unless creating the token layer itself.
5. Build missing components from the component specs in this file.
6. If a token or component state is missing, choose the closest existing pattern, then leave a `TODO(design-system)` note.
7. Prefer simple, accessible, production-ready UI over decorative complexity.
8. Maintain consistency across all screens before introducing variation.
9. Do not create one-off visual styles unless explicitly requested.
10. If modifying existing UI, preserve behavior and improve only the design-system alignment requested.

### Agent Output Requirements

When an agent implements UI using this file, it should:

- Reference the semantic token names in code when possible.
- Keep components reusable.
- Use accessible HTML semantics.
- Include keyboard, focus, hover, disabled, loading, and error states where relevant.
- Validate responsive behavior at mobile, tablet, and desktop breakpoints.
- Avoid vague style comments like “make it modern.” Translate style into tokens and component decisions.

### Good Agent Behavior

The agent should say or reason internally in this way:

- “This is a primary action, so use `color.action.primary.background`.”
- “This is helper text, so use `type.caption` or `type.body.small` with `color.text.muted`.”
- “This is a card surface, so use `color.surface.default`, `radius.large`, `shadow.xs`, and `border.subtle`.”
- “This screen needs responsive layout, so use the 4-column mobile, 5-column tablet, and 8-column desktop grid guidance.”

### Bad Agent Behavior

Do not do this:

- Pick arbitrary Tailwind colors like `blue-600`, `gray-100`, or `slate-900`.
- Use random border radii like `rounded-xl` without mapping to a radius token.
- Add gradients, glassmorphism, neon effects, or heavy shadows unless explicitly requested.
- Mix multiple font families.
- Use large display typography in dense product UI.
- Create buttons, cards, or inputs with inconsistent padding.
- Use color alone to communicate state.

---

## 1. Product Design Intent

VOIT UI should feel:

- Clear
- Structured
- Fast
- Trustworthy
- Precise
- Minimal without feeling empty
- Modern without looking trendy

The visual language is built around a neutral urban gray foundation, a strong VOIT blue action color, subtle cool secondary tones, generous but controlled spacing, sharp typography, and restrained elevation.

Use the design system to create product interfaces that are easy to scan, easy to operate, and easy to extend.

---

## 2. Token Decision Hierarchy

Agents must apply tokens in this order:

1. **Semantic tokens**: product meaning, preferred for all UI work.
2. **Component tokens**: component-specific aliases.
3. **Primitive tokens**: raw ramps from Figma extraction.
4. **Fallback rule**: if missing, use nearest semantic token and leave `TODO(design-system)`.

Example:

```tsx
// Good
<Button className="bg-[var(--color-action-primary-background)] text-[var(--color-action-primary-foreground)]" />

// Bad
<Button className="bg-blue-600 text-white" />
```

---

## 3. Primitive Tokens

These are the raw source tokens extracted from Figma. Do not use these directly in components unless semantic tokens are unavailable.

### 3.1 Base Colors

| Token | Value | Use |
|---|---:|---|
| `.Global/colors/base/White` | `#FFFFFF` | Primary page and surface background |
| `.Global/colors/base/Black` | `#000000` | Avoid for normal UI text; prefer `urban/950` |

### 3.2 Urban Neutral Ramp

Primary neutral ramp for text, borders, backgrounds, surfaces, and muted UI.

| Token | Value |
|---|---:|
| `.Global/colors/urban/25` | `#F0F1F3` |
| `.Global/colors/urban/50` | `#E0E2E7` |
| `.Global/colors/urban/100` | `#C2C6CE` |
| `.Global/colors/urban/200` | `#A3A9B6` |
| `.Global/colors/urban/300` | `#858D9D` |
| `.Global/colors/urban/400` | `#757E91` |
| `.Global/colors/urban/500` | `#667085` |
| `.Global/colors/urban/600` | `#5C6578` |
| `.Global/colors/urban/700` | `#525A6A` |
| `.Global/colors/urban/800` | `#3D4350` |
| `.Global/colors/urban/900` | `#292D35` |
| `.Global/colors/urban/950` | `#14161B` |

### 3.3 VOIT Brand Blue Ramp

Primary brand and action ramp.

| Token | Value |
|---|---:|
| `.Global/colors/voit/25` | `#E5EDFF` |
| `.Global/colors/voit/50` | `#CCDBFF` |
| `.Global/colors/voit/100` | `#99B7FF` |
| `.Global/colors/voit/200` | `#6694FF` |
| `.Global/colors/voit/300` | `#3370FF` |
| `.Global/colors/voit/400` | `#1A5EFF` |
| `.Global/colors/voit/500` | `#004CFF` |
| `.Global/colors/voit/600` | `#0044E5` |
| `.Global/colors/voit/700` | `#003DCC` |
| `.Global/colors/voit/800` | `#002E99` |
| `.Global/colors/voit/900` | `#001E66` |
| `.Global/colors/voit/950` | `#000F33` |

### 3.4 Stormy Secondary Ramp

Cool secondary ramp for supporting surfaces, selected backgrounds, data UI, and subdued brand moments.

| Token | Value |
|---|---:|
| `.Global/colors/stormy/25` | `#EDEFF6` |
| `.Global/colors/stormy/50` | `#DCDEED` |
| `.Global/colors/stormy/100` | `#B8BDDB` |
| `.Global/colors/stormy/200` | `#959DCA` |
| `.Global/colors/stormy/300` | `#717CB8` |
| `.Global/colors/stormy/400` | `#606BAF` |
| `.Global/colors/stormy/500` | `#4E5BA6` |
| `.Global/colors/stormy/600` | `#465295` |
| `.Global/colors/stormy/700` | `#3E4985` |
| `.Global/colors/stormy/800` | `#2F3764` |
| `.Global/colors/stormy/900` | `#1F2442` |
| `.Global/colors/stormy/950` | `#101221` |

### 3.5 Ash Ramp

Partial source ramp. Use only for subtle cool surfaces until the full ramp exists.

| Token | Value |
|---|---:|
| `.Global/colors/ash/25` | `#EFF0F5` |
| `.Global/colors/ash/50` | `#DFE1EA` |

---

## 4. Semantic Color Tokens

Agents should use these semantic aliases in implementation.

### 4.1 Background and Surface

| Semantic Token | Primitive Value | Use |
|---|---|---|
| `color.background.default` | `base/White` `#FFFFFF` | Main app/page background |
| `color.background.subtle` | `urban/25` `#F0F1F3` | App shell, subtle page sections |
| `color.background.muted` | `urban/50` `#E0E2E7` | Muted panel background, disabled area |
| `color.surface.default` | `base/White` `#FFFFFF` | Cards, panels, menus, dialogs |
| `color.surface.subtle` | `urban/25` `#F0F1F3` | Nested surface, table header, code block |
| `color.surface.selected` | `voit/25` `#E5EDFF` | Selected row, active item background |
| `color.surface.brand-subtle` | `voit/50` `#CCDBFF` | Brand-tinted emphasis panel |

### 4.2 Text

| Semantic Token | Primitive Value | Use |
|---|---|---|
| `color.text.default` | `urban/950` `#14161B` | Primary text |
| `color.text.strong` | `urban/900` `#292D35` | Headings if `urban/950` feels too stark |
| `color.text.secondary` | `urban/700` `#525A6A` | Secondary body text |
| `color.text.muted` | `urban/500` `#667085` | Metadata, helper text, placeholders |
| `color.text.disabled` | `urban/300` `#858D9D` | Disabled text |
| `color.text.inverse` | `base/White` `#FFFFFF` | Text on dark or blue fills |
| `color.text.brand` | `voit/600` `#0044E5` | Links and brand text |

### 4.3 Border

| Semantic Token | Primitive Value | Use |
|---|---|---|
| `color.border.subtle` | `urban/50` `#E0E2E7` | Default card/input/table borders |
| `color.border.default` | `urban/100` `#C2C6CE` | Stronger component boundary |
| `color.border.strong` | `urban/300` `#858D9D` | High-emphasis divider or selected border |
| `color.border.focus` | `voit/500` `#004CFF` | Focus ring or focused input border |
| `color.border.selected` | `voit/500` `#004CFF` | Selected control border |
| `color.border.disabled` | `urban/50` `#E0E2E7` | Disabled component boundary |

### 4.4 Action

| Semantic Token | Primitive Value | Use |
|---|---|---|
| `color.action.primary.background` | `voit/500` `#004CFF` | Primary button background |
| `color.action.primary.hover` | `voit/600` `#0044E5` | Primary button hover |
| `color.action.primary.pressed` | `voit/700` `#003DCC` | Primary button pressed |
| `color.action.primary.foreground` | `base/White` `#FFFFFF` | Text/icon on primary action |
| `color.action.secondary.background` | `base/White` `#FFFFFF` | Secondary button background |
| `color.action.secondary.hover` | `urban/25` `#F0F1F3` | Secondary button hover |
| `color.action.secondary.foreground` | `urban/950` `#14161B` | Secondary button text/icon |
| `color.action.tertiary.foreground` | `voit/600` `#0044E5` | Link-style button |
| `color.action.disabled.background` | `urban/50` `#E0E2E7` | Disabled button background |
| `color.action.disabled.foreground` | `urban/300` `#858D9D` | Disabled button text/icon |

### 4.5 State Colors

The source file does not include dedicated success, warning, or danger ramps. Until those exist, use conservative fallback colors only where product states require them.

| Semantic Token | Fallback Value | Use |
|---|---:|---|
| `color.state.info.background` | `voit/25` `#E5EDFF` | Informational callout background |
| `color.state.info.foreground` | `voit/700` `#003DCC` | Informational text/icon |
| `color.state.success.background` | `#ECFDF3` | Temporary fallback only |
| `color.state.success.foreground` | `#027A48` | Temporary fallback only |
| `color.state.warning.background` | `#FFFAEB` | Temporary fallback only |
| `color.state.warning.foreground` | `#B54708` | Temporary fallback only |
| `color.state.danger.background` | `#FEF3F2` | Temporary fallback only |
| `color.state.danger.foreground` | `#B42318` | Temporary fallback only |

When using fallback state colors, add this comment near the token definition:

```css
/* TODO(design-system): Replace temporary state fallback with official VOIT success/warning/danger ramp. */
```

---

## 5. Typography

Use Inter as the only font family unless a future brand update explicitly adds another typeface.

### 5.1 Primitive Type Scale

| Token | Font | Size | Line Height | Tracking | Use |
|---|---|---:|---:|---:|---|
| `Display/1` | Inter Regular | 96px | 106px | -3.6px | Marketing hero only |
| `Display/2` | Inter Regular | 80px | 94px | -2.5px | Large brand/editorial moments |
| `Display/3` | Inter Regular | 56px | 66px | -2px | Small hero, major landing sections |
| `Heading/1` | Inter Regular | 48px | 58px | -1.5px | Page title, major modal title |
| `Heading/2` | Inter Regular | 36px | 43px | -1px | Section heading |
| `Heading/3` | Inter Regular | 32px | 40px | -0.8px | Subsection heading |
| `Title/1` | Inter Regular | 28px | 34px | -0.6px | Large card title, panel title |
| `Title/2` | Inter Regular | 22px | 28px | -0.5px | Modal title, feature title |
| `Title/3` | Inter Regular | 20px | 25px | -0.4px | Compact section title |
| `Body/Large` | Inter Regular | 18px | 23px | -0.4px | Intro copy, prominent body |
| `Body/Medium` | Inter Regular | 16px | 21px | -0.1px | Default UI text |
| `Body/Small` | Inter Regular | 14px | 18px | -0.1px | Dense UI text, table cells |
| `Other/Caption` | Inter Regular | 12px | 16px | 0px | Captions, helper text, metadata |
| `Other/Subheadline` | Inter Regular | 11px | 15px | 0.1px | Overlines, compact labels |
| `Other/Note` | Inter Regular | 10px | 13px | 0.1px | Tiny metadata only |

### 5.2 Semantic Type Tokens

| Semantic Token | Primitive Token | Use |
|---|---|---|
| `type.page.title` | `Heading/1` | Primary page title |
| `type.page.subtitle` | `Body/Large` | Supporting page intro |
| `type.section.title` | `Heading/2` | Major content section |
| `type.panel.title` | `Title/2` | Cards, side panels, drawers |
| `type.card.title` | `Title/3` | Card titles |
| `type.body.default` | `Body/Medium` | Default body text |
| `type.body.small` | `Body/Small` | Secondary text, tables, dense controls |
| `type.caption` | `Other/Caption` | Metadata, labels, helper text |
| `type.overline` | `Other/Subheadline` | All-caps or short label text |
| `type.micro` | `Other/Note` | Rare microcopy only |

### 5.3 Typography Rules for Agents

- Use `Body/Medium` as the default UI text size.
- Use `Body/Small` for dense data, tables, and compact controls.
- Use `Title/2` or `Title/3` for component titles.
- Use `Heading/1–3` for actual page structure, not for visual emphasis inside small components.
- Use display styles only for marketing or editorial screens.
- Do not use bold by default. The source scale is Inter Regular. If emphasis is necessary, use color, hierarchy, spacing, or a future weight token.
- Do not mix arbitrary line heights.

---

## 6. Spacing and Layout

The source spacing values are aliases to scale tokens. The underlying pixel scale was not included in the extraction. Until the exact scale is available, agents should use this temporary interpreted scale and leave a `TODO(design-system)` if precision matters.

### 6.1 Interpreted Spacing Scale

| Token | Interpreted Value | Use |
|---|---:|---|
| `space.none` / `scale/0` | 0px | No spacing |
| `space.xsmall` / `scale/1` | 4px | Icon/text gap, tight controls |
| `space.small` / `scale/2` | 8px | Small gaps, compact padding |
| `space.medium` / `scale/3` | 12px | Default control gap |
| `space.large` / `scale/4` | 16px | Default card/control padding |
| `space.xlarge` / `scale/5` | 20px | Spacious card padding |
| `space.xxlarge` / `scale/6` | 24px | Section interior spacing |
| `space.huge` / `scale/7` | 32px | Large layout gap |
| `space.massive` / `scale/8` | 40px | Major section gap |
| `space.gigantic` / `scale/9` | 48px | Page-level vertical rhythm |
| `space.vast` / `scale/12` | 64px | Hero or major layout spacing |
| `space.web-margin-s` / `scale/13` | 80px | Desktop page margin candidate |

### 6.2 Layout Rules

- Use 4px/8px/12px/16px increments for dense product UI.
- Use 24px/32px/48px increments for page layout.
- Prefer fewer spacing values per screen.
- Use consistent vertical rhythm across repeated sections.
- Do not center large product layouts unless they are landing pages or empty states.
- Use responsive grid guidance instead of fixed widths.

---

## 7. Radius

### 7.1 Interpreted Radius Scale

| Semantic Token | Source Alias | Interpreted Value | Use |
|---|---|---:|---|
| `radius.none` | `scale/0` | 0px | Flush edges, tables, dividers |
| `radius.xsmall` | `scale/1` | 4px | Small controls, tags |
| `radius.small` | `scale/2` | 8px | Buttons, inputs |
| `radius.medium` | `scale/3` | 12px | Cards, popovers |
| `radius.large` | `scale/4` | 16px | Large cards, dialogs |
| `radius.xlarge` | `scale/5` | 20px | Feature panels |
| `radius.xxlarge` | `scale/6` | 24px | Large editorial containers |
| `radius.full` | `scale/17` | 9999px | Pills, avatars, circular icons |

### 7.2 Radius Rules

- Buttons and inputs should usually use `radius.small`.
- Cards should usually use `radius.medium` or `radius.large`.
- Pills and badges should use `radius.full`.
- Avoid mixing many radius sizes on the same screen.

---

## 8. Elevation, Shadows, Blur, and Borders

Use elevation sparingly. VOIT should feel structured and crisp, not floaty.

### 8.1 Shadow Tokens

| Semantic Token | Source Style | Use |
|---|---|---|
| `shadow.xs` | `$Shadows/xs` | Cards, subtle raised surfaces |
| `shadow.sm` | `$Shadows/sm` | Popovers, raised cards |
| `shadow.md` | `$Shadows/md` | Dropdowns, menus |
| `shadow.menu` | `$Shadows/Menu` | Menus requiring more separation |
| `shadow.lg` | `$Shadows/lg` | Drawers, medium dialogs |
| `shadow.xl` | `$Shadows/xl` | Large dialogs |
| `shadow.2xl` | `$Shadows/2xl` | Rare high-emphasis overlay |

### 8.2 Blur Tokens

| Semantic Token | Source Style | Use |
|---|---|---|
| `blur.xs` | `$Background-Blur/xs` 8px | Subtle overlay surface |
| `blur.sm` | `$Background-Blur/sm` 16px | Frosted popover if needed |
| `blur.md` | `$Background-Blur/md` 32px | Modal overlay layer if needed |
| `blur.lg` | `$Background-Blur/lg` 64px | Rare decorative/editorial use |
| `blur.xl` | `$Background-Blur/xl` 128px | Avoid in standard app UI |
| `blur.2xl` | `$Background-Blur/2xl` 256px | Avoid unless explicitly requested |

### 8.3 Border Rules

- Prefer real CSS borders for implementation unless matching Figma inner-shadow borders is required.
- Use `color.border.subtle` for most containers.
- Use `color.border.default` for controls and active card boundaries.
- Use `color.border.focus` for keyboard focus.
- Do not use borders darker than `urban/300` unless the component is selected, focused, or intentionally high-emphasis.

---

## 9. Motion

The source file contains no motion variables. Until official motion tokens exist, use this conservative temporary motion system.

| Token | Value | Use |
|---|---:|---|
| `motion.duration.fast` | 120ms | Hover, pressed, small opacity changes |
| `motion.duration.base` | 180ms | Dropdown/menu open, small component transition |
| `motion.duration.slow` | 240ms | Modal/drawer entrance |
| `motion.easing.standard` | `cubic-bezier(0.2, 0, 0, 1)` | Default |
| `motion.easing.enter` | `cubic-bezier(0, 0, 0.2, 1)` | Entering UI |
| `motion.easing.exit` | `cubic-bezier(0.4, 0, 1, 1)` | Exiting UI |

Motion rules:

- Motion should clarify state, not decorate.
- Avoid springy or playful motion unless a product moment explicitly calls for it.
- Keep interactions fast.
- Respect reduced-motion preferences.

---

## 10. Responsive Grid

### 10.1 Source Grid Tokens

| Grid | Columns | Gutter | Use |
|---|---:|---:|---|
| `Responsive/Desktop` | 8 | 20px | Desktop product layouts |
| `Responsive/Tablet` | 5 | 20px | Tablet layouts |
| `Responsive/Mobile` | 4 | 16px | Mobile layouts |
| `Columns-Grid/12` | 12 | 32px | Wide marketing/editorial layouts |
| `Columns-Grid/6` | 6 | 32px | Medium content layouts |
| `Columns-Grid/5` | 5 | 32px | Specialized layouts |
| `Columns-Grid/3` | 3 | 32px | Card groups |
| `Columns-Grid/2` | 2 | 32px | Split layouts |

### 10.2 Responsive Rules

- Mobile: 4 columns, 16px gutter.
- Tablet: 5 columns, 20px gutter.
- Desktop app UI: 8 columns, 20px gutter.
- Marketing/editorial desktop: 12 columns, 32px gutter.
- Avoid fixed pixel widths for primary content regions.
- Collapse multi-column layouts into stacked mobile layouts.
- Keep primary actions visible without horizontal scrolling.

---

## 11. Core Components

The source extraction found no component families. Agents must synthesize components from these specs until official Figma components are available.

### 11.1 Button

Purpose: trigger actions.

Variants:

- `primary`
- `secondary`
- `tertiary`
- `destructive` temporary fallback

Sizes:

| Size | Height | Padding | Type |
|---|---:|---|---|
| `sm` | 32px | 12px horizontal | `Body/Small` |
| `md` | 40px | 16px horizontal | `Body/Medium` |
| `lg` | 48px | 20px horizontal | `Body/Medium` |

Base styling:

- Radius: `radius.small`
- Gap: `space.small`
- Icon size: 16px for `sm`, 18px for `md`, 20px for `lg`
- Font: Inter Regular
- Use visible focus ring

Primary button:

- Background: `color.action.primary.background`
- Text/icon: `color.action.primary.foreground`
- Hover: `color.action.primary.hover`
- Pressed: `color.action.primary.pressed`
- Disabled: `color.action.disabled.background` + `color.action.disabled.foreground`

Secondary button:

- Background: `color.action.secondary.background`
- Text/icon: `color.action.secondary.foreground`
- Border: `color.border.default`
- Hover background: `color.action.secondary.hover`

Tertiary button:

- Background: transparent
- Text/icon: `color.action.tertiary.foreground`
- Hover background: `color.surface.selected`

Button rules:

- One primary button per decision area.
- Do not place multiple primary buttons in the same card unless each controls a separate repeated item.
- Loading buttons must preserve width to avoid layout shift.
- Icon-only buttons require an accessible label.

### 11.2 Text Input

Purpose: collect text values.

States:

- default
- hover
- focus
- error
- disabled
- read-only

Base styling:

- Height: 40px default
- Padding: `space.medium` horizontal
- Radius: `radius.small`
- Background: `color.surface.default`
- Border: `color.border.default`
- Text: `color.text.default`
- Placeholder: `color.text.muted`
- Focus border: `color.border.focus`
- Focus ring: VOIT blue with low opacity
- Disabled background: `color.background.muted`
- Disabled text: `color.text.disabled`

Input rules:

- Always associate labels using `label` and `htmlFor` or equivalent.
- Place helper/error text below the input.
- Do not rely only on border color for error state; include error text.
- Use `Body/Medium` for input text.
- Use `Caption` for helper text.

### 11.3 Select / Dropdown

Use the same visual shell as Text Input.

Rules:

- Selected value uses `color.text.default`.
- Placeholder uses `color.text.muted`.
- Menu surface uses `color.surface.default`.
- Menu border uses `color.border.subtle`.
- Menu shadow uses `shadow.md`.
- Active option uses `color.surface.selected`.
- Selected option should include an icon or checkmark, not color alone.

### 11.4 Card

Purpose: group related content.

Variants:

- `default`
- `interactive`
- `selected`
- `elevated`

Base styling:

- Background: `color.surface.default`
- Border: `color.border.subtle`
- Radius: `radius.medium` or `radius.large`
- Padding: `space.large` or `space.xlarge`
- Shadow: none or `shadow.xs`

Interactive card:

- Hover border: `color.border.default`
- Hover shadow: `shadow.sm`
- Focus ring if clickable

Selected card:

- Border: `color.border.selected`
- Background: `color.surface.selected`

Card rules:

- Do not make a card clickable if it contains multiple conflicting actions.
- Keep card hierarchy simple: title, supporting text, metadata, actions.
- Avoid heavy shadows for default cards.

### 11.5 Modal / Dialog

Purpose: focused decision or task.

Base styling:

- Surface: `color.surface.default`
- Radius: `radius.large`
- Shadow: `shadow.xl`
- Width: content-dependent, usually 480–720px max
- Padding: `space.xxlarge`
- Overlay: black at low opacity or neutral overlay token when added

Structure:

1. Title
2. Description or body
3. Optional content/form
4. Footer actions

Rules:

- Include close control when dismissal is allowed.
- Trap focus while open.
- Escape should close unless action is destructive or blocking.
- Use one primary action in footer.
- Destructive actions should be visually separated or require confirmation.

### 11.6 Badge / Status Pill

Purpose: compact status, metadata, or category.

Base styling:

- Radius: `radius.full`
- Padding: `space.xsmall` vertical, `space.small` horizontal
- Type: `Caption`
- Gap: `space.xsmall`

Variants:

- Neutral: background `urban/25`, text `urban/700`
- Brand: background `voit/25`, text `voit/700`
- Info: background `voit/25`, text `voit/700`
- Success/warning/danger: use temporary state fallback tokens until official ramps exist

Rules:

- Keep badge text short.
- Do not use badges as buttons unless explicitly interactive and keyboard accessible.

### 11.7 Table

Purpose: dense comparison or record management.

Base styling:

- Header background: `color.surface.subtle`
- Header text: `type.caption` + `color.text.secondary`
- Cell text: `type.body.small`
- Border: `color.border.subtle`
- Row hover: `color.surface.subtle`
- Selected row: `color.surface.selected`

Rules:

- Use sentence case headers.
- Align numbers right when comparing quantities.
- Keep actions at the end of rows.
- Use truncation with title/tooltip only when necessary.

### 11.8 Navigation

Rules:

- Active item uses `color.surface.selected` and `color.text.brand`.
- Inactive item uses `color.text.secondary`.
- Hover item uses `color.surface.subtle`.
- Navigation icons should be consistent size, usually 18–20px.
- Do not rely on blue text alone for active state; include background, indicator, or weight when available.

### 11.9 Empty State

Structure:

1. Optional icon or simple illustration
2. Clear title
3. Short explanation
4. Primary action if recoverable
5. Secondary action only if truly useful

Rules:

- Use `Title/3` or `Title/2` for empty state title.
- Use `Body/Medium` or `Body/Small` for explanation.
- Keep copy specific to the missing content.

### 11.10 Loading State

Rules:

- Use skeletons for content regions.
- Use spinner only for short, indeterminate actions.
- Preserve layout dimensions to reduce layout shift.
- Loading text should use `color.text.secondary`.
- Do not block the whole page unless the page cannot function.

### 11.11 Alert / Callout

Purpose: communicate important system or contextual messages.

Structure:

1. Icon
2. Title optional
3. Message
4. Action optional

Variants:

- Info: use official VOIT blue tokens.
- Success/warning/danger: use temporary fallback state tokens until official ramps exist.

Rules:

- Use alerts sparingly.
- Keep messages actionable.
- Do not use alerts as decorative panels.

---

## 12. Accessibility Requirements

Agents must enforce these unless explicitly told otherwise:

- Use semantic HTML first.
- Provide labels for all form controls.
- Provide `aria-label` for icon-only buttons.
- Ensure visible focus states for all interactive elements.
- Do not remove browser focus outlines unless replacing them with an equally visible tokenized focus state.
- Do not use color alone to communicate status.
- Ensure text/background contrast is acceptable for normal UI text.
- Respect reduced-motion preferences.
- Dialogs must manage focus.
- Menus/dropdowns must support keyboard navigation.

---

## 13. Implementation Guidance

### 13.1 CSS Variables

Use this as the preferred token layer for web implementation.

```css
:root {
  /* Primitive: base */
  --voit-color-white: #ffffff;
  --voit-color-black: #000000;

  /* Primitive: urban */
  --voit-color-urban-25: #f0f1f3;
  --voit-color-urban-50: #e0e2e7;
  --voit-color-urban-100: #c2c6ce;
  --voit-color-urban-200: #a3a9b6;
  --voit-color-urban-300: #858d9d;
  --voit-color-urban-400: #757e91;
  --voit-color-urban-500: #667085;
  --voit-color-urban-600: #5c6578;
  --voit-color-urban-700: #525a6a;
  --voit-color-urban-800: #3d4350;
  --voit-color-urban-900: #292d35;
  --voit-color-urban-950: #14161b;

  /* Primitive: voit */
  --voit-color-blue-25: #e5edff;
  --voit-color-blue-50: #ccdbff;
  --voit-color-blue-100: #99b7ff;
  --voit-color-blue-200: #6694ff;
  --voit-color-blue-300: #3370ff;
  --voit-color-blue-400: #1a5eff;
  --voit-color-blue-500: #004cff;
  --voit-color-blue-600: #0044e5;
  --voit-color-blue-700: #003dcc;
  --voit-color-blue-800: #002e99;
  --voit-color-blue-900: #001e66;
  --voit-color-blue-950: #000f33;

  /* Primitive: stormy */
  --voit-color-stormy-25: #edeff6;
  --voit-color-stormy-50: #dcdeed;
  --voit-color-stormy-100: #b8bddb;
  --voit-color-stormy-200: #959dca;
  --voit-color-stormy-300: #717cb8;
  --voit-color-stormy-400: #606baf;
  --voit-color-stormy-500: #4e5ba6;
  --voit-color-stormy-600: #465295;
  --voit-color-stormy-700: #3e4985;
  --voit-color-stormy-800: #2f3764;
  --voit-color-stormy-900: #1f2442;
  --voit-color-stormy-950: #101221;

  /* Semantic: background */
  --color-background-default: var(--voit-color-white);
  --color-background-subtle: var(--voit-color-urban-25);
  --color-background-muted: var(--voit-color-urban-50);

  /* Semantic: surface */
  --color-surface-default: var(--voit-color-white);
  --color-surface-subtle: var(--voit-color-urban-25);
  --color-surface-selected: var(--voit-color-blue-25);
  --color-surface-brand-subtle: var(--voit-color-blue-50);

  /* Semantic: text */
  --color-text-default: var(--voit-color-urban-950);
  --color-text-strong: var(--voit-color-urban-900);
  --color-text-secondary: var(--voit-color-urban-700);
  --color-text-muted: var(--voit-color-urban-500);
  --color-text-disabled: var(--voit-color-urban-300);
  --color-text-inverse: var(--voit-color-white);
  --color-text-brand: var(--voit-color-blue-600);

  /* Semantic: border */
  --color-border-subtle: var(--voit-color-urban-50);
  --color-border-default: var(--voit-color-urban-100);
  --color-border-strong: var(--voit-color-urban-300);
  --color-border-focus: var(--voit-color-blue-500);
  --color-border-selected: var(--voit-color-blue-500);
  --color-border-disabled: var(--voit-color-urban-50);

  /* Semantic: action */
  --color-action-primary-background: var(--voit-color-blue-500);
  --color-action-primary-hover: var(--voit-color-blue-600);
  --color-action-primary-pressed: var(--voit-color-blue-700);
  --color-action-primary-foreground: var(--voit-color-white);
  --color-action-secondary-background: var(--voit-color-white);
  --color-action-secondary-hover: var(--voit-color-urban-25);
  --color-action-secondary-foreground: var(--voit-color-urban-950);
  --color-action-tertiary-foreground: var(--voit-color-blue-600);
  --color-action-disabled-background: var(--voit-color-urban-50);
  --color-action-disabled-foreground: var(--voit-color-urban-300);

  /* Temporary semantic state fallbacks */
  --color-state-info-background: var(--voit-color-blue-25);
  --color-state-info-foreground: var(--voit-color-blue-700);
  --color-state-success-background: #ecfdf3;
  --color-state-success-foreground: #027a48;
  --color-state-warning-background: #fffaeb;
  --color-state-warning-foreground: #b54708;
  --color-state-danger-background: #fef3f2;
  --color-state-danger-foreground: #b42318;

  /* Type */
  --font-family-default: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --type-body-default-size: 16px;
  --type-body-default-line-height: 21px;
  --type-body-small-size: 14px;
  --type-body-small-line-height: 18px;
  --type-caption-size: 12px;
  --type-caption-line-height: 16px;

  /* Spacing */
  --space-none: 0px;
  --space-xsmall: 4px;
  --space-small: 8px;
  --space-medium: 12px;
  --space-large: 16px;
  --space-xlarge: 20px;
  --space-xxlarge: 24px;
  --space-huge: 32px;
  --space-massive: 40px;
  --space-gigantic: 48px;
  --space-vast: 64px;

  /* Radius */
  --radius-none: 0px;
  --radius-xsmall: 4px;
  --radius-small: 8px;
  --radius-medium: 12px;
  --radius-large: 16px;
  --radius-xlarge: 20px;
  --radius-xxlarge: 24px;
  --radius-full: 9999px;

  /* Motion */
  --motion-duration-fast: 120ms;
  --motion-duration-base: 180ms;
  --motion-duration-slow: 240ms;
  --motion-easing-standard: cubic-bezier(0.2, 0, 0, 1);
}
```

### 13.2 Tailwind Mapping Guidance

If using Tailwind, map VOIT tokens into the Tailwind theme rather than using default Tailwind colors directly.

Preferred:

```ts
// tailwind.config.ts excerpt
export default {
  theme: {
    extend: {
      colors: {
        background: {
          DEFAULT: "var(--color-background-default)",
          subtle: "var(--color-background-subtle)",
        },
        surface: {
          DEFAULT: "var(--color-surface-default)",
          subtle: "var(--color-surface-subtle)",
          selected: "var(--color-surface-selected)",
        },
        text: {
          DEFAULT: "var(--color-text-default)",
          secondary: "var(--color-text-secondary)",
          muted: "var(--color-text-muted)",
          inverse: "var(--color-text-inverse)",
          brand: "var(--color-text-brand)",
        },
        action: {
          primary: "var(--color-action-primary-background)",
          "primary-hover": "var(--color-action-primary-hover)",
        },
        border: {
          subtle: "var(--color-border-subtle)",
          DEFAULT: "var(--color-border-default)",
          focus: "var(--color-border-focus)",
        },
      },
      borderRadius: {
        sm: "var(--radius-small)",
        md: "var(--radius-medium)",
        lg: "var(--radius-large)",
        full: "var(--radius-full)",
      },
      spacing: {
        xs: "var(--space-xsmall)",
        sm: "var(--space-small)",
        md: "var(--space-medium)",
        lg: "var(--space-large)",
        xl: "var(--space-xlarge)",
        "2xl": "var(--space-xxlarge)",
      },
      fontFamily: {
        sans: ["Inter", "ui-sans-serif", "system-ui"],
      },
    },
  },
};
```

Avoid:

```tsx
// Avoid Tailwind defaults that bypass VOIT tokens
<div className="bg-slate-50 text-gray-900 border-gray-200 rounded-xl" />
```

---

## 14. Agent Review Checklist

Before completing a UI task, the agent must check:

- [ ] Are all colors from semantic or primitive VOIT tokens?
- [ ] Are typography choices from the VOIT type scale?
- [ ] Are spacing and radius values tokenized?
- [ ] Are hover, focus, pressed, disabled, loading, and error states handled where relevant?
- [ ] Is the layout responsive at mobile, tablet, and desktop sizes?
- [ ] Are interactive elements keyboard accessible?
- [ ] Are labels, aria labels, and semantic elements correct?
- [ ] Is there only one primary action per decision area?
- [ ] Are temporary fallback tokens marked with `TODO(design-system)`?
- [ ] Did the implementation avoid one-off visual styling?

---

## 15. Common Anti-Patterns

Avoid these:

- Arbitrary default framework colors.
- Raw hex values in components.
- Multiple blue shades used without semantic reason.
- Multiple shadow strengths on one screen.
- Large display typography in dense product UI.
- Centered layouts for complex workflows.
- Unlabeled icon buttons.
- Disabled states that only reduce opacity without preserving contrast.
- Error states communicated only by red border.
- Fixed-width layouts that break on mobile.
- Decorative motion that slows task completion.

---

## 16. Suggested Repo Placement

Use this file as:

```txt
/design.md
```

or:

```txt
/docs/design.md
```

Then reference it from agent instruction files.

### AGENTS.md Snippet for Codex

```md
## Design System

Before generating or editing UI, read `docs/design.md`.
Use VOIT semantic tokens first. Do not invent colors, spacing, type, shadows, or radii.
If a component is missing, synthesize it from the component specs in `docs/design.md` and leave `TODO(design-system)` where the spec is incomplete.
All UI must include responsive behavior, accessible semantics, visible focus states, and relevant interaction states.
```

### CLAUDE.md Snippet for Claude Code

```md
## Design System

Read `docs/design.md` before UI work.
Treat it as the source of truth for VOIT visual decisions.
Use semantic tokens before primitive tokens.
Do not use arbitrary Tailwind/default framework colors.
When design guidance is missing, choose the nearest pattern from `docs/design.md`, implement conservatively, and add `TODO(design-system)`.
```

---

## 17. Future Design-System Work

The source extraction is missing several pieces that should be added later:

1. Official component sets from Figma.
2. Exact underlying spacing scale values.
3. Official semantic tokens from the Theme collection.
4. Success, warning, danger, and info color ramps.
5. Motion tokens.
6. Dark mode tokens if applicable.
7. Data visualization tokens if VOIT includes charts.
8. Iconography rules.
9. Illustration rules.
10. Content and voice guidelines.

Until those are added, this file defines conservative defaults for agent implementation.
