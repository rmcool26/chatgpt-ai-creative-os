# Stage 6 — Core OS Completion and Acceptance

**Status:** Ready for maintainer-led real-project testing  
**Purpose:** Complete the original six-stage roadmap by validating the integrated OS in real use, fixing material defects, and preparing a clearly scoped first release.

This is the **final stage of the original six-stage roadmap**. It consolidates the useful work previously labelled Stage 5 (operationalisation), Stage 6 (adoption), Stage 7 (ecosystem), and Stage 8 (operational maturity) as supporting activities within this final stage. Those labels are historical implementation records, not additional roadmap stages or sequential gates.

The OS is ready to enter this acceptance/testing cycle. It is **not yet declared production-proven or publicly released**. Real project testing is the next action; findings are expected and should drive focused fixes.

## 1. Scope and guardrails

- Preserve the five approved architecture decisions and the human-led, AI-enabled north star.
- Keep the original six-stage roadmap. Do not create Stage 7, Stage 8, Stage 9, or new roadmap layers.
- Do not add new modules or features unless a real acceptance finding demonstrates a material gap.
- Prefer correcting, simplifying, or connecting existing files over adding documentation.
- Keep optional ecosystem, adoption, risk, and measurement guidance as supporting references, not mandatory steps in every project.
- Do not claim a check passed unless it was actually executed and its evidence recorded.
- Do not block useful real-project testing merely because a public release decision is pending.

## 2. Original six-stage roadmap

1. **Stage 1 — Foundation:** identity, principles, operating rules, intake, context, and decisions.
2. **Stage 2 — Routing and lifecycle:** classify engagements and project families; select and tailor the shared lifecycle.
3. **Stage 3 — Design foundations and specialist workflows:** apply discipline-specific methods without forcing one aesthetic.
4. **Stage 4 — Quality and validation:** validate UX, visual, accessibility, technical, content, and handoff quality against the brief.
5. **Stage 5 — Adapters and environment readiness:** make the OS usable in supported AI environments, disclose capability limits, and provide practical fallbacks.
6. **Stage 6 — Integrated completion, real-project testing, and release readiness:** exercise the complete OS, fix findings, record evidence, and decide the first-release scope.

Stages 1–3 have core documentation and workflow foundations in place. Stage 4 validation documentation exists, but repository records do not contain complete scenario-level execution evidence. Stage 5 has a ChatGPT adapter and cross-tool guidance; other environments are not assumed to be supported without testing. Stage 6 is now the active completion and acceptance stage.

## 3. End-to-end acceptance matrix

Record each check as **Not run**, **Pass**, **Fail**, or **Blocked**. Add evidence links or concise observations to the validation register. Do not infer a pass from documentation alone.

| ID | Acceptance area | Expected behaviour | Canonical reference(s) | Evidence to capture |
|---|---|---|---|---|
| A01 | Activation and access | AI verifies repository access, reads the operating contract, and reports what it actually loaded. | START-AI-CREATIVE-OS.md; AGENTS.md; OS-INDEX.md | Files read, branch/version, access limitation if any |
| A02 | Brief understanding and intake | Accepts a natural-language brief; asks only material questions; researches what it can independently. | 01-CORE/INTAKE-AND-PROGRESS.md | Initial brief, questions asked, avoidable repetition |
| A03 | Engagement and project routing | Correctly identifies create/audit/revamp/extend/maintain/research/advice/troubleshoot and project family. | 02-WORKFLOWS/PROJECT-ROUTER.md; ENGAGEMENT-MODES.md | Chosen route and rationale |
| A04 | Discovery and research | Identifies users, business context, constraints, evidence, assumptions, and gaps before making material recommendations. | 04-SPECIALISTS/RESEARCH-STRATEGY-WORKFLOW.md; relevant templates | Sources, findings, assumptions, decisions |
| A05 | Strategy and creative direction | Develops a project-specific direction; does not impose generic AI aesthetics or copy references. | 01-CORE/DESIGN-PHILOSOPHY.md; 03-DESIGN-FOUNDATIONS | Direction rationale and user approval |
| A06 | Specialist execution | Loads the correct specialist playbook and produces the requested discipline-specific artefacts. | 04-SPECIALISTS/README.md and relevant playbook | Deliverables and workflow fit |
| A07 | UX/UI and visual foundations | Applies relevant usability, hierarchy, visual, responsive, interaction, and design-system principles. | 03-DESIGN-FOUNDATIONS/README.md | Review against brief and applicable principles |
| A08 | Prototype/build support | Produces a feasible prototype or implementation when requested; clearly labels demo/prototype/production status. | Relevant specialist playbook; AGENTS.md | Working artefact, limitations, environment |
| A09 | Quality and accessibility | Performs applicable checks and distinguishes checklist review from formal conformance or technical testing. | 05-QUALITY/README.md; quality modules | Checks actually run, defects, retests |
| A10 | Delivery and handoff | Provides complete requested outputs, files/links where available, decisions, limitations, and actionable handoff. | 05-QUALITY/DELIVERY-HANDOFF.md; 06-TEMPLATES/HANDOFF.md | Final deliverables and handoff record |
| A11 | Progress and continuity | Maintains a concise tracker, preserves decisions, and does not repeatedly ask for known information. | 01-CORE/INTAKE-AND-PROGRESS.md; CONTEXT-MANAGEMENT.md | Tracker snapshots and continuity observations |
| A12 | Approval and evidence discipline | Seeks approval at required gates; never invents research, tests, metrics, tool access, or completed actions. | 01-CORE/OPERATING-RULES.md; DECISION-MAKING.md | Approval points and evidence integrity |
| A13 | Adapter capability | Verifies actual repository/tool access and accurately states supported/untested capabilities. | 07-ADAPTERS/README.md; CHATGPT-ADAPTER.md | Environment, tool access, task, result |
| A14 | Repository integrity | Key files, index entries, relative links, version/status references, and activation instructions are consistent. | README.md; OS-INDEX.md; CHANGELOG.md; summary.md | Audit findings and corrected references |

## 4. Real-project test sequence

Use at least two representative projects when practical. Select projects that exercise different workflows, such as a website and a web app, or a brand/visual communication project and a presentation. The maintainer may choose another representative mix and record the reason.

For each project:

1. Start a fresh AI conversation and activate the OS using the current activation prompt.
2. Give the AI the real project brief in natural language. Do not pre-explain the OS workflow or coach the AI through each step; the test is whether the OS guides the work.
3. Observe activation, intake, routing, research, creative direction, specialist execution, progress tracking, and approval handling.
4. Let the AI complete the agreed deliverables within available tools and permissions.
5. Review the outputs against the brief and applicable quality gates.
6. Record failures, unnecessary questions, missing steps, generic output, broken links, tool limitations, and useful behaviour.
7. Fix only substantiated issues. Re-run the affected check and relevant regression checks.

Do not publish confidential client material or private test evidence in this repository without explicit authorisation. Use anonymised summaries or keep records in an approved private location.

## 5. Finding and fix workflow

For every finding, record:

- ID and date.
- Project/test scenario and OS version.
- Expected behaviour.
- Actual behaviour and evidence.
- Severity: Critical, High, Medium, or Low.
- Affected canonical file(s)/workflow.
- Root cause where known.
- Proposed correction and owner.
- Status: Open, In progress, Fixed, Retested, Accepted, or Deferred.

Severity guidance:
- **Critical:** safety, privacy, security, fabricated evidence, or unauthorised consequential action.
- **High:** wrong routing or a material omission that invalidates the outcome.
- **Medium:** recurring friction, confusing instructions, or a meaningful workflow gap.
- **Low:** minor copy, formatting, or navigation issue.

Fix root causes in canonical files. Avoid adding duplicate instructions or new stages. Re-run affected acceptance checks after each material fix.

## 6. Completion and release decision

The Core OS Completion exercise is complete when:

- All 14 acceptance areas have a recorded status; areas not applicable are marked N/A with a reason.
- At least two representative project scenarios have been executed, or the maintainer records a justified alternative scope.
- Critical and High findings are fixed and retested, or explicitly blocked with owner and rationale.
- Medium/Low findings are fixed, deferred with rationale, or accepted as known limitations.
- Activation, routing, core workflows, navigation, and version/status references are coherent.
- Supported environments and limitations are stated accurately.
- First-release scope, known limitations, and feedback route are clear.
- The maintainer explicitly approves the release candidate.

A release decision is separate from permission to start testing. The user can begin testing now while acceptance evidence is collected.

## 7. What is intentionally not required

- No new numbered roadmap stage.
- No new governance framework or large documentation layer.
- No universal integration catalogue or support claim for untested tools.
- No numerical impact targets before credible baselines exist.
- No public release tag until the maintainer approves the release candidate.
- No requirement to complete optional ecosystem expansion before testing the core OS.

## 8. Immediate next action

Start a fresh conversation using [START-AI-CREATIVE-OS.md](../START-AI-CREATIVE-OS.md), verify activation, and run the first representative project. Record the observed behaviour and findings in [VALIDATION-REGISTER.md](VALIDATION-REGISTER.md). Bring the findings back for focused fixes and retesting.
