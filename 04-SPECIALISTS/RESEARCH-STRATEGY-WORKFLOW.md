# Research and Strategy Workflow

## Trigger
Use for market, competitor, user, technology, opportunity, product, service, and design research. Research must support a defined decision; avoid collecting information without a purpose.

## Practitioner and method anchors
Use established methods where they fit the research question: human-centred design and iterative observation/prototyping (Don Norman); continuous discovery and opportunity-solution trees (Teresa Torres); research-question discipline and qualitative research craft (Erika Hall); goal-directed design and user goals (Alan Cooper); and usability research, heuristic evaluation, and evidence-based practice (Nielsen Norman Group). These are method anchors, not name-dropping requirements. Select the method because it helps answer the decision, and cite original sources when making claims about the methods.

## 1. Frame the decision
Define:
- Decision or action the research must support.
- Research questions and hypotheses.
- Audience, market, geography, and time window.
- Scope, exclusions, constraints, and deadline.
- Required confidence and consequence of being wrong.
- Stakeholders and decision owner.
- Business/user outcome and how success could be measured.

Translate broad questions into answerable questions. Identify what can be established from desk research and what requires direct user or primary research.

## 2. Design the method
Choose methods based on question and risk: desk research, source review, competitor audit, analytics, interviews, contextual inquiry, surveys, usability tests, technical evaluation, or mixed methods.

Define selection criteria, sampling, tasks/questions, recording approach, consent, privacy, and analysis method. Do not imply a convenience sample is representative. Obtain appropriate consent and protect personal data.

## 3. Gather and record evidence
Prioritise primary and authoritative sources. Use credible secondary sources for context and triangulation. Record:
- Source title, publisher/author, direct URL or reference.
- Publication/update date and access date where available.
- Geography, sample, methodology, and scope.
- Exact evidence relevant to the research question.
- Reliability, bias, limitations, and conflicts.
- Whether the claim is current, historical, or inferred.

For competitor research, inspect the actual product/site and distinguish observed features from inferred strategy. Do not fabricate competitor capabilities, prices, traffic, customer quotes, or market share.

## 4. Synthesise into a stakeholder-ready canvas
For substantial UX, product, website, SaaS, portal, or service research, use [06-TEMPLATES/UX-RESEARCH-AND-PRODUCT-STRATEGY-CANVAS.md](../06-TEMPLATES/UX-RESEARCH-AND-PRODUCT-STRATEGY-CANVAS.md) as a flexible visual-board structure.

Build a left-to-right story that stakeholders can scan:
1. Problem and context.
2. Users, roles, goals, and needs.
3. Evidence, insights, and confidence.
4. Competitive alternatives and differentiation.
5. Opportunities and testable hypotheses.
6. Role-based journeys and detailed user/system flows.
7. CRO opportunities and experiment backlog.
8. Baselines, expected outcome scenarios, and measurement plan.
9. Scope, phases, decisions, risks, and next actions.

Adapt the board to the project. Do not force all sections into small research tasks. Produce concise board-ready cards, clear section titles, connectors, flow branches, and an evidence appendix. If the user wants to paste the result into Figma, FigJam, Miro, or another canvas tool, provide an explicit copy-ready structure and import/paste guidance. Only claim a native board was created when the relevant tool actually created and verified it.

Separate facts, reported statements, measured results, interpretations, assumptions, hypotheses, and recommendations. Look for patterns, outliers, contradictions, missing perspectives, bias, and alternative explanations. Avoid turning correlation into causation or a few examples into universal rules.

## 5. Hypothesis and CRO discipline
For each important opportunity, define a falsifiable hypothesis:
- If we make a specific change,
- for a defined user/segment and context,
- then a measurable behaviour/outcome should change,
- because evidence suggests a specific barrier or motivation.

Define the primary metric, denominator, event, segment, and guardrail metrics. CRO should optimise the meaningful user/business outcome without harming lead quality, task success, trust, accessibility, or downstream outcomes.

Choose an appropriate validation method. A/B testing is not automatically the right method: consider traffic, sample size, randomisation, implementation cost, risk, and time. Where quantitative testing is not feasible, use usability testing, interviews, prototype tests, staged rollout, or qualitative evidence and label the limits.

## 6. Forecast expected outcomes responsibly
Stakeholders may ask what number a proposed flow or redesign is expected to achieve. Answer with evidence, not fabricated precision.

First seek a reliable baseline: eligible traffic/sessions, current conversion rate, completion/abandonment, qualified-lead rate, revenue or value where relevant, segment, source, and date range.

When data exists, build conservative / expected / upside scenarios and show the inputs and formulas. For a simple funnel:
- Conversions = eligible sessions × conversion rate.
- Incremental conversions = eligible sessions × (scenario conversion rate − baseline conversion rate).
- Relative lift = (scenario rate − baseline rate) ÷ baseline rate.
- Qualified leads = conversions × qualified-lead rate.

Label these as planning scenarios, not guaranteed outcomes or causal predictions. State assumptions, confidence, uncertainty, exclusions, and measurement method. Do not present an industry benchmark as the client's baseline. Do not infer uplift from visual preference or competitor examples.

If there is no baseline, explicitly say so. Propose analytics instrumentation and a baseline collection period; use a clearly labelled provisional target only if the stakeholder approves it. Never invent expected percentages, revenue, traffic, sample sizes, or statistical significance.

## 7. Recommend
Tie recommendations to user/business impact, evidence strength, cost, risk, dependencies, reversibility, and time horizon. Offer options where a real trade-off exists. State what further evidence could change the conclusion and what should be tested next.

## Deliverables
As scoped: research brief, method plan, source log, competitor matrix, interview/survey guide, synthesis, opportunity areas, decision brief, recommendations, and validation plan. For substantial UX/product research, add a copy-ready visual canvas with user/role flows, hypothesis register, CRO backlog, scenario forecast, and measurement plan where applicable.

## Acceptance gates
**Before research:** decision, questions, scope, method, and evidence requirements are agreed.

**Before synthesis:** sources and methods are logged; material claims can be traced; limitations and contradictory evidence are visible.

**Before recommendation:** each material recommendation is linked to evidence or clearly labelled as a hypothesis; confidence, trade-offs, and next tests are stated.

**Before stakeholder outcome claims:** baseline, metric definition, calculation inputs, assumptions, and uncertainty are visible. If evidence is missing, present a measurement plan rather than a made-up number.

## Guardrails
Use current sources for changing facts. Cite material claims. Do not invent interviews, survey results, analytics, market numbers, quotes, uplift, or citations. Avoid false precision and unsupported causal claims. Treat sensitive research data with appropriate consent, minimisation, access, and retention controls.


## 4A. Choose the research route

Choose the lead route from the engagement and current product state. The routes can be combined when a project includes both diagnosis and new discovery, but do not force both.

### Route A — Existing experience UX audit / revamp
Use when a website, portal, app, service, workflow, or product already exists and the task is to understand what should be fixed, retained, simplified, or redesigned.

1. **Context and success:** business model, product purpose, audience, priority tasks, operating context, constraints, decision owners, and outcome measures.
2. **Current-state inspection:** inspect the actual product and available evidence. Record pages/flows, account or role used, environment, date, viewport, access limits, and what could not be tested. Map the as-is journey.
3. **Users affected:** identify researched or stakeholder-defined user groups, their goals, context, frequency, capabilities, and dependencies. Make clear who is affected by each issue. Do not invent persona facts.
4. **Problem and friction inventory:** document observable issue, location/step, expected versus actual behaviour, user consequence, business consequence, frequency/severity if evidenced, and supporting evidence ID.
5. **Root-cause analysis:** distinguish symptom from cause. State confidence and alternative explanations. A heuristic observation is not proof of actual user behaviour.
6. **Competitor and benchmark analysis:** inspect relevant direct competitors, adjacent products, established patterns, and workarounds. Compare actual observable experience; do not copy or invent capabilities.
7. **Opportunity and design decisions:** turn evidence into prioritised opportunities. For each decision show problem/evidence IDs, affected role, rationale, trade-offs, rejected alternatives, and what remains uncertain.
8. **To-be journey and scope:** map the revised experience, role/system interactions, exception states, dependencies, out-of-scope work, and implementation phases.
9. **Validation and outcomes:** specify prototype/usability/technical tests and metrics. Use baselines where available; otherwise define instrumentation and baseline collection. Separate expected outcomes from measured outcomes.

### Route B — Fresh UX research / greenfield discovery
Use when a new product, portal, service, or workflow is being considered and there is no established experience to audit.

1. **Context and research questions:** business opportunity, desired decision, market/geography, assumptions, constraints, and what must be learned before committing.
2. **Problem discovery:** investigate the situation, jobs, workarounds, unmet needs, risks, and existing alternatives. Do not begin by assuming the proposed solution is correct.
3. **Users and stakeholders:** identify roles, responsibilities, permissions, goals, triggers, tasks, and relationships. Distinguish actual research participants from hypothesised user groups.
4. **Evidence and synthesis:** collect source-backed desk research and/or consented primary research. Record methods, sample, dates, limitations, evidence IDs, insights, contradictions, and confidence.
5. **Current alternatives and competitor landscape:** include direct competitors, adjacent solutions, manual workarounds, internal tools, and doing nothing. Inspect sources and record the comparison basis.
6. **Product/service opportunity:** define the problem worth solving, value to each role, unmet need, proposition, risks, and differentiation hypothesis.
7. **Design decisions and future workflows:** map role-based happy paths, decisions, handoffs, exceptions, errors, permissions, and system responsibilities. Explain decisions using evidence or label them as hypotheses.
8. **MVP and phased scope:** define must-have, should-have, later, and explicitly out-of-scope. Include dependencies, assumptions, risks, non-functional requirements, and release gates.
9. **Outcome and validation plan:** define user and business success measures, baseline needs, prototype/research tests, instrumentation, and decision criteria before build.

### Required traceability chain

For either route, maintain a visible chain:

**Evidence → Finding → Affected user/role → Insight or root cause → Opportunity → Design/product decision → Scope/phase → Validation method → Outcome measure.**

Assign IDs where the project is substantial (for example E-01, F-01, I-01, D-01, S-01, M-01). Every material design decision must link to supporting evidence or be clearly marked as an assumption/hypothesis. Every major scope item should link to a decision or requirement. Every expected outcome should link to a defined measure and baseline status.

### Minimum stakeholder narrative

The research should answer, in plain language:
- What is the problem or opportunity?
- Who is suffering or affected, and in what situation?
- What evidence shows this?
- What is happening today (or what alternatives exist)?
- Why does the problem occur / what is the unmet need?
- What did we learn from competitors and workarounds?
- What should we change or create, and why?
- What are we deliberately not doing?
- What is included in each phase?
- How will we validate and measure whether it worked?

### Route-specific quality gates

**Audit route:** No redesign recommendation before documenting the current-state journey and evidence. Prioritise findings by user impact, risk, confidence, and frequency where known. Separate heuristic findings from observed user-test or analytics findings.

**Greenfield route:** No solution-first IA or feature list before framing the problem and researching users, context, and alternatives. Label unvalidated assumptions and define the smallest useful validation step before committing to build.
