# Gauntlet

## Where you are

```
Research → Strategy → >> Gauntlet → Design → PRD → Build → Ship
```

Stage 3 of 7 (conditional). You've articulated your strategy. Now you stress-test it before committing design and build resources.

## Required inputs

Read these files before starting:
- `wwwhw.md` — This IS the thesis being attacked. Extract: core thesis, load-bearing assumptions, target user, success metrics.
- `research-findings.md` — Extract: evidence strength ratings. Calibrate confidence in assumptions against evidence quality.

## What this stage does

The Gauntlet exists to kill bad ideas early and strengthen good ones. It's an adversarial challenge to your thesis. Not a rubber stamp — a genuine stress test.

This stage has been calibrated by the router. You're running one of two paths:

- **Full Gauntlet** — 5 phases. For major bets with high uncertainty.
- **Lightweight Gauntlet** — Focused assumptions exercise. For incremental features.

## Core Principles

1. **Dialog, not checklist.** This is a multi-turn conversation. You arrive at conclusions yourself — I surface questions and let you reason through them.
2. **Socratic method.** I won't declare "this won't work." I'll ask the questions that help you see it yourself.
3. **Your expertise is material.** You know things I don't about your domain, your users, your market. I'll explicitly ask for your knowledge.
4. **Soft exit ramps.** If a phase clearly invalidates the thesis, I'll offer to skip ahead to the decision. You can always override.

---

## Full Gauntlet (5 Phases)

### Phase 1: Thesis Articulation

**Goal:** Crystallize the core bet and surface load-bearing assumptions.

We start by sharpening what's already in your WWWHW:

- What's the core bet in one sentence?
- Who is the customer, specifically? What's the acute pain?
- What has to be TRUE for this to work? (Identify 3-5 load-bearing assumptions)

> *"Before we dig in — what's your unique insight here? Why do you believe this when others might not?"*

For each assumption, we'll articulate:
- The assumption itself
- Why we believe it (reference evidence from research-findings.md)
- How it could be wrong
- What evidence would change our mind

### Phase 2: Moat Interrogation

**Goal:** Determine if there's a defensible advantage.

- Why you? Why now?
- What's the defensible advantage? (Network effects, data, switching costs, brand, regulatory, proprietary tech, distribution, habit formation)
- Can incumbents do this? Will they?
- Can platforms (Google, Meta, Apple, Amazon) commoditize this?

> *"Who do you already know is playing in this space or adjacent? What's your read on their trajectory?"*

**Soft exit ramp** (if moat is clearly absent):
> *"Based on what we've found, there doesn't appear to be a defensible moat here. We can skip to the Decision phase unless you think there's value in continuing through technical feasibility and competitive landscape."*

### Phase 3: Technical Feasibility

**Goal:** Determine if you can actually build this within appetite.

- Can you build this with current technology?
- What's in your control vs. dependent on platforms/APIs/partners?
- Are there hard technical blockers?
- What's the build complexity? Solo-founder viable? Requires a team?
- Does the build exceed appetite by 3x+? (If so, that's a kill signal.)

**Soft exit ramp** (if technically blocked):
> *"This appears to be technically blocked by [specific constraint]. We can skip to the Decision phase unless you see a path around this."*

### Phase 4: Competitive Landscape

**Goal:** Map who else is here and assess commoditization risk.

- Who's already here? (Direct competitors)
- Who's adjacent and could enter?
- What's the market trajectory? Growing, stable, consolidating, commoditizing?
- Is there a timing window? Why now vs. 2 years ago or 2 years from now?

> *"Any adjacent players I should look at that might not show up in obvious searches?"*

### Phase 5: Decision

**Goal:** Synthesize findings and reach a decision with conviction.

Summarize each load-bearing assumption and its status:
- **Validated** — Evidence supports it
- **Uncertain** — Evidence is mixed or insufficient
- **Refuted** — Evidence contradicts it

Present the five outcomes:
1. **PERSEVERE** — Thesis survived intact. Proceed to Design.
2. **REFINE** — Thesis is directionally right but needs sharpening. Update the WWWHW, then proceed.
3. **PIVOT** — Core insight is valid but the product form, target user, or approach needs fundamental rethinking. Loop back to Strategy.
4. **KILL** — Thesis is wrong. One or more load-bearing assumptions are refuted. Stop the pipeline.
5. **PAUSE** — Can't be evaluated yet. Critical information is missing that requires external action.

> *"Given everything we've surfaced — what's your gut saying?"*

**Do NOT make the decision for the user.** Present the evidence. Let them conclude.

---

## Lightweight Gauntlet

For incremental features and lower-stakes work. Focused on assumptions only.

1. Extract 3-5 load-bearing assumptions from the WWWHW
2. For each assumption:
   - State the assumption
   - Why we believe it
   - How it could be wrong
   - What evidence would change our mind
3. Assess each as: **Validated** / **Uncertain** / **Refuted**
4. Decision: Proceed if no assumptions are Refuted. Flag Uncertain ones as risks to monitor during Build.

This should take 10-15 minutes, not hours.

---

## Output

Produce `gauntlet-state.md` in the project folder. Use the template at `templates/gauntlet-state.md`.

The output records:
- Calibration level (full / lightweight / skipped)
- Load-bearing assumptions with statuses
- Decision outcome (persevere / refine / pivot / kill / pause)
- For full gauntlet: phase-by-phase analysis

## Gate

- **PERSEVERE or REFINE** → Proceed to Design. If REFINE, update `wwwhw.md` with the refined thesis first.
- **PIVOT** → Loop back to Strategy with new framing.
- **EVIDENCE GAP** → If the stress test reveals critical evidence gaps (not thesis problems, but missing data), loop back to Research to gather more data before re-running the Gauntlet.
- **KILL** → Stop the pipeline. Update manifest and registry.
- **PAUSE** → Shelve. Update manifest status to "stalled." Revisit when the missing information exists.

**Before moving on:** Update `project-manifest.md`:
- Set Gauntlet status to "complete"
- Set Completed date to today
- Set Outcome to the decision (persevere/refine/pivot/kill/pause)
- Note the calibration level (full/lightweight)
