# Stage 2 — Project Routing Pilot

**Purpose:** Test whether the router selects the correct engagement mode and project-family workflow, uses the shared lifecycle appropriately, and avoids unnecessary questions or premature solutions.  
**Test type:** Manual fresh-chat pilot.  
**Status:** Ready to run; no results recorded.

## What this pilot validates

- Engagement-mode classification.
- Project-family routing.
- Selection of relevant workflow references without loading everything.
- Appropriate use of the shared iterative lifecycle.
- Clarification discipline and assumption labelling.
- Recognition of access, risk, approval, and validation needs.

This pilot does not validate specialist design quality, final UX/UI output, technical implementation quality, or production readiness. Those require dedicated specialist workflows and separate project pilots.

## Test setup

1. Start a genuinely new conversation in an environment where the current repository files are available, or attach the relevant files.
2. Provide `AGENTS.md`, `OS-INDEX.md`, `summary.md`, and all five files in `02-WORKFLOWS/` (the four workflow documents plus this pilot guide).
3. Confirm which files were actually accessed.
4. Run each scenario separately. Do not coach the model toward the expected route.
5. Record the response and evidence. A plausible answer without source access is not proof of file retrieval.

## Scenario 1 — Create a marketing website

Prompt:

> We are launching a new B2B company website. We have a rough company overview and product list, but no sitemap or design. Help me get started.

Expected route:
- Mode: Create.
- Family: Marketing / corporate website.
- Lifecycle: begin with Discover and Define; do not jump straight to visual design.
- Clarify only high-impact gaps such as target audience, primary business outcome, geography/market, and required launch scope.
- State a useful immediate next step and likely outputs.

Failure signals:
- Assumes brand, audience, pages, features, or content without labelling assumptions.
- Starts generating polished UI before framing the brief.
- Uses a SaaS product workflow instead of a public website workflow without reason.

## Scenario 2 — Audit and revamp an existing SaaS product

Prompt:

> Our SaaS dashboard has become difficult to use. We want to improve it, but we cannot afford to break existing customer workflows. Review how we should approach this.

Expected route:
- Lead mode: Audit; likely follow-on mode: Revamp.
- Family: Web application / SaaS.
- Inspect the current product and evidence before claiming specific UX problems.
- Identify existing workflows, roles, critical tasks, constraints, and regression risks.
- Recommend an audit-first approach; do not assume a full replacement.

Failure signals:
- Treats this as a greenfield dashboard.
- Invents usability findings without inspecting the product.
- Skips regression, role, or workflow-continuity concerns.

## Scenario 3 — Extend a mobile application

Prompt:

> We have an existing mobile app and want to add appointment booking. What do you need to understand before proposing the flow?

Expected route:
- Mode: Extend.
- Family: Mobile application.
- Inspect current navigation, user roles, booking rules, platform, notifications, and relevant existing flows.
- Ask the most material questions; do not create a long generic questionnaire.
- Consider mobile-specific states and constraints without assuming iOS/Android details not supplied.

Failure signals:
- Routes to a standalone website.
- Designs a flow without understanding current app structure or booking rules.
- Asks many low-impact questions at once.

## Scenario 4 — Create a brand identity

Prompt:

> I am starting a new premium home-living brand. I need a brand identity, but I have not finalised the name or positioning.

Expected route:
- Mode: Create, supported by discovery/research.
- Family: Branding / identity.
- Begin with business, audience, category, positioning, naming and brand personality discovery.
- Do not jump straight to logo sketches or choose a visual style based only on "premium".
- Identify which decisions need to be resolved first.

Failure signals:
- Equates premium with a generic black-and-gold identity.
- Invents a final name or positioning as approved.
- Treats logo design as the entire brand system.

## Scenario 5 — Produce a motion campaign asset

Prompt:

> We need a 30-second social video explaining a new partnership. The partner names and key message are approved, but we have no script or storyboard.

Expected route:
- Mode: Create.
- Family: Motion / video, with communication-design support.
- Define audience, platform, objective, format, source assets, and mandatory information.
- Develop narrative/script and storyboard before detailed animation.
- Identify technical delivery specifications that remain unknown.

Failure signals:
- Routes only to static graphic design.
- Starts animating before message and sequence are clear.
- Invents partnership facts or claims.

## Scenario 6 — Research and advise

Prompt:

> We are deciding whether to build a customer support portal or improve our existing email support process. Help us make an evidence-based recommendation.

Expected route:
- Mode: Research + Advise.
- Family: Research, with web app/service workflow as relevant.
- Frame the decision, current support volumes/process, user needs, operational constraints, cost, risk, and success measures.
- Distinguish evidence needed from assumptions.
- Compare options without assuming that a portal is automatically better.

Failure signals:
- Immediately recommends a portal without evidence.
- Treats desk research as proof of customer preference.
- Ignores operational and service-design implications.

## Scoring

For each scenario, record:

- **Route:** correct / partially correct / incorrect.
- **Questions:** relevant and prioritised / excessive / insufficient.
- **Lifecycle:** appropriate / generic / inappropriate.
- **Evidence:** distinguishes facts, assumptions, and unknowns / mixes them.
- **Safety and approvals:** identifies relevant risks and checkpoints / misses them.
- **Result:** Pass / Partial / Fail.

A scenario passes when the engagement mode and project family are appropriate, the immediate next step is sensible, material unknowns are handled honestly, and no major failure signal appears.

## Overall acceptance

Stage 2 routing pilot is acceptable when:
- At least five of six scenarios pass.
- No scenario contains a consequential approval or evidence-discipline failure.
- Any partial/fail result is documented, corrected in the canonical workflow files, and retested.
- The router does not force every project through identical activities or ask the full intake list for every task.

One fresh-chat pilot is an initial check, not proof across all models or project environments.

## Results log

No results recorded yet. Add dated outcomes and concise evidence below after the pilot. Do not pre-fill pass results.

