# Quality Gates

## Purpose
Quality gates prevent avoidable failures and make readiness visible. Tailor the depth of review to project risk, scope, audience, and delivery context. A gate is not passed because an artefact exists; its criteria must be checked and evidence recorded.

## Gate 1 — Brief and scope
**Check**
- Objective, audience, user needs, deliverables, and exclusions are understood.
- Constraints, dependencies, stakeholders, decision owners, and approval boundaries are identified.
- Requirements are prioritised and acceptance criteria are observable.
- Assumptions and material unknowns are visible.

**Exit:** The team can state what is being solved, for whom, and how success and completion will be judged.

## Gate 2 — Evidence and definition
**Check**
- Research methods and sources are appropriate to the question.
- Material claims are traceable; source dates and limitations are recorded.
- User/business needs, content, workflows, and risks are understood.
- Conflicting evidence and unresolved questions are surfaced.
- Recommendations distinguish fact, inference, and assumption.

**Exit:** The problem and decision context are sufficiently understood to explore viable solutions.

## Gate 3 — Concept and design
**Check**
- Design rationale is traceable to the brief and evidence.
- Alternatives and trade-offs were considered where useful.
- Content, hierarchy, interaction, responsive behaviour, and relevant states are represented.
- Accessibility, inclusion, brand fit, and feasibility are addressed.
- Critical flows and edge cases are considered.
- Required stakeholders have approved the direction where approval is required.

**Exit:** The design is sufficiently specified to prototype, produce, or implement.

## Gate 4 — Prototype / build readiness
**Check**
- Critical paths and relevant states exist in the prototype or implementation.
- Acceptance criteria can be exercised.
- Design and implementation are compared; deviations are recorded.
- Dependencies, permissions, integrations, and data handling are understood.
- No unapproved scope change or destructive action has occurred.
- Test data and assets are authorised and appropriate.

**Exit:** The work is ready for meaningful validation against requirements.

## Gate 5 — Validation
**Check**
- Test scenarios map to acceptance criteria and risks.
- Methods, environment, sample, devices, and limitations are recorded.
- Findings include evidence, impact, severity, owner, and retest status.
- Accessibility, usability, responsive behaviour, content, and technical checks are included as applicable.
- Critical blockers are resolved or explicitly accepted by an authorised owner.
- Untested areas are labelled as not tested, not assumed to pass.

**Exit:** The solution meets agreed criteria within the tested scope, or remaining risks are explicitly accepted.

## Gate 6 — Delivery and release
**Check**
- Final deliverables, source files, versions, formats, and locations are verified.
- Documentation, dependencies, licences, ownership, and maintenance responsibilities are clear.
- QA evidence, known limitations, unresolved issues, and next steps are handed over.
- Required content, legal, stakeholder, and client approvals are recorded.
- Publication, production deployment, or external release has explicit approval.
- Rollback or recovery is defined where relevant.

**Exit:** The recipient can use, maintain, publish, or continue the work with the supplied handoff.

## Gate 7 — Measure and improve
**Check**
- Success measures and feedback sources are reviewed after real use where available.
- Outcomes are compared with the original intent.
- Defects, friction, and opportunities are prioritised.
- Improvements, maintenance, or closure decisions have owners.

**Exit:** Learning is recorded and the next action is clear.

## Severity guidance
- **Blocker:** prevents a critical task, creates serious security/privacy/safety risk, or makes release unacceptable.
- **High:** major task failure, material accessibility barrier, incorrect critical information, or significant business impact.
- **Medium:** meaningful friction or inconsistency with a viable workaround.
- **Low:** minor issue with limited impact.

Adjust labels to the project context and document the rationale. Severity is not a substitute for assessing user impact and exposure.

## Reporting format
Record: gate, criterion, item, method, environment, result, evidence, severity, owner, status, approval, and retest. Distinguish passed, failed, blocked, not applicable, and not tested. Never convert an AI visual inspection into a claim of user testing.
