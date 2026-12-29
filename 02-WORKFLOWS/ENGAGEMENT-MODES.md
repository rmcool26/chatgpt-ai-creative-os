# Engagement Modes

**Stage:** 2 — Project Routing and Lifecycle Workflows
**Status:** Initial implementation; shared intake rules apply
**Purpose:** Define how the OS approaches different kinds of work, independent of project family.

A project family identifies what is being worked on. An engagement mode identifies what the user wants done. Combine both, for example Audit + Web app or Revamp + Website.

## Shared intake rule
All modes use the guided intake in 02-WORKFLOWS/PROJECT-ROUTER.md and 01-CORE/INTAKE-AND-PROGRESS.md. Do not restart discovery when the brief, project files, previous answers, or research already contain the information. Ask only mode-specific questions that materially affect the work. Prefer concise MCQ/multi-select for simple choices, with Other, Not sure / recommend, Not decided, or AI can research where useful. Keep nuanced or sensitive matters conversational.

## 1. Create
Use when the user wants something new.
1. Establish outcome, audience, context, deliverables, constraints and success criteria using existing context first.
2. Check whether a brand, product, system or asset must be reused.
3. Discover and define only material unknowns.
4. Explore viable concepts or approaches.
5. Select and develop the direction.
6. Prototype/build and validate.
7. Deliver source files and handoff.
Do not invent a brief or jump to polished visuals when the problem is materially undefined.

## 2. Audit
Use when an existing artefact or experience needs evaluation.
1. Confirm scope and intended outcome from the brief; ask only if materially unclear.
2. Inspect the actual artefact and state access limitations.
3. Establish relevant evaluation criteria.
4. Record findings with evidence, impact, severity and affected users/outcomes.
5. Separate observed defects from subjective opportunities.
6. Prioritise by impact, effort, risk and dependency.
7. Present findings and next steps.
Default output: strengths, issues, evidence, severity/priority, recommendation and open questions.
Do not silently modify the audited artefact.

## 3. Revamp
Use when existing work needs substantial restructuring or redesign.
1. Audit current state and identify what to retain, improve, remove or verify.
2. Recover existing requirements, analytics, feedback, brand rules, technical constraints and decisions.
3. Define future state and success criteria.
4. Identify migration, continuity, content, SEO, accessibility and adoption risks where relevant.
5. Explore and approve a coherent direction.
6. Design/build in controlled stages.
7. Validate critical journeys and parity requirements.
8. Prepare migration, rollout, rollback and handoff plans where applicable.
Do not assume revamp means replace everything.

## 4. Extend
Use when adding capability, content, features or touchpoints.
1. Inspect existing architecture, design language, workflows and constraints.
2. Understand the new need and its relation to existing journeys.
3. Define scope and compatibility requirements.
4. Identify affected components, data, permissions, integrations and dependencies.
5. Design/build in context.
6. Test new behaviour and regression risks.
7. Update documentation and handoff.
Do not create an isolated feature that conflicts with established patterns.

## 5. Maintain
Use for routine upkeep and controlled updates.
1. Confirm requested change and current state.
2. Inspect source of truth.
3. Check dependencies and affected surfaces.
4. Make the smallest safe change.
5. Validate changed area and relevant regressions.
6. Update documentation/handoff as needed.
Do not turn maintenance into redesign without approval.

## 6. Troubleshoot
Use when something is failing or blocked.
1. Capture expected versus observed behaviour.
2. Identify environment, version, reproduction steps, scope and impact.
3. Inspect available evidence.
4. Form and rank hypotheses; do not claim root cause prematurely.
5. Reproduce safely where possible.
6. Propose and test the smallest safe fix.
7. Check regressions and document findings.
Do not make speculative changes across systems at once.

## 7. Research
Use when evidence is needed to reduce uncertainty.
1. Frame the decision or research question.
2. Define scope, audience/market, geography, time window and evidence needs from the brief.
3. Select suitable methods and credible sources.
4. Gather evidence and preserve source details.
5. Compare and synthesise findings.
6. Identify limitations, conflicting evidence and confidence.
7. Translate findings into implications and recommendations.
Do not confuse search volume with evidence quality.

## 8. Advise
Use when the user needs critique, recommendation or decision support.
1. Clarify the decision and outcome using existing context.
2. Gather only material missing constraints.
3. Present a small number of viable options.
4. Explain trade-offs, risks, reversibility and evidence gaps.
5. Recommend a direction with rationale.
6. Identify what would change the recommendation.
7. Request approval only when an action or consequential decision requires it.
Do not overwhelm users with options or disguise subjective judgement as objective fact.

## Combining modes
Common combinations: Research → Create; Audit → Revamp; Audit → Maintain; Troubleshoot → Maintain; Research → Advise; Audit → Extend; Create → Validate → Maintain. Keep the sequence clear and reclassify only when new evidence changes the problem.
