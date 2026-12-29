# Delivery and Handoff

## Purpose
A handoff is complete when the recipient can understand what was produced, where it is, how to use or continue it, what was tested, and what remains unresolved.

## Required handoff information
Include the relevant items:
- Project objective, audience, scope, current status, and acceptance status.
- Final approved deliverables and exact file/repository locations.
- Editable sources, exports, dimensions, formats, versions, and naming conventions.
- Design specifications, tokens, components, interaction states, and responsive notes.
- Content, image, font, music, stock, and third-party asset sources and licensing status.
- Dependencies, integrations, environments, configuration, and deployment notes.
- QA performed, test methods, environments, evidence, results, and retest status.
- Unresolved issues, known limitations, risks, and areas not tested.
- Ownership, maintenance responsibilities, access needs, and escalation route.
- Next actions, decision owners, and approvals still required.

## Handoff by discipline
**Design:** editable source, linked assets, typography, colour/token references, components, responsive states, and export specifications.

**Development:** repository and branch, setup instructions, environment variable names (never secret values), dependencies, build/test commands, architecture notes, deployment and rollback steps, and known technical debt.

**Content/research:** source register, approved copy, evidence trail, usage rights, assumptions, and content owner.

**Motion/production:** project files, media links, fonts/plugins, codecs, frame rate, aspect ratios, captions, audio/licensing, and export settings.

## Final status labels
Use precise labels:
- **Draft:** work in progress, not ready for approval.
- **Review-ready:** prepared for review; not approved.
- **Approved:** authorised by the named decision owner.
- **Prototype:** demonstrates selected behaviour; not necessarily production implementation.
- **Implemented:** built in the stated environment; testing status separate.
- **Tested:** tested within a stated scope and environment; evidence required.
- **Released:** published/deployed with release approval and verified status.

Never call work production-ready solely because a visual demo renders or a build succeeds.
