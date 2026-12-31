# UX/UI Review Checklist

## Review setup
Record project, audience, primary task, platform, version, review scope, reviewer, date, and evidence available. State whether this is a heuristic review, design review, implementation QA, accessibility evaluation, or user test. Do not blend these methods or imply one was performed when it was not.

## Problem and context
- Is the user group and primary task clear?
- Does the design support the business outcome without undermining user needs?
- Are requirements, assumptions, and stakeholder preferences distinguishable?
- Are important constraints and dependencies represented?

## Reference and concept integrity
- Were supplied references actually inspected? Are URLs, pages, viewport, access date, evidence, and limitations recorded?
- Are observations separated from interpretation and recommendations?
- Does the design learn from references without copying protected expression?
- Are concept directions genuinely distinct in proposition, composition, information hierarchy, and interaction—not just surface styling?
- Is the selected direction supported by rationale and human approval?

## Structure and content
- Is information architecture understandable?
- Are labels, headings, and content specific to the audience?
- Are important actions and information easy to find?
- Are real content lengths, data ranges, and edge cases represented?
- Are empty, loading, error, success, and permission states covered where relevant?
- Are content claims accurate and approved?

## Interaction and task completion
- Can users understand what each action does?
- Are feedback, validation, errors, and recovery clear?
- Are destructive or consequential actions protected appropriately?
- Is entered information preserved when possible?
- Are keyboard, touch, pointer, and assistive technology considered?
- Are focus order and focus visibility logical?
- Are there unnecessary steps, repeated inputs, or dead ends?

## Visual quality and agency-level craft
- Is there a clear, project-specific creative idea and point of view?
- Are composition, grid, alignment, spacing, density, and page rhythm deliberate?
- Are typography, hierarchy, line breaks, and readability resolved?
- Are imagery, crops, art direction, asset provenance, and licensing appropriate?
- Are visual details, components, states, and interactions coherent and purposeful?
- Does the work avoid interchangeable AI patterns unless justified by evidence?
- Does each concept or key screen demonstrate sufficient fidelity to judge the idea?
- Has mandatory internal critique identified and corrected weak or generic areas before presentation?
- Would the work withstand review by a demanding senior designer or agency creative director?

## Motion and visual-system review
- Does motion communicate state, hierarchy, or narrative rather than decorate by default?
- Are timing, easing, sequencing, interruption, and reduced-motion behaviour intentional?
- Do cinematic backgrounds, 3D, parallax, and large media assets preserve readability, accessibility, and performance?
- Are interactive primitives and third-party libraries checked for semantics, keyboard behaviour, focus, licensing, dependencies, and maintenance?
- Is the experience still coherent when effects fail, media is unavailable, or motion is disabled?

## Responsive and technical
- Does the layout adapt to available space rather than merely shrink?
- Are zoom, text resizing, orientation, and long content considered?
- Are performance, maintainability, and implementation constraints understood?
- Have realistic devices, browsers, content, and assistive technology been tested where applicable?

## Internal critique record
Before presenting substantial creative work, record concise findings (not private chain-of-thought):
- Strongest aspect:
- Weakest aspect found:
- Generic or unsupported choices removed:
- Craft improvements made:
- Remaining limitations:
- Ready to present? Yes / No, with reason.

If not ready, refine before presenting or clearly label the work as an early exploration, not an agency-level concept.

## Review method and findings
For each finding record:
| Severity | Evidence / location | User or business impact | Recommendation | Owner | Status / retest |
|---|---|---|---|---|---|

Prioritise as blocker, high, medium, or low. State whether evidence came from inspection, automated tooling, implementation testing, or user research. Do not report a heuristic review as usability testing, or a visual mockup review as functional QA.

## Decision
Approve / revise / hold.

- Decision owner:
- Date:
- Conditions:
- Unresolved risks:
- Evidence still required:

Human approval is required at the agreed creative direction gate. Approval does not prove usability or accessibility.


## Research-to-design traceability review

For substantial product or UX work, verify:
- The lead research route fits an existing product audit, greenfield discovery, or clearly justified combination.
- Current-state evidence (for audits) or problem/need evidence (for greenfield) is visible.
- Each material finding identifies who is affected and its evidence source/method.
- Findings, insights/root causes, opportunities, design decisions, scope items, and validation measures link to one another.
- Competitor analysis is based on inspected evidence and includes alternatives/workarounds where relevant.
- Phases identify user outcomes, dependencies, exclusions, acceptance criteria, and decision owners.
- Expected outcomes are not presented as measured results; baseline gaps and assumptions are explicit.
- The research canvas tells a clear stakeholder story without forcing irrelevant sections or invented content.
