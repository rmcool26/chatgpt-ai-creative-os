# Specialist Workflow Catalogue

**Stage:** 2 — Project Routing and Lifecycle Workflows  
**Status:** Routing map; detailed specialist modules are future work.

This catalogue routes work to the correct discipline. It does not claim that the detailed specialist playbooks are already implemented. Use the shared lifecycle and relevant core rules until a specialist module is available.

## Workflow map

| Workflow | Route when | Core activities to tailor | Main quality concerns |
|---|---|---|---|
| Marketing / corporate website | Public-facing website, campaign site, corporate site, landing page | Business and audience context, content/SEO, sitemap, page journeys, art direction, responsive design, build and launch | Clarity, conversion, content quality, SEO, accessibility, performance, responsive behaviour |
| Web application / SaaS | Portal, dashboard, internal tool, multi-role product, SaaS | Business process, roles/permissions, requirements, task analysis, IA, flows, data/system constraints, states, prototype/build | Task success, permissions, error/recovery states, data integrity, security, accessibility, maintainability |
| Mobile application | Native or cross-platform mobile product | Mobile use cases, platform conventions, navigation, journeys, native capabilities, device contexts, release | Touch usability, platform fit, permissions, offline/edge states, device coverage, accessibility |
| Branding / identity | New brand, rebrand, sub-brand, identity system | Discovery, positioning, audience, personality, verbal identity, creative territories, logo, identity system, applications | Strategic fit, distinctiveness, legibility, flexibility, consistency, licensing and production |
| Graphic / communication design | Campaigns, posters, banners, newsletters, event collateral, reports | Objective, audience/channel, message hierarchy, concept, art direction, layout, adaptation, production | Message clarity, hierarchy, brand fit, readability, channel/format, print/digital production |
| Motion / video | Explainers, films, reels, animation, UI motion | Objective, narrative, script, storyboard, visual direction, timing, animation, edit, sound, exports | Narrative clarity, pacing, continuity, legibility, sound, platform specs, accessibility |
| Research / strategy | Market, competitor, user, technology, or opportunity research | Question framing, method, source selection, evidence capture, synthesis, gaps, recommendations | Source quality, recency, bias, traceability, confidence, decision relevance |
| Presentation / report | Executive deck, pitch, training, internal communication, report | Narrative, audience, message hierarchy, slide/section structure, data storytelling, visual system, delivery | Story flow, accuracy, readability, consistency, accessibility, editability |
| Design system | Foundations, tokens, components, patterns, governance | Audit, principles, foundations, component inventory, variants/states, documentation, adoption | Accessibility, consistency, scalability, implementation parity, governance |

## Minimum workflow expectations

For every specialist workflow, define:

1. Trigger and scope.
2. Required inputs and access.
3. Key questions and assumptions.
4. Lifecycle activities and decision points.
5. Deliverables and acceptance criteria.
6. Discipline-specific quality gates.
7. Risks and approval boundaries.
8. Handoff and maintenance needs.
9. Evidence or standards relevant to the discipline.

## Current implementation boundary

Stage 2 implements:
- Project engagement-mode routing.
- Project-family routing.
- Shared lifecycle.
- Workflow selection and handoff logic.

Stage 2 does not yet implement full specialist playbooks, design-system foundations, detailed UX/UI standards, accessibility test procedures, or technical build playbooks. These should be developed and validated as separate modules after the router is reviewed.

## Adding a specialist workflow

Create a focused module under an appropriate `03-SPECIALISTS/` subfolder only when the workflow is sufficiently defined. Update this catalogue and `OS-INDEX.md` with its path, trigger, and scope. Avoid copying universal rules into each specialist file; link to the canonical source.
