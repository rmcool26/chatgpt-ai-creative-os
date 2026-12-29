# Stage 5 — Operationalisation and Release Readiness

**Status:** User approved progression to Stage 6; remaining QA and adoption items carried forward  
**Purpose:** Prepare the approved AI Creative OS for repeatable day-to-day use, controlled maintenance, and a responsible first release.

Stage 5 is not a claim that every tool, model, project type, or deployment environment is production-proven. It packages the current system, makes activation and maintenance understandable, and establishes a safe release process.

## 1. Release definition
Agree and document:
- Intended first-release audience and use cases.
- What is included, experimental, deferred, or explicitly unsupported.
- Supported activation environments and verified capabilities.
- Version number, release notes, and compatibility expectations.
- Known limitations and support/feedback route.

## 2. Activation and onboarding
Prepare a short first-use path:
1. Check whether the AI environment can access the repository.
2. Load the activation prompt and universal operating contract.
3. Verify the canonical version and current OS summary.
4. Run a small guided project intake.
5. Route to the relevant workflow and load only necessary modules.
6. Explain capability and approval limits before consequential work.

Provide a fallback path for environments without repository connectors, without pretending that a URL grants access.

## 3. Documentation and packaging
Review the start-here experience, README, OS index, summary, adapter guidance, module READMEs, and templates for:
- Clear navigation and consistent terminology.
- Working internal links and correct filenames.
- No duplicated or contradictory instructions.
- Examples that demonstrate expected use without prescribing one aesthetic.
- Clear separation between universal rules and environment-specific adapters.
- Clear status labels for draft, review-ready, approved, implemented, tested, and released.

## 4. Governance and maintenance
The working policy is documented in [GOVERNANCE-AND-MAINTENANCE.md](GOVERNANCE-AND-MAINTENANCE.md). It defines maintainer ownership, GitHub contribution routes, change control, versioning/deprecation, privacy/licensing, and regression checks. Confirm the policy during final release review.

Define:
- Maintainer and decision ownership.
- How issues, suggestions, and contributions are submitted.
- How changes to universal rules are reviewed.
- How specialist workflows and adapters are versioned.
- How evidence, privacy, licensing, and confidential client material are handled.
- How regressions are checked before a release.
- How deprecated guidance is identified and retired.

## 5. Release QA
Before tagging a release:
- Check all internal relative links and file references.
- Check that every indexed file exists and every key file is indexed.
- Check activation instructions against actual repository structure.
- Check version and status consistency across README, index, summary, changelog, and validation docs.
- Review approval, privacy, security, evidence, and external-action boundaries.
- Verify all changed files after commit.
- Record known limitations and release decision.

## 6. Adoption pilot
Use the OS on a small number of representative, authorised projects. Select different project families to exercise routing and specialist modules. Capture friction, missing guidance, repeated questions, quality issues, and useful adaptations. Do not use confidential client evidence in the public repository without explicit authorisation.

## 7. Exit criteria
Stage 5 is complete when:
- First-release scope and supported environments are documented.
- Activation/onboarding is clear and has a workable no-connector fallback.
- Navigation and internal links are checked.
- Governance and contribution/maintenance rules are documented.
- Release QA has been recorded with no unresolved critical issues.
- Known limitations and deferred work are visible.
- User explicitly approves the release candidate.

## 8. Stage 5 progress checkpoint
- Activation and onboarding documents reviewed: complete for the core activation path; repository access and no-connector fallback are explicitly covered.
- README, OS index, and current summary aligned to version 0.8.0 / Stage 5: complete.
- Governance and maintenance policy: drafted and committed; maintainer review remains part of release approval.
- Key navigation documents checked for relative Markdown links: no missing file targets found; the CHAT-SUMMARIES directory reference resolves to an existing repository directory.
- Full-repository link/index audit, first-release scope decision, adoption pilot, and final release QA: pending.

## 9. Stage transition
The user approved progression beyond Stage 5. This is recorded as a stage-transition decision, not as evidence that every Stage 5 exit criterion was independently completed. The full repository audit, adoption pilot, and final release decision are carried forward into Stage 6. No release tag or public release is implied.
