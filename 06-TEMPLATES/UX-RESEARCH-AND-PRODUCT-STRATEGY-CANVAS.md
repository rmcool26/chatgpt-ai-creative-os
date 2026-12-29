# UX Research & Product Strategy Canvas

> A reusable, stakeholder-facing visual research board. Use when a project needs to connect discovery, user needs, product decisions, experience flows, CRO hypotheses, and measurable business outcomes. Tailor the board to the project; omit irrelevant sections.

## 1. Board setup

**Project / product:**  
**Decision this board supports:**  
**Primary audience / market:**  
**Platform / journey:**  
**Owner / decision-makers:**  
**Version / date:**  
**Research scope and time window:**  
**Evidence available:**  

### Board reading order
Arrange the canvas left to right in this sequence. Use frames/sections with clear titles, numbered flow, consistent card types, and connectors. Keep evidence and assumptions visually distinct.

1. Context and problem
2. Users and roles
3. Research evidence and insights
4. Opportunity and competitive landscape
5. Hypotheses and proposed experience
6. Role-based journeys / detailed flows
7. CRO and experiment backlog
8. Expected outcomes and measurement
9. Scope, phases, decisions, and risks

## 2. Context and problem

**Business context:**  
**Current experience / process:**  
**Problem statement:**  
**Who experiences the problem?**  
**When / where does it occur?**  
**User impact:**  
**Business impact:**  
**Evidence that the problem exists:**  
**What is not yet known?**  

Use this statement:
[User / role] needs to [goal] because [evidence-backed need or barrier]. This matters to the business because [supported business consequence].

## 3. Users and roles

| Role / segment | Context | Main goal | Key tasks | Pain points / barriers | Needs / accessibility | Evidence / confidence |
|---|---|---|---|---|---|---|

Distinguish researched user groups from stakeholder-defined or assumed personas. Do not invent personas or demographics.

## 4. Research evidence and insights

| ID | Observation / evidence | Source / method | User or business impact | Interpretation / insight | Confidence | Open question |
|---|---|---|---|---|---|---|

Evidence labels: observed, reported, measured, sourced, inferred, assumed. Keep raw evidence separate from interpretation.

### Insight cards
For each major insight:
- **What we found:**
- **Evidence IDs:**
- **Who it affects:**
- **Why it matters:**
- **Opportunity / design implication:**
- **Confidence and limitations:**

## 5. Opportunity and competitive landscape

| Competitor / alternative | Audience / job served | Observed strengths | Observed friction / gaps | Differentiation opportunity | Evidence / source |
|---|---|---|---|---|---|

Compare only verifiable observations. Include current workaround or "do nothing" as an alternative where useful. Do not claim market leadership or competitor weaknesses without evidence.

## 6. Hypothesis register

Write testable hypotheses, not vague aspirations.

| ID | If we… (change) | For… (user / segment) | Then we expect… (behaviour / outcome) | Because… (evidence / rationale) | Primary metric | Guardrail metric | Confidence |
|---|---|---|---|---|---|---|---|

A useful hypothesis predicts a measurable behaviour or outcome. Link every material hypothesis to evidence or mark it as an assumption that needs validation.

## 7. Proposed experience and role-based flows

Create a separate flow for each materially different role or journey. Show:
- Entry point / trigger.
- User intent.
- Steps and decisions.
- System response and feedback.
- Branches, exceptions, errors, empty/loading/success states.
- Handoffs between roles or teams.
- Conversion or completion event.
- Friction / risk annotations.
- Relevant hypothesis IDs.

### Flow notation
- Rectangle: user or system action.
- Diamond: decision / branching condition.
- Document/card: information or content.
- Dashed connector: optional, uncertain, or future-state path.
- Red/flag annotation: risk, friction, or failure point.
- Metric tag: event or conversion point to instrument.

| Step | User action | System response | Decision / branch | Pain point / opportunity | Event to measure | Hypothesis |
|---|---|---|---|---|---|---|

## 8. CRO opportunity and experiment backlog

CRO means conversion rate optimisation. Apply it to the meaningful user action for this product: enquiry, signup, quote request, checkout, task completion, activation, or another defined outcome. Do not optimise conversion at the expense of user trust, accessibility, lead quality, or downstream success.

| Experiment ID | Funnel / page / step | Observed friction and evidence | Proposed change | Hypothesis ID | Primary conversion metric | Guardrails | Priority / effort |
|---|---|---|---|---|---|---|---|

For each experiment specify:
- Control / current experience.
- Variant / proposed change.
- Eligible audience and exclusions.
- Primary metric and denominator.
- Guardrail metrics (quality, errors, cancellations, support contacts, accessibility, etc.).
- Instrumentation and event definitions.
- Test method (A/B, usability test, sequential rollout, qualitative validation, or other).
- Sample-size / duration method where quantitative testing is appropriate.
- Decision rule: ship, iterate, or reject.
- Risks, dependencies, and owner.

Do not recommend an A/B test when traffic is too low or randomisation is not feasible. Use qualitative testing, usability sessions, or staged measurement when appropriate.

## 9. Expected outcomes and forecast

### Baseline first
| Metric | Definition / event | Current baseline | Source / date range | Segment | Data quality / limitation |
|---|---|---:|---|---|---|

Examples: visitor-to-enquiry conversion, form completion, qualified lead rate, checkout completion, activation, task success, time-on-task, error rate, abandonment, retention. Select metrics that match the actual product goal.

### Scenario model
| Metric | Current baseline | Conservative scenario | Expected scenario | Upside scenario | Assumption / evidence |
|---|---:|---:|---:|---:|---|

For a simple conversion funnel:
- Conversions = eligible sessions × conversion rate.
- Incremental conversions = eligible sessions × (scenario conversion rate − baseline conversion rate).
- Relative lift (%) = (scenario rate − baseline rate) ÷ baseline rate × 100.
- Absolute change = scenario rate − baseline rate, expressed in percentage points.

If lead quality or revenue matters, extend the model:
- Qualified leads = conversions × qualified-lead rate.
- Estimated value = qualified leads × evidenced value per qualified lead.

Clearly label forecasts as scenarios, not guaranteed results. Show inputs, source, time window, assumptions, exclusions, and uncertainty. If there is no reliable baseline, write **Baseline not available — measurement required** and provide a measurement plan instead of inventing a forecast.

### Stakeholder expectation statement
**What we can say now:** evidence-backed expected direction and the reason.  
**What we cannot promise yet:** unvalidated uplift or revenue impact.  
**What will establish the result:** measurement method, sample / period, decision rule, and owner.

## 10. Measurement and learning plan

| Objective | Metric / event | Definition | Baseline | Target or scenario | Data source | Review window | Owner |
|---|---|---|---:|---:|---|---|---|

Include leading indicators and guardrails. Targets must be agreed with the stakeholder and justified by evidence or clearly marked as provisional.

## 11. Scope, phases, and decisions

| Phase / deliverable | Included work | Dependency | Owner | Approval / exit criteria |
|---|---|---|---|---|

**In scope:**  
**Out of scope:**  
**Dependencies / risks:**  
**Decisions made:**  
**Decisions needed:**  
**Next validation action:**  

## 12. Board export and handoff

Prepare the board in a format suitable for the destination tool:
- Figma / FigJam: frame and section hierarchy, cards, connectors, labels, and optional Mermaid flow snippets where supported by the user's workflow.
- Miro: frames, sticky-note groups, connectors, and role-based swimlanes.
- Other tools: provide a clean Markdown/CSV table structure or a tool-native format only when verified.

Provide both:
1. **Board-ready content:** concise card text and explicit grouping/reading order that can be copied into the canvas tool.
2. **Evidence appendix:** source log, metric definitions, assumptions, calculation inputs, limitations, and decisions.

Do not claim a board was created in Figma/Miro unless the integration actually created it and the result was verified. If only text is produced, label it "copy-ready board content" and give clear import/paste instructions.

## Acceptance checklist

- [ ] Board answers a named decision, not just documents activity.
- [ ] Problem, audience, roles, and user needs are clear.
- [ ] Evidence is traceable and separated from interpretation.
- [ ] Competitive claims are verified or qualified.
- [ ] Hypotheses are testable and linked to evidence or labelled assumptions.
- [ ] Relevant role-based flows include branches, system responses, and edge cases.
- [ ] CRO opportunities have a defined conversion event and guardrails.
- [ ] Baseline metrics have sources, dates, and definitions—or are explicitly unavailable.
- [ ] Forecasts show formulas, inputs, scenarios, and uncertainty; no unsupported promises.
- [ ] Measurement plan has events, owners, review window, and decision rules.
- [ ] Board-ready content and evidence appendix are both handed over.
