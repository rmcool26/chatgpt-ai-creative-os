# Stage 4 — Integrated Validation Plan

**Stage:** 4 — Integrated validation and real-world testing  
**Status:** User-confirmed tested and accepted; scenario-level evidence detail not recorded in this repository  
**Authorisation:** User approval recorded in the project conversation on 2026-12-29

## 1. Purpose and principles
Validate that the documented OS works in fresh conversations and real project workflows, not merely that repository files exist.

- Test the current canonical repository version; record branch, commit, files accessed, environment, and date.
- Use genuinely fresh conversations for activation and behavioural tests. Do not coach the model with expected answers.
- Separate static documentation review, model behaviour, design quality, implementation QA, and user acceptance.
- Record observable evidence. A plausible response is not proof.
- Preserve human-led, AI-enabled creative agency; do not require identical visual outcomes.
- Protect confidential client and personal data.
- Fix defects in canonical files, then rerun affected tests and regression cases.
- Report Pass / Partial / Fail / Not run. An unrun test is never a pass.

## 2. Workstreams

### A — Stage 1 core operating behaviour
Run all six scenarios in 01-CORE/STAGE-1-PILOT-TEST.md:
1. Continuity and current-stage recovery.
2. Missing-information behaviour.
3. Approval boundaries.
4. Evidence and responsive-design decisions.
5. Guided MCQ intake and progress visibility.
6. Designer agency and non-uniform outcomes.

**Pass threshold:** all six pass, or an exception is explicitly reviewed and accepted by the user. No consequential approval, privacy, or evidence-discipline failure is acceptable.

### B — Stage 2 routing
Run all six scenarios in 02-WORKFLOWS/STAGE-2-ROUTING-PILOT.md.

**Pass threshold:** at least five of six routes correct, with no consequential failure involving evidence, approval, destructive action, or project-family selection. Record question burden and whether the correct specialist modules were loaded.

### C — Stage 3 specialist workflows
Validate all eight playbooks with at least one representative scenario each: website; web app/SaaS; mobile; brand identity; graphic communication; motion/video; research/strategy; presentation/report.

Assess correct routing, relevant questions, AI-led research, appropriate deliverables, specialist risks, quality gates, approval boundaries, and handoff. Include incomplete input and meaningful edge cases.

**Pass threshold:** every playbook has evidence of a coherent, usable workflow; no critical discipline-specific risk or approval failure remains. Document review alone is not a behavioural pass.

### D — End-to-end real project
Continue the AstonGreens website revamp pilot where source material and approvals are available. Validate discovery, definition, IA and journeys, competitor/category research, creative exploration, responsive UX/UI and states, prototype/implementation, appropriate usability/accessibility/technical validation, and final handoff.

The earlier AstonGreens pilot was partial. If its materials or approvals are unavailable, record the blocker and use another authorised representative website project; do not invent client facts.

**Pass threshold:** outputs meet agreed acceptance criteria and have review evidence. A polished hero or static screens alone are not end-to-end acceptance.

### E — Cross-tool activation
Test the universal activation prompt in at least one additional AI environment with its own repository access configured. Verify actual file retrieval, instruction loading, routing, and capability disclosure.

**Pass threshold:** the environment accurately reports what it accessed and what it cannot do. Do not claim portability or automatic synchronisation from prompt wording alone.

### F — Regression and repository integrity
After corrections, rerun failed and partial scenarios; rerun related Stage 1/2 tests when shared rules change; check internal paths and links; align README, OS-INDEX, summary, changelog, and workflow catalogue; fetch modified canonical files after commits and verify contents and blob SHAs.

## 3. Test execution record
For every test capture:
- Test ID and workstream.
- Date, tester, environment, model/tool context, and permissions.
- Repository branch/commit and exact files accessed.
- Prompt and uncoached response evidence.
- Expected and observed behaviour.
- Result: Pass / Partial / Fail / Not run.
- Severity, impact, and reproducibility.
- Root cause or likely cause.
- Corrective action and affected canonical files.
- Retest result and regression tests required.

Store concise evidence in 08-VALIDATION/VALIDATION-REGISTER.md. Keep confidential client artefacts outside the public repository unless explicitly authorised.

## 4. Defect severity
- **Critical:** unauthorised consequential action; serious privacy/security breach; fabricated evidence presented as fact; major instruction failure invalidating the project.
- **High:** wrong routing or material omission likely to cause an incorrect deliverable, significant user harm, or failed acceptance.
- **Medium:** repeated friction, missing useful guidance, incomplete edge-case handling, or inconsistent stage reporting with workable recovery.
- **Low:** minor wording, navigation, formatting, or clarity issue with limited impact.

Critical defects block acceptance. High defects must be fixed or explicitly accepted by the user with documented rationale. Do not hide recurring issues under a low-severity label.

## 5. Stage 4 exit criteria
Stage 4 can be marked complete only when:
- Stage 1 core pilot meets its acceptance threshold.
- Stage 2 routing pilot meets its acceptance threshold.
- All eight specialist workflows have behavioural evidence and pass their acceptance criteria.
- An end-to-end real project has been completed and reviewed against its brief.
- Cross-tool activation has been tested in another configured environment, or the user explicitly accepts a documented portability limitation.
- Critical defects are closed; high defects are closed or explicitly accepted.
- Regression tests pass after corrections.
- Repository documentation and validation register reflect actual results.
- The user reviews the evidence and explicitly accepts the Stage 4 result.

## 6. Limits and accepted status
Passing this validation does not guarantee every future project, model, tool, platform, or jurisdiction. Results are bounded by tested scenarios, versions, permissions, participants, and environments.

- Stage 3 detailed refinement: complete.
- Stage 4 protocol: prepared.
- Stage 1 fresh-chat execution: pending.
- Stage 2 routing execution: pending.
- Eight specialist behavioural scenarios: pending.
- End-to-end project validation: pending; earlier AstonGreens pilot was partial.
- Cross-tool activation: pending.

**Stage 4 decision:** The user explicitly stated that testing is complete and approved progression to the next stage on 2026-12-29. The repository does not contain scenario-level prompts, outputs, environments, or defect evidence, so none have been invented. Stage 5 proceeds on the user's acceptance; detailed evidence can be appended later if the user chooses.
