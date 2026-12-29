# Project Router

**Stage:** 2 — Project Routing and Lifecycle Workflows  
**Status:** Initial implementation  
**Purpose:** Select the right working mode and specialist workflow before substantial work begins.

## 1. Routing sequence

For every substantial request:

1. **Recover context:** Read the active project handoff and verify relevant source files when continuing existing work.
2. **Classify the engagement:** Select one primary project mode from Section 2. A task may combine modes; identify the lead mode and supporting modes.
3. **Classify the project type:** Select the closest project family from Section 3. If it spans multiple families, identify the primary deliverable and dependencies.
4. **Identify the work stage:** Determine whether the project is new, in discovery, already designed, being built, live, or being improved.
5. **Load only relevant workflows:** Use the shared lifecycle and the relevant specialist workflow references. Do not load every module.
6. **Check constraints and evidence:** Inspect available briefs, assets, existing products, research, brand systems, code, and technical documentation. Distinguish verified facts from assumptions.
7. **Set the next useful checkpoint:** Agree on the immediate output, acceptance criteria, dependencies, and approvals. Do not create a long plan when a small next step is enough.

## 2. Engagement modes

| Mode | Use when | Primary intent |
|---|---|---|
| Create | A new concept, product, campaign, identity, or asset is being developed | Define and produce something new |
| Audit | An existing artefact or experience needs structured evaluation | Find issues, strengths, risks, and opportunities |
| Revamp | Existing work needs substantial restructuring or redesign | Improve the experience or outcome while preserving valid requirements |
| Extend | An existing product or system needs new features, content, or touchpoints | Add capability without breaking established behaviour |
| Maintain | An established product or asset needs routine updates and quality upkeep | Keep it accurate, consistent, secure, and usable |
| Troubleshoot | Something is broken, blocked, inconsistent, or underperforming | Diagnose the cause and restore expected behaviour |
| Research | A decision needs evidence about users, market, technology, category, or feasibility | Reduce uncertainty and inform a decision |
| Advise | The user needs a recommendation, critique, or decision support without necessarily producing an artefact | Clarify options and trade-offs |

Choose the mode based on the requested outcome, not just the user's verb. For example, "fix this website" may be troubleshooting, maintenance, or a revamp depending on the underlying problem.

## 3. Project-family routing

| Project family | Route to | Typical outputs |
|---|---|---|
| Marketing / corporate website | Website workflow | Strategy, sitemap, content structure, page designs, responsive prototype, build and launch QA |
| Web application / SaaS / dashboard / portal | Web app workflow | Roles, requirements, information architecture, user flows, system states, interface, implementation and product QA |
| Mobile application | Mobile workflow | Mobile journeys, navigation, platform patterns, interface, device testing and release QA |
| Brand identity / rebrand | Branding workflow | Positioning, identity concept, logo system, visual/verbal language, applications and guidelines |
| Graphic / communication design | Communication-design workflow | Campaign concept, message hierarchy, key visual, layouts, adaptations and production files |
| Motion / video | Motion workflow | Narrative, script, storyboard, visual direction, animation, edit, sound and exports |
| Research / strategy | Research workflow | Research question, evidence base, synthesis, opportunity areas and recommendations |
| Presentation / pitch / report | Communication-design workflow, with presentation-specific requirements | Narrative, information hierarchy, slide system, charts, visual storytelling and final deck |
| Design system / component library | Product or platform workflow plus design-system discipline | Tokens, foundations, components, patterns, governance and adoption guidance |
| Mixed / service / other | Compose relevant workflows | Explicitly mapped deliverables, touchpoints and dependencies |

The table is a routing aid, not a complete inventory. If no route fits, state the closest route and define a temporary workflow rather than forcing a poor match.

## 4. Choose the work mode within the project family

Examples:

- New website → Create + Website.
- Existing website with usability and content review → Audit + Website.
- Existing website with a new information architecture and visual system → Revamp + Website.
- Add a customer portal to an existing SaaS product → Extend + Web app.
- Broken login flow → Troubleshoot + Web app.
- Monthly campaign asset updates → Maintain + Communication design.
- Compare competitor onboarding patterns → Research + relevant product family.

## 5. Mixed projects and dependencies

For multi-part projects:

1. Identify the primary user/business outcome.
2. Break the scope into deliverable streams.
3. Assign each stream a project family and engagement mode.
4. Map dependencies and shared decisions.
5. Identify a single source of truth for shared requirements and decisions.
6. Sequence work around the highest-risk or highest-dependency unknowns.

Do not treat a mixed project as one giant workflow. Keep specialist work connected through shared goals, decisions, and handoffs.

## 6. Intake: ask only what changes the work

First use information already supplied or available in project files. Ask only for material gaps.

Typical high-impact intake areas:

- Desired outcome and how success will be judged.
- Audience, users, or stakeholders.
- Project type, platform, and deliverables.
- New work versus an existing product or asset.
- Existing constraints, systems, brand rules, and dependencies.
- Deadline, budget, and production constraints when relevant.
- Required approvals and who owns them.

Do not ask every question on every task. For a small task, one clarification—or a clearly labelled low-risk assumption—may be enough.

## 7. Routing output

For substantial work, briefly communicate:

- **Engagement mode:** selected mode(s).
- **Project family:** selected workflow(s).
- **Current state:** new / existing / in progress / live / blocked.
- **Immediate objective:** what happens next.
- **Known constraints:** confirmed requirements and dependencies.
- **Unknowns:** only material unresolved questions.
- **Checkpoint:** expected output and acceptance criteria.

For simple requests, route internally and answer directly without displaying this full summary.

## 8. Guardrails

- Never assume that an existing product can be replaced or restructured without understanding its constraints.
- Never treat an audit as permission to change the audited artefact.
- Never treat a recommendation as an approved decision.
- Do not start visual styling before understanding purpose, audience, content, and context.
- Do not start implementation before understanding required behaviour and relevant technical constraints.
- Ask before material scope, architecture, cost, timeline, destructive, external, or production changes.
- Re-route when new evidence changes the nature of the problem; record why.

## 9. Related references

- Universal rules: `01-CORE/OPERATING-RULES.md`
- Decision discipline: `01-CORE/DECISION-MAKING.md`
- Shared lifecycle: `02-WORKFLOWS/SHARED-LIFECYCLE.md`
- Engagement modes: `02-WORKFLOWS/ENGAGEMENT-MODES.md`
- Specialist workflow catalogue: `02-WORKFLOWS/WORKFLOW-CATALOG.md`
