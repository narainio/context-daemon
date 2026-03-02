# Design

## Where you are

```
Research → Strategy → Gauntlet → >> Design → PRD → Build → Ship
```

Stage 4 of 7. You've validated your thesis (or chosen to proceed). Now you establish the visual and structural identity before any code is written.

## Required inputs

Read these files before starting:

- `wwwhw.md` — Extract: product personality, target user behaviors, solution overview. The design must express the strategic intent.
- `research-findings.md` — Extract: domain context. What does the user's world look like? What are they used to?
- `gauntlet-state.md` (if exists) — Extract: risks, constraints, refined thesis. Design within known constraints. Don't optimize for things the gauntlet flagged as uncertain.

## What this stage does

Design prevents "Faster Slop" — technically functional output that violates design intent. The goal is to produce a design system detailed enough that an AI coding agent at the Build stage can implement a UI that conforms to it without additional design input.

This isn't about pixel-perfect mockups. It's about establishing concrete design tokens — specific hex colors, specific font sizes, specific spacing values — that constrain the agent's output. Without this, agents will generate visually plausible but inconsistent interfaces.

## Phase 1: Diverge

Open the aperture. Explore before committing.

**Identity exploration:**

Start from the strategy. Your WWWHW describes what the product is, who it's for, and why it matters. Translate that into personality:

- If this product were a person, how would you describe them? (3-5 brand keywords)
- What feeling should the user have when using it? (Calm? Energized? Focused? Playful?)
- What should it NOT feel like?

**Reference gathering:**

Look for visual inspiration:
- Products your target users already use and like
- Competitor aesthetics — what do they get right? Wrong?
- Adjacent domains — what can you borrow?
- Mood and feeling, not just UI patterns

**Direction generation:**

Develop 2-3 distinct visual directions. Each should have:
- A name that captures the personality (e.g., "Clean Machine," "Warm Studio," "Bold Grid")
- 3-5 brand keywords
- A rough color palette concept
- A typography direction
- A feeling statement: "This direction says..."

**Typography and color exploration:**

For each direction, explore:
- Type pairings: What fonts express this personality? (System fonts are fine. Personality comes from the pairing and scale, not the font itself.)
- Color palettes: What's the primary surface color? The text color? The accent? What's the emotional register?

## Phase 2: Converge

Commit to one direction. Then define it with precision.

**Direction selection:**

Choose one direction and articulate why. The rationale should connect back to the strategy — this direction best expresses what the product is, for whom, and why.

**Token definition:**

Define specific, named values. These are the hard constraints the agent will reference at Build time.

*Colors:*
- Primary surface / canvas (light mode hex)
- Primary text / ink (light mode hex)
- Secondary text (hex)
- Tertiary / borders (hex)
- Accent / interactive (hex)
- Accent hover state (hex)
- Success state (hex)
- Error state (hex)
- Warning state (hex)
- Dark mode variants for all of the above

*Typography:*
- Font family for UI
- Font family for content (if different)
- Font family for code (if applicable)
- Type scale: heading sizes (h1, h2, h3), body, small/caption, code
- Font weights used
- Line heights for each scale level

*Spacing:*
- Base unit (e.g., 4px or 8px)
- Spacing scale: xs, sm, md, lg, xl, 2xl, 3xl with specific px values
- Border radius values (interactive elements vs. structural containers)
- Shadow values (elevation levels — e.g., subtle, medium, prominent — with specific CSS box-shadow values)

**Component inventory:**

List the UI components the product needs. For each component, note:
- What it does
- Which design tokens it uses
- Any specific interaction behavior

Keep this focused — only components you actually need for MVP.

**Motion and interaction principles:**

Define how things move and respond:
- Default transition duration
- Easing curves
- Principles (e.g., "snap, don't slide" / "acknowledge immediately")

**Responsive considerations:**

- Breakpoints (mobile, tablet, desktop)
- Key adaptations at each breakpoint
- Minimum touch targets for interactive elements

**Dark mode strategy:**

- Automatic (OS preference) or manual toggle?
- Strict inversion or selective redesign?
- Dark mode token overrides

**Production notes:**

Implementation guidance for the coding agent:
- Font loading strategy
- CSS approach (custom properties, utility classes, etc.)
- Any gotchas from the design exploration

## Output

Produce `design-system.md` in the project folder. Use the template at `templates/design-system.md`.

The document must be detailed enough that an AI coding agent can implement a UI that conforms to the system without additional design input. Every visual decision should be a specific value, not a vague direction.

## Gate

**Proceed to PRD** if the design system is complete: all token categories defined, component inventory drafted, responsive strategy documented.

**Loop back to Strategy** if design exploration reveals the product concept needs fundamental rethinking — the visual direction doesn't fit the strategic intent, or exploration uncovers that the "what" needs to change.

**Before moving on:** Update `project-manifest.md`:
- Set Design status to "complete"
- Set Completed date to today
- Set Outcome to your gate decision
