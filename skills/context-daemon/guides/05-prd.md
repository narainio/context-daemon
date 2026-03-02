# PRD

## Where you are

```
Research → Strategy → Gauntlet → Design → >> PRD → Build → Ship
```

Stage 5 of 7. You've explored the problem, committed to a strategy, stress-tested it, and defined the visual identity. Now you assemble everything into a buildable specification.

## Required inputs

Read ALL prior stage outputs:

- `wwwhw.md` — Extract: problem statement, success metrics, appetite, scope, target user, rollout plan. The WWWHW is authoritative for "why" and "who."
- `research-findings.md` — Extract: key findings, evidence quality, competitive landscape. Grounds the PRD in validated evidence.
- `gauntlet-state.md` (if exists) — Extract: assumption statuses, risk flags, refined thesis. Populates the risks section and flags open questions.
- `design-system.md` — Extract: all tokens, component inventory, production notes, responsive strategy. Authoritative for all visual/UI decisions.

**Conflict resolution:** If earlier documents conflict with later ones (e.g., the WWWHW says one thing but the gauntlet refined it), the later document is authoritative. The pipeline is sequential — later stages refine earlier ones.

## What this stage does

The PRD is where the full context graph gets assembled into an execution spec. It serves two audiences simultaneously:

1. **You** — writing forces synthesis. Gaps in reasoning that survived conversation die in a document.
2. **The coding agent** — the PRD is the primary execution spec at Build time. Ambiguity that a human would resolve through conversation will cause an agent to hallucinate.

This stage is primarily convergent. The upstream stages handled the exploration. Here you synthesize and specify.

## The Process

Work through each section in order. For each, I'll tell you what to pull from which prior stage output.

### 1. Problem Statement

Pull from: `wwwhw.md` (WHY section), `research-findings.md` (key findings)

State the problem specifically. Include evidence. This is not the place for vague motivation — it's the foundation the entire spec rests on.

### 2. Success Metrics

Pull from: `wwwhw.md` (HOW section)

- Primary metric (North Star)
- Secondary metrics
- Guardrail metrics (what you're not willing to sacrifice)
- How you'll measure each

### 3. Target User

Pull from: `wwwhw.md` (WHO section)

Behavioral definition. Not demographics — behaviors, motivations, pain points, and current workarounds.

### 4. Scope

Pull from: `wwwhw.md` (WHAT section)

- **In scope:** What you're building, specifically
- **Out of scope:** What you're explicitly NOT building, and why
- **Future considerations:** What might come later

The appetite from the WWWHW constrains scope. Treat time as fixed, scope as variable.

### 5. Solution Overview

Pull from: `wwwhw.md` (WHAT section), `design-system.md` (component inventory)

Describe what you're building at a level specific enough to define boundaries. Reference the design system for visual constraints.

### 6. User Scenarios

Generate from your understanding of the target user and solution:

- **Happy path:** Everything works. Walk through the primary user flow end-to-end.
- **Error states:** What happens when things go wrong?
- **Edge cases:** Unusual but valid situations the system must handle.

These scenarios will become acceptance criteria. If you don't define them here, the agent will invent them at Build time.

### 7. Architecture & Technical Considerations

Pull from: `gauntlet-state.md` (technical feasibility, if full gauntlet was run)

- Technical approach and constraints
- Dependencies (internal and external)
- Platform considerations

Don't dictate implementation — define constraints. "The system must respond within 200ms" is a requirement. "Use a Redis cache" is implementation.

### 8. Design Constraints

Pull from: `design-system.md` (all sections)

Reference the design system document directly. The agent at Build time will read both the PRD and the design system. The PRD should note key design constraints but doesn't need to duplicate the full design system.

Include:
- File reference to design-system.md
- Key constraints the agent must respect
- Any design decisions that affect requirements

### 9. Requirements

Synthesize from all sections above. Use MoSCoW prioritization:

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| R01 | [Requirement] | Must | [Binary pass/fail criteria] |
| R02 | [Requirement] | Should | [Binary pass/fail criteria] |
| R03 | [Requirement] | Could | [Binary pass/fail criteria] |

Every "Must" requirement needs testable acceptance criteria. The agent needs to know what "done" looks like.

### 10. Risks & Mitigations

Pull from: `gauntlet-state.md` (assumption statuses, risks), your own analysis

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk] | High/Med/Low | High/Med/Low | [Plan] |

Flag uncertain assumptions from the gauntlet as open questions.

### 11. Timeline & Milestones

Pull from: `wwwhw.md` (WHEN section)

- Target ship date
- Key milestones
- Build order if applicable

### 12. Launch Plan

Pull from: `wwwhw.md` (WHEN section — rollout plan)

- Rollout strategy
- Success criteria for expansion
- Rollback plan

## Output

Produce `prd.md` in the project folder. Use the template at `templates/prd.md`.

The document must be:
- **Complete:** All sections filled, no TBDs on Must requirements
- **Consistent:** No internal contradictions, aligns with prior stage outputs
- **Precise:** Binary acceptance criteria, specific constraints, no ambiguity for the coding agent
- **Referential:** Points to design-system.md for visual constraints rather than duplicating

## Gate

**Proceed to Build** if the PRD is complete, internally consistent, and all "Must" requirements have testable acceptance criteria.

**Loop back to Design** if spec writing reveals design system gaps — missing components, undefined tokens, responsive edge cases not covered.

**Loop back to Strategy** if requirements conflict with strategic intent — if what you're specifying doesn't match what the WWWHW describes.

**Before moving on:** Update `project-manifest.md`:
- Set PRD status to "complete"
- Set Completed date to today
- Set Outcome to your gate decision
