# [Project Name] — Design System

**Version:** 1.0
**Date:** [Date]
**Stage:** Design (4/7)

**Philosophy:** [1-2 sentences: What is the design philosophy? What does the product feel like?]

---

## 1. Identity

**Brand keywords:** [3-5 keywords that define the product's personality]

**Design direction:** [Name of the chosen direction]

**Rationale:** [Why this direction? How does it connect to the strategy?]

---

## 2. Color Palette

### Surface / Canvas

| Token | Light Mode | Dark Mode | Usage |
|-------|-----------|-----------|-------|
| `canvas` | [hex] | [hex] | Primary background |
| `canvas-raised` | [hex] | [hex] | Cards, elevated surfaces |

### Text / Ink

| Token | Light Mode | Dark Mode | Usage |
|-------|-----------|-----------|-------|
| `ink-primary` | [hex] | [hex] | Primary text, headings |
| `ink-secondary` | [hex] | [hex] | Labels, captions, metadata |
| `ink-tertiary` | [hex] | [hex] | Borders, dividers, disabled text |

### Signal / Interactive

| Token | Light Mode | Dark Mode | Usage |
|-------|-----------|-----------|-------|
| `accent` | [hex] | [hex] | Interactive elements, links, primary buttons |
| `accent-hover` | [hex] | [hex] | Hover state for interactive elements |
| `accent-subtle` | [hex] | [hex] | Selected states, active backgrounds |
| `success` | [hex] | [hex] | Confirmation, success states |
| `error` | [hex] | [hex] | Destructive actions, error states |
| `warning` | [hex] | [hex] | Caution states |

### Usage Rules

- [Rule 1: e.g., "No gradients. Flat fills only."]
- [Rule 2: e.g., "Accent color is interactive — if it's accented, it must be clickable."]
- [Rule 3]

---

## 3. Typography

### Font Stack

| Layer | Font | Usage |
|-------|------|-------|
| UI | [Font name] | Application interface, buttons, labels |
| Content | [Font name] | Long-form content, headings (if different from UI) |
| Code | [Font name] | Code blocks, inline code, technical content |

### Type Scale

| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| H1 | [px] | [weight] | [ratio] |
| H2 | [px] | [weight] | [ratio] |
| H3 | [px] | [weight] | [ratio] |
| Body | [px] | [weight] | [ratio] |
| Small / Caption | [px] | [weight] | [ratio] |
| Code | [px] | [weight] | [ratio] |

---

## 4. Spacing & Layout

**Base unit:** [e.g., 8px]

| Token | Value | Usage |
|-------|-------|-------|
| `space-xs` | [px] | [usage] |
| `space-sm` | [px] | [usage] |
| `space-md` | [px] | [usage] |
| `space-lg` | [px] | [usage] |
| `space-xl` | [px] | [usage] |
| `space-2xl` | [px] | [usage] |

**Border radius:**
- Interactive elements: [px]
- Structural containers: [px]

**Shadows:**

| Token | Value | Usage |
|-------|-------|-------|
| `shadow-subtle` | [box-shadow value] | [usage] |
| `shadow-medium` | [box-shadow value] | [usage] |
| `shadow-prominent` | [box-shadow value] | [usage] |

---

## 5. Components

| Component | Description | Key Tokens | Interaction |
|-----------|-------------|------------|-------------|
| [Component 1] | [What it does] | [Which tokens] | [Behavior] |
| [Component 2] | [What it does] | [Which tokens] | [Behavior] |
| [Component 3] | [What it does] | [Which tokens] | [Behavior] |

---

## 6. Motion & Interaction

**Default duration:** [e.g., 150ms for micro, 250ms for layout]

**Easing:** [e.g., ease-out for entrances, ease-in for exits]

**Principles:**
- [Principle 1]
- [Principle 2]
- [Principle 3]

---

## 7. Responsive

| Breakpoint | Width | Notes |
|------------|-------|-------|
| Mobile | [range] | [key adaptations] |
| Tablet | [range] | [key adaptations] |
| Desktop | [range] | [key adaptations] |

**Minimum touch target:** [e.g., 44px]

---

## 8. Dark Mode

**Strategy:** [Automatic (OS preference) / Manual toggle / Both]

**Approach:** [Strict inversion / Selective redesign]

[Dark mode token overrides are included in the color palette table above]

---

## 9. Production Notes

[Implementation guidance for the coding agent]

- [Note 1: e.g., font loading strategy]
- [Note 2: e.g., CSS approach]
- [Note 3: e.g., gotchas from exploration]

---

*Produced by [Context Daemon](https://contextdaemon.com/) — Design stage*
