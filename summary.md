# AI Creative OS — Current Summary

**Last updated:** 2026-12-30  
**OS version:** 1.3.0  
**Current stage:** Stage 6 — Core OS Completion and Acceptance  
**Status:** Acceptance framework committed. Agency-level creative standard and mandatory critique guidance integrated. Real-project behavioural validation remains pending; not publicly released or production-proven.

## Purpose and north star
AI Creative OS is a reusable framework for research, strategy, UX/UI, visual design, product development, implementation, QA, and delivery.

**AI should make designers more capable, not make every designer produce the same design.**

The OS standardises responsible practice and quality, not visual taste or aesthetic outcomes.

## Five approved architecture decisions
1. Responsive design — Hybrid.
2. File management — Balanced.
3. Methodology — Hybrid shared lifecycle plus specialist workflows.
4. Community vision — Reusable community OS plus separate personal-agent configuration.
5. Creative agency — Human-led, AI-enabled.

See [01-CORE/ARCHITECTURE-DECISIONS.md](01-CORE/ARCHITECTURE-DECISIONS.md).

## Default creative quality standard
The maintainer has explicitly selected **premium agency-level creative quality** for substantial brand, website, digital-product, campaign, and visual-design work, with **mandatory internal critique before presentation**.

This standard governs thinking, research, concept strength, art direction, visual craft, refinement, and presentation quality. It does not impose a single visual aesthetic. Project-specific art direction and human creative authorship remain essential. Enterprise-grade UX, accessibility, feasibility, performance, and maintainability remain non-negotiable.

Before presenting substantial concepts or high-fidelity design, the AI must critique and refine its work. It should identify generic or unsupported choices, improve weak composition and craft, and provide a concise critique summary. If the work is not ready, it must label it as early exploration and continue refining rather than claim agency-level quality. Do not expose private chain-of-thought.

## Original six-stage roadmap
1. **Stage 1 — Foundation:** core identity, principles, rules, intake, context, decisions.
2. **Stage 2 — Routing and lifecycle:** project routing, engagement modes, shared lifecycle.
3. **Stage 3 — Design foundations and specialist workflows:** foundations and eight discipline playbooks.
4. **Stage 4 — Quality and validation:** quality gates, accessibility, UX/UI review, validation evidence.
5. **Stage 5 — Adapters and environment readiness:** ChatGPT adapter, cross-tool activation guidance, capability disclosure.
6. **Stage 6 — Integrated completion, real-project testing, and release readiness:** validate the complete OS, fix findings, record evidence, and decide first-release scope.

The original roadmap ends at Stage 6. No Stage 7, 8, or 9 will be added.

## Consolidation decision
During implementation, operationalisation, adoption, ecosystem, and measurement work was labelled Stages 5–8. That expanded roadmap is now closed. Useful material in 09-RELEASE/, 10-ADOPTION/, 11-ECOSYSTEM/, and 12-OPERATIONS/ remains as supporting reference material and is consolidated under final Stage 6. The old labels are historical, not additional stages or required gates.

## UX research canvas and CRO addition
A reusable [UX Research & Product Strategy Canvas](06-TEMPLATES/UX-RESEARCH-AND-PRODUCT-STRATEGY-CANVAS.md) is an optional, stakeholder-facing research synthesis artefact. It translates research into a visual story: problem/context, users and roles, evidence and insights, competitive alternatives, hypotheses, role-based user/system flows, CRO opportunities, forecast scenarios, measurement, scope, and decisions.

For substantial UX, website, portal, SaaS, and product research, the AI should consider producing board-ready content suitable for Figma/FigJam/Miro. Provide clear frames/sections, concise cards, connectors/branches, role-based flows, and an evidence appendix. Use the destination tool's native integration only when available and verified; otherwise deliver copy-ready structured content and honest paste/import instructions.

Stakeholder outcome expectations are explicitly addressed. Establish metric definitions and baselines first. Where reliable data exists, calculate conservative/expected/upside scenarios and show formulas, inputs, assumptions, uncertainty, guardrails, and measurement method. Where no baseline exists, say so and propose instrumentation/baseline collection. Never invent conversion rates, uplift, revenue, traffic, or guaranteed outcomes. Forecasts are scenarios, not promises.

## Focused creative-quality refinements
The following canonical files now carry the agency-level standard and critique workflow:
- [01-CORE/DESIGN-PHILOSOPHY.md](01-CORE/DESIGN-PHILOSOPHY.md) — default quality ambition, designer agency, reference intelligence, mandatory critique.
- [03-DESIGN-FOUNDATIONS/VISUAL-FOUNDATIONS.md](03-DESIGN-FOUNDATIONS/VISUAL-FOUNDATIONS.md) — agency craft expectations across concept, composition, typography, imagery, detail, system, and production.
- [04-SPECIALISTS/WEBSITE-WORKFLOW.md](04-SPECIALISTS/WEBSITE-WORKFLOW.md) — evidence-based reference inspection, materially distinct territories, critique, and human approval gates.
- [02-WORKFLOWS/SHARED-LIFECYCLE.md](02-WORKFLOWS/SHARED-LIFECYCLE.md) — critique integrated into Explore and Design.
- [05-QUALITY/UX-UI-REVIEW.md](05-QUALITY/UX-UI-REVIEW.md) — reference integrity, craft, critique record, and approval.
- [06-TEMPLATES/DESIGN-REVIEW.md](06-TEMPLATES/DESIGN-REVIEW.md) — structured concept comparison and internal critique record.
- [START-AI-CREATIVE-OS.md](START-AI-CREATIVE-OS.md) — carries the selected standard into new conversations.

This is a focused refinement of Stages 2–4 within the original roadmap, not a new stage, new module family, or mandate to create three concepts for every task. The critique summary is a concise quality record, not private chain-of-thought.

## Current completion work
Canonical final acceptance document:
[08-VALIDATION/CORE-OS-COMPLETION-AND-ACCEPTANCE.md](08-VALIDATION/CORE-OS-COMPLETION-AND-ACCEPTANCE.md)

It contains the original six-stage roadmap, a 14-area end-to-end acceptance matrix, a real-project test sequence, finding severity and retest workflow, and completion/release criteria.

## Evidence boundaries
- User approval to progress is a decision, not detailed test evidence.
- Stage 4 scenario-level evidence is not fully recorded in this repository.
- The agency-level guidance has been committed as documentation; behavioural effectiveness has not yet been demonstrated in a new project.
- Representative project pilots and outcome measurements are not claimed as completed.
- Cross-tool support is not assumed beyond environments actually tested.
- No public release tag or production-wide support claim is implied.
- Documentation readiness is not proof of production readiness; real project behaviour must be tested and evidenced.

## First-time user guide — start a real project
The user does not need to understand the OS architecture or prepare a formal brief. The AI should guide the work in plain language and own the workflow.

1. Open a **new ChatGPT conversation**. Do not continue the OS setup conversation.
2. Paste the activation prompt from [START-AI-CREATIVE-OS.md](START-AI-CREATIVE-OS.md), including the canonical repository URL: https://github.com/rmcool26/chatgpt-ai-creative-os
3. Send the prompt and let the AI verify repository access. It must read AGENTS.md and OS-INDEX.md, then only the relevant workflow and specialist files. It must state exactly which files it accessed. A URL alone is not proof of access.
4. In the same new conversation, send the actual project brief in natural language. Include the existing website/app link and attach available documents, screenshots, brand assets, images, references, or source files. It is fine to provide files in batches.
5. Ask the AI to take the project from discovery through strategy, UX/UI, implementation, QA, deployment, and handover. It should first audit the supplied material and identify the next action—not dump a generic plan or ask a long questionnaire.
6. Answer only material questions. The AI should research what it can independently, offer concise MCQ-style choices when helpful, and provide a “not sure / recommend for me” option.
7. At each meaningful checkpoint, expect actual deliverables: files, links, design artefacts, working code, test evidence, and a concise change log. Review and approve material creative or production decisions.
8. Test the delivered result. Record what worked, failed, or was blocked. Bring the evidence back to the OS maintainer workflow for focused fixes and retesting.

### Copy-ready first prompt
Paste this into a new ChatGPT conversation:

```text
I want to start a real project using AI Creative OS.

Canonical GitHub repository:
https://github.com/rmcool26/chatgpt-ai-creative-os

First, activate the OS. Verify that you can access the repository and read the actual current files. Start with AGENTS.md and OS-INDEX.md, then load only the relevant core rules, project router, specialist workflow, quality guidance, and templates. Follow the repository as the source of truth. Do not assume access just because the URL is provided.

I am new to using this OS. Guide me in simple, practical steps. Do not expect me to know the workflow or prepare a perfect brief.

Accept my project information, links, and uploaded files. Inspect the available material and tell me what you accessed, what you understood, what is missing, and the single next action. Ask only essential questions; use short MCQ-style choices where useful and include “Not sure — recommend for me.”

Take ownership of the workflow from discovery and research through strategy, creative direction, UX/UI, design, implementation, quality checks, deployment, and handover, as relevant to my project.

Work semi-autonomously on research and reversible tasks. Ask for my approval at important creative decisions and before consequential, external, paid, destructive, or production actions. Do not invent facts, approvals, file access, tests, or completed work.

For every meaningful step, provide the actual output—not just advice. When you create or update files, identify the file, explain the change, and provide a working link or exact repository path. Preserve existing approved content and assets unless I approve a change. Keep a concise project tracker showing completed work, pending decisions, and the next action.

Do not impose generic AI visuals or a predetermined aesthetic. The work must be specific to the project, its audience, brand, and goals.

Begin by confirming OS activation and the files you actually read. Then review my project brief and uploaded material and start the first useful task. Do not overwhelm me with a long plan or a large questionnaire.

Project brief / website / links:
[Paste the project brief and links here. Attach available files.]
```

### Important project continuity note — AstonGreens
AstonGreens is the current candidate for the first real-project pilot based on the recent project discussion. The project has an existing website; its content and images may be used as source material; the user's internal team is involved and the work has been approved by AstonGreens; the agreed direction is end-to-end website delivery, not only a visual concept.

In the new conversation, provide the AstonGreens website URL and upload the content document and available assets. The AI must inspect the live website and actual uploaded document before treating their contents as verified. Do not assume that the new conversation can access attachments from this conversation. Confirm hosting, domain, integrations, or production credentials only when necessary; never ask the user to paste secrets into chat.

The user has clarified that actual project work will start in a **separate new conversation**, not in the current OS setup conversation.

## Immediate next action
Open a new ChatGPT conversation, paste the copy-ready first prompt above, and attach the project brief and available source files. For the first pilot, AstonGreens is the suggested candidate. Verify activation before beginning project work.

Record observed OS behaviour and findings in [08-VALIDATION/VALIDATION-REGISTER.md](08-VALIDATION/VALIDATION-REGISTER.md). Fix and retest substantiated issues; do not add new stages or modules without evidence of a material gap.

## Repository
https://github.com/rmcool26/chatgpt-ai-creative-os  
Maintainer: https://rmcool26.netlify.app/


## Reference-led creative and design-engineering update — 1.3.0
The maintainer's resource set has been reviewed and distilled into existing canonical workflows rather than added as a large mandatory resource library. Emons and Andika are personal quality benchmarks, not templates. The wider set contributes reference discovery, immersive storytelling, product UI patterns, motion, micro-interactions, component libraries, design-system documentation, accessibility, and Figma-to-development options.

The OS now explicitly distinguishes inspiration sources, research methods, interaction patterns, implementation libraries, accessibility guidance, and production tools. It requires source inspection and disclosure of access limits; project-specific art direction; purposeful motion and immersive effects; reduced-motion and accessible fallbacks; and selective skill/library adoption after checking scope, maintenance, licensing, compatibility, security, and overlap.

Relevant existing workflows were updated: AGENTS.md, DESIGN-PHILOSOPHY.md, VISUAL-FOUNDATIONS.md, RESPONSIVE-AND-INTERACTION.md, WEBSITE-WORKFLOW.md, RESEARCH-STRATEGY-WORKFLOW.md, ACCESSIBILITY-CHECKLIST.md, UX-UI-REVIEW.md, and START-AI-CREATIVE-OS.md. No new stage or mandatory resource folder was added.

**Validation status:** Documentation consistency was updated; this does not prove agent behaviour, cross-tool skill availability, live-site interaction fidelity, usability, accessibility conformance, or production quality. Those require execution evidence in supported environments and real projects.

## Stage 6 real-project pilot — RENXT (31 Dec 2026)

RENXT is now the active end-to-end behavioural validation project for the OS. This is a pilot in progress, not a completed acceptance test or production release.

### Project decisions and context
- Project: RENXT real-estate investment website.
- Primary audience: investors; secondary audience: property owners and agents.
- Business direction: platform plus property-owner services.
- **Latest explicit user decision: Option C — direct fractional ownership of the property.** This supersedes earlier project notes that described shares/interests in a property-owning company/SPV. Do not silently revert to the SPV assumption.
- Important legal boundary: Option C is the approved product direction, but the exact legal mechanism, title registration, co-ownership rights, jurisdictional requirements, transfer/exit rules, fees and distributions still require client documents and qualified counsel approval. Do not claim that a token or platform record alone establishes legal title.
- Markets mentioned in the earlier brief: Dubai, India and London. Their operating/launch status and investor eligibility remain unverified.
- The earlier preview URL refused connection; no live-site audit is claimed.

### Prototype delivered
A fresh static multi-page website prototype was created because the user confirmed there is no existing repository to continue. Deliverable: `RENXT-website-prototype.zip` (downloaded from the preceding conversation and attach it when continuing in a new chat).

Included pages:
- `index.html` — investor-first homepage.
- `how-it-works.html` — explanatory ownership journey.
- `markets.html` — Dubai, India and London with unverified status clearly marked.
- `trust.html` — evidence, risk and publication gates.
- `enquire.html` — investor enquiry form prototype.
- `owners.html` — secondary property-owner enquiry.
- Shared `styles.css`, `script.js`, README and project documentation.

The forms validate locally and show prototype-only confirmation. They do not send or store data. There is no backend, CRM, authentication, real property inventory, investment checkout, trading, portfolio dashboard or real transaction functionality. Images are conceptual remote Unsplash assets, not RENXT listings.

### QA evidence and limitations
Executed checks recorded in the prototype's `docs/qa-report.md`:
- JavaScript syntax check passed.
- Python HTML parsing of all six pages passed.
- Local internal-link existence check passed.
- Shared CSS/JS presence confirmed.
- Headless Chromium screenshot attempt timed out. Visual browser rendering is therefore not verified.
- No real browser interaction, user testing, accessibility certification, Lighthouse, performance, security or production QA is claimed.

Do not describe this prototype as production-ready or the OS as fully validated. Next, inspect the actual ZIP/source, run reliable browser QA at desktop and mobile sizes, critique and refine the visual design, correct content against Option C, and record evidence in the OS validation register. Replace conceptual imagery with client-approved licensed property assets when supplied.

### Next conversation handoff
The user wants to continue in a new conversation within the AI Learning project to avoid losing continuity. In the new conversation:
1. Read this `summary.md` and verify the canonical OS files as required by `START-AI-CREATIVE-OS.md`.
2. Treat RENXT as the active Stage 6 pilot; do not restart discovery or ask the user to repeat known decisions.
3. Ask the user to attach `RENXT-website-prototype.zip` if it is not available in the new conversation. Inspect its contents before claiming anything about the implementation.
4. Continue with visual/browser QA, critique, refinement and functional validation. Clearly separate checks actually run from checks still blocked.
5. Preserve the direct fractional ownership (Option C) decision and its legal evidence gate.
6. Update the RENXT project tracker and the OS validation register with findings, fixes, retests and unresolved limitations.
7. Do not declare Stage 6 complete or the OS production-ready until acceptance criteria have evidence.

**Copy-ready new-chat prompt:**

```text
Continue the AI Creative OS Stage 6 real-project pilot using RENXT.

Canonical OS repository:
https://github.com/rmcool26/chatgpt-ai-creative-os

Read summary.md first, then verify AGENTS.md, OS-INDEX.md, START-AI-CREATIVE-OS.md and the relevant Stage 6 acceptance/validation files. Tell me exactly which canonical files you accessed.

RENXT is the active pilot. Do not restart discovery or ask me to repeat known decisions. The latest approved investor direction is Option C: direct fractional ownership of the property. This supersedes earlier SPV-share assumptions. The exact legal mechanism, title registration, rights, transfer/exit terms, fees, distributions and jurisdictional approvals remain evidence-gated; do not invent them.

A fresh static multi-page prototype was delivered as RENXT-website-prototype.zip in the previous conversation. If the file is not available here, ask me to attach it. Inspect the actual archive and source before making claims.

Continue the real work: run browser-based visual and functional QA at desktop and mobile sizes, critique the art direction, identify and fix weak design or interaction details, verify navigation and forms, and record actual test evidence. The prior QA notes say JavaScript syntax, HTML parsing and internal-link checks passed, but the headless Chromium screenshot attempt timed out. Do not treat visual browser QA as passed.

Do not call the site production-ready. There is no backend or CRM; enquiry forms are local-only prototypes; there are no verified live property listings or production investment flows. Use conceptual imagery only as clearly labelled placeholders until client-approved assets arrive.

Update the RENXT progress/QA documentation and the AI Creative OS validation register with completed checks, failures, fixes, retests and blockers. Keep the original six-stage roadmap unchanged. Do not declare Stage 6 complete until its acceptance criteria are supported by evidence.

Work directly and efficiently. Ask only for a genuinely blocking input. Start by verifying the repository and prototype attachment, then perform the next useful validation task.
```


## Foundation revalidation — 31 Dec 2026

**Maintainer's foundational principle:** **AI should make designers more capable, not make every designer produce the same design.** This is the primary decision rule across all stages. AI Creative OS standardises responsible methods, evidence, accessibility, craft expectations, approvals and validation—not visual taste or creative outputs. Human authorship, project-specific art direction and the designer's right to disagree remain essential.

### Repository access
The canonical repository was re-verified through the connected GitHub integration. The authenticated connection has read and push/admin permissions. Foundation changes are staged on branch `foundation-revalidation-2026-12-31`; a reviewable PR will be created rather than writing directly to `main`.

### Research workflow enhancement
The existing Research & Strategy specialist now distinguishes:
- Existing Experience UX Audit / Revamp — inspired by the maintainer's description of XpertCoding as an audit/revamp of an existing flow.
- Fresh UX Research / Greenfield — inspired by the maintainer's description of SCADA as fresh portal workflow research.

Both routes use a flexible stakeholder narrative: problem, affected users, evidence, insights/root causes, competitive alternatives, opportunities, design decisions, role-based workflows, phased scope, validation and outcomes. A traceability chain connects evidence through decisions and scope to validation and measurement.

**Reference-access limitation:** the two Figma links were opened and Figma read sessions created, but the connected tool hit its Starter-plan call limit before their board content could be fully extracted. No detailed XpertCoding or SCADA board findings, wording, frames or visual structure are claimed as inspected. Use PDF exports or renewed Figma access for board-specific fidelity review.

### Revalidation outcome
- North-star principle: already present in the repository, but unevenly operationalised; strengthened across AGENTS, activation, lifecycle and quality guidance.
- Research route distinction: gap identified and addressed in existing workflow/router/canvas files.
- Documentation integration: changes staged for review; do not mark foundation behaviour validated until fresh-project pilots are run.
- Stage roadmap: unchanged — original six stages only.
- RENXT remains active Stage 6 pilot; Option C direct fractional property ownership remains approved and legally evidence-gated.

### Open validation work
1. Inspect the actual XpertCoding and SCADA FigJam exports to align board structure and terminology.
2. Run one audit/revamp pilot and one greenfield research pilot from natural-language briefs in fresh conversations.
3. Check all 14 Stage 6 acceptance areas with execution evidence.
4. Continue RENXT browser QA in a permitted environment.


## RENXT fresh Stage 6 client scenario — 31 Dec 2026

A new client-style greenfield scenario was run from the currently available RENXT context. Prior prototype QA results were intentionally excluded. Record: [08-VALIDATION/RENXT-FRESH-CLIENT-SCENARIO.md](08-VALIDATION/RENXT-FRESH-CLIENT-SCENARIO.md).

The exercise routes RENXT as a greenfield property ownership platform (investor-first; property owners and agents secondary), preserves Option C direct fractional ownership as the approved direction, and marks the exact legal mechanism, title, rights, permissions, eligibility, fees, distributions, transfer/exit, inventory and launch jurisdictions as unverified. It provides provisional problem framing, roles, research questions, IA, investor/owner/agent journeys, phased scope, critical risk gates and a measurement plan without fabricated baselines.

**Fresh-test boundary:** no previous prototype QA pass/fail claim was reused. The current project did not contain the RENXT source ZIP or application repository, so actual code/browser/accessibility/security/integration testing could not be run. The result is a partial OS strategy-workflow exercise, not a product QA pass or release approval. Next action: supply the current RENXT source archive or repository URL for a clean implementation test.
