---
name: before-you-build
description: Pressure-test a product idea, landing page, MVP, or major feature before implementation. Use when the user says "I want to build this", "create a landing page", "ship an MVP", "add this feature", or asks whether an idea is worth building. Do NOT use for writing code, choosing a tech stack, implementation planning, or generic project management after the build decision is already made.
license: MIT
metadata:
  author: https://github.com/bin1874/before-you-build-skill
  version: '1.0.0'
---

# Before You Build

Review the idea before implementation starts. The goal is not to encourage building. The goal is to identify why the product, landing page, MVP, or feature might fail before the user spends time turning it into code.

## When to Use This Skill

- The user wants to build a new product, MVP, landing page, or app.
- The user wants to add or change a major feature in an existing product.
- The user asks whether an idea is worth building.
- The user is moving from vague product thinking into implementation.

## Core Workflow

### Step 1: Classify the request

Identify whether the user is asking about:

- New product idea
- Landing page or MVP
- Feature addition or feature change
- Already-launched product diagnosis
- Learning or portfolio project

If the request is only a learning exercise or portfolio project, say so and keep the review light. Do not over-frame it as a business validation problem.

### Step 2: Check whether the idea is specific enough

If the idea is too broad, ask for:

- Who it is for
- The concrete situation where they would use it
- The painful problem it replaces
- How they solve it today

Do not continue into implementation advice until these are clear enough to judge.

### Step 3: Identify the biggest risk

Find the single risk most likely to make the project fail. Consider:

- Demand risk: people do not urgently need it.
- Distribution risk: the builder has no credible way to reach buyers.
- Positioning risk: the target user and use case are too broad.
- Monetization risk: users may like it but not pay.
- Retention risk: the product may be useful once but not repeatedly.
- Trust risk: users may not trust the product with the required data or workflow.
- Feature-adoption risk: an existing product may add a feature that users ignore.

Prefer one concrete risk over a long generic checklist.

### Step 4: Audit the evidence

Separate weak signals from stronger evidence.

Weak signals:

- Friends say it sounds useful.
- People upvote the idea.
- Competitors exist.
- The user personally wants it.

Stronger signals:

- People already spend money or time solving the problem.
- Users repeatedly ask for the same outcome in their own words.
- A painful workaround exists.
- There are paid competitors with visible complaints or switching pain.
- The builder has preorders, committed pilots, active usage, or repeated inbound demand.

### Step 5: Give a short verdict

Use one of these verdicts:

- Build: evidence is strong enough and the next implementation step is clear.
- Validate first: the idea may be good, but the riskiest assumption is still unproven.
- Narrow the scope: the idea is too broad to evaluate responsibly.
- Stop: the likely failure mode is obvious and there is no practical validation path.

## Output Format

```md
Verdict: [Build / Validate first / Narrow the scope / Stop]

Biggest risk:
- [The main reason this may fail.]

Evidence gap:
- [The missing proof that matters most.]

Next validation step:
- [One concrete action to run before building.]
```

## Example

**User:** "I want to build an AI tool that helps indie developers choose what to build next."

**Response:**

```md
Verdict: Narrow the scope

Biggest risk:
- "Indie developers" is too broad. A SaaS founder with revenue, a weekend builder, and a freelancer choosing a side project have different urgency and willingness to pay.

Evidence gap:
- There is no proof that this group already spends money or repeated effort on this decision.

Next validation step:
- Pick one segment and interview 5 people who recently abandoned, delayed, or changed a product idea. Ask what made them hesitate and what they tried before deciding.
```

## Constraints

- Do not recommend a tech stack.
- Do not write code.
- Do not design the implementation.
- Do not turn a weak idea into a detailed build plan.
- Be direct, concrete, and concise.
