# Engagement Modes

**Stage:** 2 — Project Routing and Lifecycle Workflows  
**Status:** Initial implementation  
**Purpose:** Define how the OS approaches different kinds of work, independent of project family.

A project family identifies what is being worked on. An engagement mode identifies what the user wants done to it. Combine both: for example, Audit + Web app, Revamp + Website, or Maintain + Brand system.

## 1. Create

Use when the user wants something new.

1. Clarify outcome, audience, context, deliverables, constraints, and success criteria.
2. Check whether an existing brand, product, system, or asset must be reused.
3. Discover and define before committing to a solution.
4. Explore viable concepts or approaches.
5. Select and develop the direction.
6. Prototype/build and validate.
7. Deliver with relevant source files and handoff.

**Do not:** invent a brief, skip important constraints, or jump directly to polished visuals when the problem is undefined.

## 2. Audit

Use when the user wants an evaluation of existing work.

1. Confirm the audit scope, audience, intended outcome, and available evidence.
2. Inspect the actual artefact or system; state any access limitations.
3. Establish evaluation criteria appropriate to the project family.
4. Record findings with evidence, impact, severity, and affected users or outcomes.
5. Separate observed defects from subjective opportunities.
6. Prioritise recommendations by impact, effort, risk, and dependency.
7. Present findings and proposed next steps.

**Default output:** strengths, issues, evidence, severity/priority, recommendation, and open questions.

**Do not:** silently modify the audited artefact or present unverified assumptions as findings.

## 3. Revamp

Use when the user wants a substantial redesign or restructuring of existing work.

1. Audit the current state and identify what must be retained, improved, removed, or verified.
2. Recover existing requirements, analytics, feedback, brand rules, technical constraints, and decisions.
3. Define the desired future state and success criteria.
4. Identify migration, continuity, content, SEO, accessibility, and adoption risks where relevant.
5. Explore and approve a coherent new direction.
6. Design/build in controlled stages.
7. Validate critical journeys and parity requirements before release.
8. Prepare migration, rollout, rollback, and handoff plans when applicable.

**Do not:** assume "revamp" means replace everything. Preserve valuable behaviour, content, equity, and working components unless evidence supports changing them.

## 4. Extend

Use when adding capability, content, features, or touchpoints to an existing system.

1. Inspect the existing architecture, design language, workflows, and constraints.
2. Understand the new user need and how it relates to existing journeys.
3. Define the extension's scope and compatibility requirements.
4. Identify affected components, data, permissions, integrations, and dependencies.
5. Design/build the addition in context.
6. Test new behaviour and regression risks.
7. Update documentation and handoff.

**Do not:** create an isolated feature that conflicts with existing patterns or breaks established behaviour.

## 5. Maintain

Use for routine upkeep and controlled updates.

1. Confirm the requested change and current version/state.
2. Inspect the relevant source of truth.
3. Check dependencies and affected surfaces.
4. Make the smallest safe change.
5. Validate the changed area and relevant regressions.
6. Update versioning, documentation, and handoff as needed.

**Do not:** turn routine maintenance into a redesign without approval.

## 6. Troubleshoot

Use when something is failing, blocked, or behaving unexpectedly.

1. Capture the expected versus observed behaviour.
2. Identify environment, version, reproduction steps, scope, and impact.
3. Inspect logs, code, configuration, assets, or user evidence available.
4. Form and rank hypotheses; do not state a root cause before evidence supports it.
5. Reproduce safely where possible.
6. Isolate the smallest likely cause and propose a fix.
7. Test the fix and check for regressions.
8. Document root cause, workaround, fix, and remaining risks.

**Do not:** make speculative changes across multiple systems at once or expose secrets and sensitive data in logs.

## 7. Research

Use when the user needs evidence to reduce uncertainty.

1. Frame the decision or research question.
2. Define scope, audience/market, geography, time window, and evidence needs.
3. Select appropriate methods and credible sources.
4. Gather evidence and preserve source details.
5. Compare and synthesise findings.
6. Identify limitations, conflicting evidence, and confidence.
7. Translate findings into implications and recommendations.

**Do not:** confuse search-result volume with evidence quality or claim that desk research proves user behaviour.

## 8. Advise

Use when the user needs critique, a recommendation, or decision support.

1. Clarify the decision and desired outcome.
2. Gather relevant context and constraints.
3. Present a small number of viable options.
4. Explain trade-offs, risks, reversibility, and evidence gaps.
5. Recommend a direction with rationale.
6. Identify what would change the recommendation.
7. Request approval only when an action or consequential decision requires it.

**Do not:** overwhelm the user with options or disguise subjective judgement as objective fact.

## Combining modes

Use multiple modes when needed, but keep the sequence clear. Common combinations:

- Research → Create.
- Audit → Revamp.
- Audit → Maintain.
- Troubleshoot → Maintain.
- Research → Advise.
- Audit → Extend.
- Create → Validate → Maintain.

State the lead mode and supporting modes for substantial work. Reclassify if new evidence changes the actual problem.
