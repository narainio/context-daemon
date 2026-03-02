# Context Daemon — Pipeline Overview

## The Pipeline

```
Research → Strategy → Gauntlet → Design → PRD → Build → Ship
   ↑           ↑          ↑         ↑       ↑      ↑       ↑
   Diverge →   Diverge →  Stress    Diverge→ Synth→ Execute→ Launch
   Converge    Converge   Test      Converge        +verify  +feedback
```

Seven stages. Each a self-contained exercise. Context accumulates across stages through file artifacts. Bad ideas get killed early. Good ideas ship with full context.

## Stage Map

| # | Stage | Mode | Purpose | Output | Kill point? |
|---|-------|------|---------|--------|-------------|
| 1 | **Research** | Diverge → Converge | Explore the problem space | `research-findings.md` | No (rare) |
| 2 | **Strategy** | Diverge → Converge | Commit to why, who, what, how, when | `wwwhw.md` | **Yes** |
| 3 | **Gauntlet** | Stress test | Adversarial challenge to the thesis | `gauntlet-state.md` | **Yes** |
| 4 | **Design** | Diverge → Converge | Establish visual and structural identity | `design-system.md` | No |
| 5 | **PRD** | Converge (synthesis) | Assemble full context into buildable spec | `prd.md` | No |
| 6 | **Build** | Execute | Hand off to coding agent with full context | Built artifact | No |
| 7 | **Ship** | Launch | Deploy, document, collect feedback | `ship-log.md` | No |

## How Stages Connect

Each stage reads prior stage outputs and builds on them. Nothing is lost.

```
research-findings.md
    ↓ (grounds strategy in evidence)
wwwhw.md
    ↓ (thesis to stress-test)
gauntlet-state.md
    ↓ (constraints and risks to design within)
design-system.md
    ↓ (visual constraints for the spec)
prd.md
    ↓ (execution spec for the agent)
[built artifact]
    ↓ (what shipped)
ship-log.md
```

## The Rhythm

The pipeline follows the Double Diamond pattern fractally:

**Macro level:** Stages 1-3 are the problem space (understand and validate). Stages 4-7 are the solution space (design, specify, build, ship).

**Micro level:** Each stage has its own diverge/converge rhythm. Open the aperture, explore broadly, then close it and commit.

## Kill Points

Two explicit moments where the pipeline checks: should we continue?

1. **After Strategy** — If you can't articulate why this problem matters, who it's for, and how you'll know it worked, stop here.
2. **After Gauntlet** — If the stress test reveals fatal flaws — a load-bearing assumption is refuted, the competitive space is occupied, or the build exceeds appetite by 3x+ — stop here.

Kills are a feature. Each kill represents weeks of wasted build time saved.

## Gauntlet Calibration

The Gauntlet auto-calibrates based on project stakes:

- **Major bet** → Full Gauntlet (5 phases, thorough stress test)
- **Incremental feature** → Lightweight Gauntlet (focused assumptions exercise)
- **Skip** → Proceed directly to Design (logged in manifest)

## Back-tracking

The pipeline supports going backwards when you learn something that invalidates earlier work:

- Design → Strategy (product concept needs rethinking)
- PRD → Design (spec reveals design gaps)
- Build → PRD (implementation reveals missing requirements)
- Gauntlet → Research (stress test reveals evidence gaps)

## Tracking

- **Project manifest** (`project-manifest.md`) — Per-project stage log, revision cycles, retrospective
- **Project registry** (`project-registry.md`) — Cross-project status, ship rate, kill rate
