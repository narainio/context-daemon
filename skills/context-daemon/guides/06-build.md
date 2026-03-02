# Build

## Where you are

```
Research → Strategy → Gauntlet → Design → PRD → >> Build → Ship
```

Stage 6 of 7. You have a complete spec and a design system. Now you execute.

## Required inputs

Read these files:

- `prd.md` (primary) — Extract: requirements table, acceptance criteria, user scenarios, scope, architecture. This is the execution spec.
- `design-system.md` (primary) — Extract: all token values, component rules, responsive breakpoints, production notes. Authoritative for all visual implementation.
- `wwwhw.md` (reference) — Extract: strategic intent, target user, success metrics. The agent should understand WHY it's building what it's building.
- `gauntlet-state.md` (reference, if exists) — Extract: known risks, constraints, uncertain assumptions. Avoid over-investing in areas flagged as uncertain.
- `research-findings.md` (reference) — Extract: domain context, competitive landscape. Useful for understanding the broader space.

## What this stage does

The Build guide doesn't write code. It structures the handoff so the coding agent has everything it needs to execute well on the first pass.

The gap this stage fills: most builders dump a vague description into their coding agent and then spend hours correcting the output. The pipeline has accumulated rich context across five stages. This guide assembles that context into a structured handoff that minimizes revision cycles.

## The Process

### Step 1: Assemble the Context Package

Before handing off to the coding agent, assemble this structured context:

**Strategic Intent** (from wwwhw.md):
- What is this product and why does it exist? (1-2 sentences)
- Who is the target user? (behavioral definition)
- What does success look like? (North Star metric)

**Design Constraints** (from design-system.md):
- Reference to design-system.md for full token definitions
- Key constraints the agent must respect (list the non-obvious ones)
- Component inventory with design token assignments

**Specification** (from prd.md):
- Requirements table with priorities and acceptance criteria
- User scenarios (happy path, error states, edge cases)
- Scope boundaries (what to build, what NOT to build)
- Technical constraints

**Known Risks** (from gauntlet-state.md, if exists):
- Uncertain assumptions to be aware of
- Technical risks identified during feasibility assessment
- Areas where the agent should be conservative

### Step 2: Define Build Order

Based on the requirements table, define the implementation sequence:

1. **Scaffold first:** Project structure, dependencies, configuration, build tooling
2. **Must requirements next:** Core functionality in priority order
3. **Should requirements after:** Important but not blocking ship
4. **Could requirements if time allows:** Nice-to-haves within appetite

### Step 3: Handoff to the Coding Agent

When you're ready to hand off to the coding agent, provide:

1. The context package from Step 1
2. The build order from Step 2
3. Explicit instruction to reference `design-system.md` for all visual implementation — use specific token names, not arbitrary values
4. Explicit instruction to verify against acceptance criteria from `prd.md` after implementation

### Step 4: Track Revision Cycles

As the agent works, track what needs correction:

- What was wrong in the first pass?
- Was it a context problem (the agent didn't have the information) or a specification problem (the PRD was ambiguous)?
- How many rounds of revision were needed?

This data is valuable — it tells you whether the upstream stages are doing their job.

### Step 5: Verify Against Acceptance Criteria

Before declaring Build complete, walk through every "Must" requirement in `prd.md`:

- Does the implementation meet the acceptance criteria? (Binary: yes or no)
- For each "Should" requirement: is it implemented?
- For each scenario: does the system handle it as specified?

If acceptance criteria fail, determine whether the issue is implementation (fix the code) or specification (loop back to PRD to clarify).

## Output

The built artifact — code, application, whatever the product is.

Additionally, update `project-manifest.md` with:
- Revision cycle count and descriptions in the "Revision Cycles" section
- What corrections were needed and why

## Gate

**Proceed to Ship** when all "Must" acceptance criteria pass. "Should" requirements should be implemented but aren't blocking. "Could" requirements are explicitly okay to defer.

**Loop back to PRD** if requirements are ambiguous or incomplete — if the acceptance criteria can't be evaluated because the spec isn't clear enough.

**Before moving on:** Update `project-manifest.md`:
- Set Build status to "complete"
- Set Completed date to today
- Set Outcome to "proceed"
- Populate the "Revision Cycles" section with count and descriptions
