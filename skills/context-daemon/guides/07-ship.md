# Ship

## Where you are

```
Research → Strategy → Gauntlet → Design → PRD → Build → >> Ship
```

Stage 7 of 7. You've built the thing. Now you get it into users' hands and close the loop.

## Required inputs

Read these files:

- `prd.md` — Extract: success criteria, rollback plan, launch plan, acceptance criteria (for final verification).
- `wwwhw.md` — Extract: success metrics, rollout plan, persevere/pivot/pause criteria. These define what you measure post-launch and when to make the next decision.

## What this stage does

Shipping is not "pushing code." It's deployment + documentation + feedback loops. Most products that get built never actually reach users — they stall in the gap between "it works on my machine" and "people are using it." This stage closes that gap.

This is also where the pipeline completes its full loop. You defined success metrics at Strategy. You're about to find out if you were right.

## The Process

### 1. Pre-Launch Checklist

Before anything goes live:

**Product readiness:**
- [ ] All "Must" acceptance criteria from prd.md pass
- [ ] The built artifact runs in the target environment (not just locally)
- [ ] Critical error states are handled (the product fails gracefully, not silently)

**Documentation:**
- [ ] User-facing documentation exists (README, setup instructions, getting started guide — whatever's appropriate)
- [ ] The documentation is accurate to what was actually built (not what was planned)

**Distribution:**
- [ ] You know where this will be published/deployed
- [ ] You know how target users will discover it
- [ ] The distribution mechanism is tested (can someone actually install/access this?)

### 2. Deployment

Execute the launch:
- Where does this go? (App store, npm, website, marketplace, repository, etc.)
- How is it distributed? (Direct link, package manager, marketplace listing, etc.)
- Is there a staged rollout? (Internal first → beta users → public)

Document what you deployed, where, and when.

### 3. Announcement

How do target users learn this exists?

- Who is your first audience? (Reference the beachhead from wwwhw.md)
- What's the message? (1-2 sentences: what it does, who it's for, why they should care)
- What channels? (The ones your target users actually use)

Don't over-plan this. A clear message in the right channel beats an elaborate launch campaign.

### 4. Feedback Collection

Set up the feedback loop before you need it:

- How will you hear from users? (GitHub issues, email, in-app feedback, conversations)
- What are you listening for specifically? (Reference success metrics from wwwhw.md)
- When will you check? (Set a cadence — daily for the first week, weekly after)

### 5. Success Criteria Check

Revisit the metrics from your WWWHW:

- **North Star Metric:** How will you measure it? When will you have enough data to evaluate?
- **Secondary metrics:** What signals are you watching?
- **Guardrail metrics:** What should NOT get worse?

Define the decision point:
- When will you evaluate? (Reference the rollout plan from wwwhw.md)
- What result triggers persevere vs. pivot vs. pause?

### 6. Retrospective

This is the most important part. Be honest:

- **What worked?** Which pipeline stages produced the most value? Where did you feel the structure helped?
- **What didn't?** Which stages felt like overhead? Where did you skip or rush?
- **Would you use the pipeline again?** Why or why not?
- **What would you change?** About the process, the order, the depth of any stage?

The retrospective feeds learning into future pipeline runs. It's how the process gets better.

## Output

Produce `ship-log.md` in the project folder. Use the template at `templates/ship-log.md`.

The ship log records:
- What shipped (product name, version, description)
- Where it shipped (deployment target, distribution channel)
- When it shipped (date)
- Launch metrics baseline (initial numbers for success metrics)
- Feedback collection plan
- Decision point timing
- Retrospective notes

## Gate

**Complete.** The pipeline terminates here.

There's no "proceed" — you've shipped. The next action is to monitor, learn from feedback, and decide whether to persevere, pivot, or pause based on the criteria you set.

If you start a new project or a major iteration, invoke the pipeline again from the beginning.

**Final updates:**

Update `project-manifest.md`:
- Set Ship status to "complete"
- Set Completed date to today
- Set overall project status to "shipped"
- Fill in the Retrospective section

Update `project-registry.md`:
- Set project status to "shipped"
- Set Shipped date to today
