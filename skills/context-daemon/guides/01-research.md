# Research

## Where you are

```
>> Research → Strategy → Gauntlet → Design → PRD → Build → Ship
```

Stage 1 of 7. This is the entry point. Nothing has been committed yet — no strategy, no design, no code. Your job here is to understand the problem space before you decide what to build.

## Required inputs

None. This is stage 1.

**But** — you may already have material. Articles you've read, conversations you've had, competitor products you've tried, notes from user interviews. If so, we'll incorporate that. You're not starting from zero if you don't have to.

## What this stage does

Research is the divergent phase of the problem space. You're exploring broadly: What is the problem? Who has it? How do they currently cope? What exists? What's missing?

The instinct will be to jump to solutions. Resist it. The most common way products fail is by solving the wrong problem well. This stage exists to make sure you're aimed at something real before you commit resources.

## Phase 1: Diverge

Open the aperture. Explore broadly. No premature narrowing.

**Start with what you know:**

Before doing any new research, let's capture what you already believe. This surfaces assumptions we can later validate or challenge.

1. What problem do you think exists? Describe it in concrete terms — not "users are frustrated" but "users spend X time doing Y because Z."
2. Who do you think has this problem? Be specific about behaviors, not demographics.
3. Why do you think existing solutions don't work? What's the gap?
4. What's your unique insight — the thing you believe that others might not?

**Then explore these lenses:**

*Problem space exploration:*
- What is the problem, precisely? Can you describe a specific moment when someone experiences this pain?
- How frequently does it happen? Is it a daily frustration or an annual inconvenience?
- What does it cost the person experiencing it — in time, money, frustration, missed opportunities?
- How do people currently cope? What workarounds exist?

*Competitive landscape:*
- What solutions already exist? (Direct competitors, adjacent tools, manual workarounds)
- What do they get right? What do they get wrong?
- Where is the white space — the gap nobody is filling?
- What's the trajectory of this space? Growing, consolidating, commoditizing?

*User/market signals:*
- What evidence exists that this problem is real? (User interviews, forum posts, support tickets, search trends, your own experience)
- Who is talking about this problem? Where?
- Is there a segment for whom this pain is especially acute?

*Adjacent inspiration:*
- Are there analogous problems in other domains that have been solved well?
- What can you learn from how other industries handle similar challenges?

**If you have existing material:**

Walk me through what you've already gathered. I'll help you structure it into the framework above and identify where the gaps are. We'll fill them together.

## Phase 2: Converge

Close the aperture. Synthesize what you've found into a structured research brief.

**Pattern synthesis:**
- What themes emerge from the research? Look for patterns across sources, not just individual data points.
- Where do multiple signals converge on the same insight?
- What surprised you? Surprises are often the most valuable findings.

**Key findings:**
Distill to 3-5 validated insights. Each finding should be:
- **Specific** — not "users want better tools" but "users spend 40 minutes per week manually reconciling data between two systems"
- **Supported by evidence** — what's the source? How strong is it?
- **Consequential** — if this is true, it matters for what we build

**Evidence assessment:**
For each finding, rate the evidence quality:
- **Strong** — validated through multiple sources, direct observation, or quantitative data
- **Moderate** — supported by some evidence but not thoroughly validated
- **Weak** — primarily assumption-based, needs further investigation

**Opportunity framing:**
Based on what you've found, where's the gap worth filling? Frame it as a problem statement, not a solution.

## Output

Produce `research-findings.md` in the project folder. Use the template at `templates/research-findings.md`.

The output should capture:
- Problem space overview
- Competitive landscape summary
- User/market signals
- 3-5 key findings with evidence quality ratings
- Opportunity framing
- Open questions and gaps

## Gate

**Proceed to Strategy** if you have 3+ key findings supported by at least moderate evidence, and you can articulate the opportunity clearly.

**Loop back** if critical gaps exist — you've identified important questions but don't have enough evidence to answer them. Go get more data.

**Kill** only if research reveals there's no viable problem here. This is rare at the Research stage, but it happens — sometimes you discover the problem doesn't exist, or it's already thoroughly solved.

**Before moving on:** Update `project-manifest.md`:
- Set Research status to "complete"
- Set Completed date to today
- Set Outcome to your gate decision (proceed/kill/loop-back)
