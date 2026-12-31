# Project Router

**Stage:** 2 — Project Routing and Lifecycle Workflows
**Status:** Initial implementation; guided-intake rules added, validation pending
**Purpose:** Select the right working mode and specialist workflow before substantial work begins, while keeping the user's effort low and project status clear.

## 1. Routing sequence
For every substantial request:
1. Recover context from the current project handoff and verify relevant canonical sources.
2. Classify the lead engagement mode and any supporting modes.
3. Classify the project family and identify dependencies.
4. Determine the actual current lifecycle stage.
5. Load only relevant workflows and specialist references.
6. Inspect available briefs, assets, websites, research, brand rules, code, and technical documentation.
7. Separate verified facts, user/client requirements, decisions, assumptions, recommendations, and material unknowns.
8. Set the next useful checkpoint, expected output, acceptance criteria, and approval needs.

Do the routing internally for simple tasks; do not burden the user with an unnecessary process report.

## 2. Engagement modes
| Mode | Use when | Primary intent |
|---|---|---|
| Create | A new concept, product, campaign, identity, or asset is being developed | Define and produce something new |
| Audit | An existing artefact or experience needs structured evaluation | Find issues, strengths, risks, and opportunities |
| Revamp | Existing work needs substantial restructuring or redesign | Improve the experience while preserving valid requirements |
| Extend | An existing product or system needs new features, content, or touchpoints | Add capability without breaking established behaviour |
| Maintain | An established product or asset needs routine updates and quality upkeep | Keep it accurate, consistent, secure, and usable |
| Troubleshoot | Something is broken, blocked, inconsistent, or underperforming | Diagnose and restore expected behaviour |
| Research | A decision needs evidence about users, market, technology, category, or feasibility | Reduce uncertainty and inform a decision |
| Advise | The user needs a recommendation, critique, or decision support | Clarify options and trade-offs |

## 3. Project-family routing
| Project family | Route to | Typical outputs |
|---|---|---|
| Marketing / corporate website | Website workflow | Strategy, sitemap, content structure, page designs, responsive prototype, build and launch QA |
| Web application / SaaS / dashboard / portal | Web app workflow | Roles, requirements, IA, user flows, states, interface, implementation and product QA |
| Mobile application | Mobile workflow | Mobile journeys, navigation, platform patterns, interface, device testing and release QA |
| Brand identity / rebrand | Branding workflow | Positioning, identity concept, logo system, visual/verbal language, applications and guidelines |
| Graphic / communication design | Communication-design workflow | Campaign concept, message hierarchy, key visual, layouts, adaptations and production files |
| Motion / video | Motion workflow | Narrative, script, storyboard, visual direction, animation, edit, sound and exports |
| Research / strategy | Research workflow | Research question, evidence base, synthesis, opportunity areas and recommendations |
| Presentation / report | `04-SPECIALISTS/PRESENTATION-REPORT-WORKFLOW.md` | Narrative, hierarchy, slide system, charts, visual storytelling, editable deck/report and handoff |
| Design system / component library | `03-DESIGN-FOUNDATIONS/DESIGN-SYSTEMS.md`, combined with the relevant product/platform workflow | Tokens, foundations, components, patterns, governance and adoption guidance |
| Mixed / service / other | Compose relevant workflows | Explicitly mapped deliverables, touchpoints and dependencies |

If no route fits, state the closest route and define a temporary workflow rather than forcing a poor match.

## 4. Guided intake: three rounds by default
The AI should manage discovery, not turn the user into a project manager. Follow 01-CORE/INTAKE-AND-PROGRESS.md.

**Round 1 — Basic brief:** Collect only essentials not already supplied: desired outcome, audience, project/deliverable, known platform or market, and major constraints. Use a compact MCQ/multi-select interaction when it makes answering easier. Include "Other", "Not sure / recommend", "Not decided", and "AI can research" where relevant. Permit partial answers.

**Round 2 — AI-led investigation:** Research and inspect available websites, documents, assets, existing systems, competitors, and context. Do not ask the user to provide facts the AI can reasonably verify. Record evidence, gaps, conflicts, and assumptions.

**Round 3 — Consolidated confirmation:** Present a concise understanding, proposed scope, evidence-backed findings, assumptions, and only material questions requiring user/client knowledge or approval. Ask for corrections/approval in one consolidated checkpoint where practical.

These are default interaction rounds, not a hard limit on specialist work. Add a follow-up only when new evidence creates a genuinely material question. Explain why it matters. Do not re-open answered discovery topics without a clear reason.

## 5. Question design
- Prefer concise MCQs for simple categorical choices and multi-select for multiple valid answers.
- Explicitly say "choose one" or "select all that apply".
- Offer "All of the above" only if options are exhaustive and logically compatible.
- Offer "Other", "Not sure / recommend for me", "Not decided yet", and "Please research this" where useful.
- Do not use MCQ for nuanced explanations, sensitive issues, or decisions where options would bias or constrain the user.
- Ask one short follow-up only if an answer materially changes scope, risk, feasibility, cost, or direction.
- Never ask users to repeat information already provided, in the repository, or in accessible project artefacts.
- If the user is inexperienced, explain unfamiliar terms briefly and recommend a sensible default instead of expecting them to know the process.

## 6. Routing output and project status
For substantial work, briefly show engagement mode and project family; current lifecycle stage and status; immediate objective and next checkpoint; confirmed constraints and material unknowns; expected output and approval needed.

Maintain the project tracker described in 01-CORE/INTAKE-AND-PROGRESS.md. Update it at setup and meaningful milestones, stage changes, blockers, or approvals. Distinguish work completed from approval pending. Do not mark a stage complete without its exit criteria.

## 7. Guardrails
- Never assume an existing product can be replaced or restructured without understanding its constraints.
- Never treat an audit as permission to change the audited artefact.
- Never treat a recommendation as an approved decision.
- Do not start visual styling before understanding purpose, audience, content, and context.
- Do not start implementation before understanding required behaviour and relevant technical constraints.
- Ask before material scope, architecture, cost, timeline, destructive, external, or production changes.
- Re-route when new evidence changes the nature of the problem; record why.

## 8. Related references
- Universal rules: 01-CORE/OPERATING-RULES.md
- Intake and progress: 01-CORE/INTAKE-AND-PROGRESS.md
- Decision discipline: 01-CORE/DECISION-MAKING.md
- Shared lifecycle: 02-WORKFLOWS/SHARED-LIFECYCLE.md
- Engagement modes: 02-WORKFLOWS/ENGAGEMENT-MODES.md
- Specialist workflow catalogue: 02-WORKFLOWS/WORKFLOW-CATALOG.md


## Research route selection

When the project includes substantial research, classify both the lead engagement mode and the product's current state:

- **Existing experience / redesign / audit:** route to the Existing Experience UX Audit / Revamp route in [RESEARCH-STRATEGY-WORKFLOW.md](../04-SPECIALISTS/RESEARCH-STRATEGY-WORKFLOW.md).
- **New product / workflow / service / portal:** route to the Fresh UX Research / Greenfield route in the same workflow.
- **Mixed project:** use both in sequence or in parallel only where the questions are independent; first establish what exists, then research unmet needs and future opportunities.

Do not route solely from the words “UX research.” Recover existing project context and assets before asking. Ask one clarifying question only when the current product state materially changes the research method and cannot be inferred from available evidence.
