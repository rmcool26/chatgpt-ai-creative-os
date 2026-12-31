# Design Systems

## Purpose
Create a shared product language and implementation consistency without turning the system into a creative straightjacket. A design system should solve recurring product needs; it is not a requirement to build a component library for every project.

## 1. Decide whether a system is needed
Assess product scale, number of surfaces, team size, repeated patterns, release cadence, accessibility risk, and maintenance capacity. For a small one-off deliverable, a documented set of styles and reusable assets may be more appropriate than a full system.

Audit existing UI, code, brand rules, components, dependencies, and user pain before proposing a replacement.

## 2. System layers
1. **Principles and governance:** purpose, design values, ownership, contribution, and decision rights.
2. **Foundations and tokens:** colour roles, typography, spacing, sizing, radius, elevation, motion, and breakpoints where useful.
3. **Components:** anatomy, variants, states, behaviour, accessibility, and content guidance.
4. **Patterns:** task-level compositions and flows made from components.
5. **Templates:** repeatable page or screen structures where they genuinely help.
6. **Guidance and examples:** usage rules, do/don't examples, code references, and migration notes.

## 3. Token practice
- Use semantic names that describe purpose, not only raw appearance (for example, text-primary rather than blue-900).
- Separate primitive values from semantic tokens when scale and theming justify it.
- Define relationships and fallback behaviour for themes and modes.
- Keep tokens traceable between design files and implementation.
- Avoid tokenising every one-off value without a real reuse or governance need.
- Document contrast intent and usage restrictions for semantic colours.

## 4. Component specification
For each component document:
- Name, purpose, and user problem it supports.
- When to use and when not to use.
- Anatomy and semantic structure.
- Variants, properties, and default behaviour.
- Interaction states and state transitions.
- Responsive behaviour and content limits.
- Keyboard, focus, accessible name, role, and assistive-technology behaviour.
- Content, validation, and error guidance.
- Design reference and implementation reference.
- Known limitations, examples, and owner.

A visual component without behaviour, state, and accessibility guidance is not a complete component specification.

## 5. Build and adoption process
1. Audit existing design and implementation.
2. Identify repeated needs and high-risk patterns.
3. Agree principles, foundations, naming, and governance.
4. Prioritise components by user impact, reuse, and implementation risk.
5. Design and implement in partnership; do not let design and code drift.
6. Test with real content, responsive conditions, keyboard, and assistive technology.
7. Document, version, publish, and communicate changes.
8. Monitor adoption, defects, user friction, and contribution needs.

## 6. Governance and change
Define system owner, decision rights, contribution process, review cadence, versioning, deprecation, migration expectations, and support channel. Breaking changes need impact assessment and migration guidance. Do not silently remove or rename shared tokens/components.

## 7. Measure usefulness
Useful signals may include adoption across eligible product areas, duplicate patterns, accessibility defects, implementation consistency, contribution turnaround, upgrade effort, and user task outcomes. Component count and library size are not success measures by themselves.

## 8. Exceptions
Permit justified product-specific exceptions. Record why the shared pattern does not fit, who accepted the exception, and whether it should inform a future system change. Reuse patterns when it reduces cognitive load or implementation cost; do not force sameness for its own sake.


## 9. Capability without aesthetic uniformity

The OS north star applies directly to design-system work: **AI should make designers more capable, not make every designer produce the same design.**

A design system should make repeated decisions safer, clearer, more accessible, and less expensive to maintain. It must not define one universal visual identity for unrelated products or erase a designer's authorship.

Keep three layers distinct:
- **Shared quality baseline:** accessibility, semantic structure, responsive behaviour, interaction states, content resilience, performance and implementation hygiene.
- **Product design language:** brand-specific tokens, typography, colour, imagery, motion, component expression and interaction character.
- **Project-specific creative direction:** the idea, story, audience response and distinctive choices that make this product recognisably itself.

Do not copy one project's tokens, component styling, layouts or motion into another project merely because they are available. Reuse a component only when its user purpose and behaviour fit; allow visual and structural variation where context requires it. Treat component libraries as capability multipliers, not as a mandate to make every product look alike.

For each project, record which foundations are inherited, which are adapted, and which are intentionally unique. The designer and product owner retain approval of the product's creative direction.
