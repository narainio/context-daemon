# Strategy

## Where you are

```
Research → >> Strategy → Gauntlet → Design → PRD → Build → Ship
```

Stage 2 of 7. You've explored the problem space. Now you're making commitments: Why this problem? Who is it for? What are you building? How will you know it worked? When will you ship?

## Required inputs

Read `research-findings.md` before starting.

**What to extract:**
- Key findings and their evidence quality ratings — these ground your strategy in reality, not assumption
- Competitive landscape — what exists, what's missing, where's the white space
- Opportunity framing — the problem statement from research
- Open questions — unresolved gaps that your strategy must acknowledge

## What this stage does

Strategy forces clarity. The WWWHW framework asks five questions that most teams skip. If you can't answer all five clearly, you're not ready to build. That's not a judgment — it's a signal that you need more research or sharper thinking.

This stage is the first kill point. If the strategy doesn't hold together — if you can't articulate why this problem matters, who it's for, or how you'll know it worked — the honest move is to stop here. Killing an idea at Strategy costs you hours. Killing it after Build costs you weeks.

## Phase 1: Diverge

Explore multiple framings before committing to one.

**Problem framing:**
Your research surfaced findings. Now consider multiple ways to frame the problem:
- What's the broadest framing? (e.g., "knowledge management is broken")
- What's the narrowest? (e.g., "engineers waste 20 minutes per PR finding relevant context")
- Which framing is specific enough to act on but broad enough to matter?

**Target user exploration:**
Consider multiple possible users:
- Who has this problem most acutely? (Your beachhead)
- Who has it at the largest scale? (Your eventual market)
- Are these the same people? If not, who do you serve first?
- Define your user by behaviors, not demographics. What do they do? What do they struggle with? What workarounds have they built?

**Solution brainstorming:**
Without committing to one approach, consider:
- What are 2-3 fundamentally different ways to solve this problem?
- What's the simplest version that tests the riskiest assumption?
- What are you explicitly NOT building?

**Assumption surfacing:**
Be honest about what you believe vs. what you know:
- What must be TRUE for this to work? List 3-5 load-bearing assumptions.
- Which assumption, if wrong, would invalidate everything?
- What evidence do you have for each? (Reference research-findings.md)

## Phase 2: Converge

Commit to specific WWWHW answers. This is where you stop exploring and start deciding.

Work through each question in order. The order matters — each answer constrains the next.

### WHY

**Problem statement:** Describe the problem in specific, concrete terms. What is the pain? How often does it occur? What does it cost?

**Evidence:** What from your research validates this problem? Reference specific findings. Rate your overall confidence.

**Opportunity cost:** What else could you build with these resources? Why is this more important? Make the tradeoff explicit.

**Scout mindset check:** What evidence would convince you this problem isn't worth solving? Have you looked for it?

### WHO

**Target user:** Describe the specific segment. Focus on behaviors and context, not demographics.

**Why this segment:** Why are they the right starting point? What makes the pain acute for them?

**Key behaviors:** What are they trying to accomplish? What workarounds do they use?

### WHAT

**Solution overview:** What are you building? High level — not features, but the core proposition.

**Scope boundaries:** What's in scope for this version? What's explicitly out? Be ruthless.

**Appetite:** How much time and resources are you willing to invest? Treat time as fixed, scope as variable.

**Riskiest assumption:** Which of your load-bearing assumptions is most uncertain? How does your MVP test it?

### HOW

**Success metrics:** 1-3 metrics tied to user value. Not vanity metrics (downloads, signups) — outcome metrics (time saved, tasks completed, problems solved).

**North Star Metric:** If you could only track one metric, what would it be?

**First experiment:** What hypothesis are you testing with the first release? What result would validate or invalidate it?

### WHEN

**Target ship date:** Commit to a date. Use it as a forcing function for scope.

**Rollout plan:** Who gets it first? What triggers broader release?

**Key milestones:** What are the checkpoints between now and ship?

## Output

Produce `wwwhw.md` in the project folder. Use the template at `templates/wwwhw.md`.

This document is the strategic foundation. Everything downstream — Gauntlet, Design, PRD, Build — builds on it. Get it right, or get it wrong early enough to fix.

## Gate

**Proceed** if the WWWHW is complete and internally consistent. Every question has a clear answer. The answers don't contradict each other. The evidence from research supports the claims.

**Kill** if the problem doesn't survive articulation. If you can't answer "Why?" compellingly — if the problem is vague, the evidence is thin, and the opportunity cost argument doesn't hold — stop. This is the pipeline doing its job.

**Loop back to Research** if you discover evidence gaps while writing strategy. If answering "Who?" reveals you don't actually know your target user, go back and do the research.

**Before moving on:** Update `project-manifest.md`:
- Set Strategy status to "complete"
- Set Completed date to today
- Set Outcome to your gate decision
