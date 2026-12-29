# AI Creative OS — Current Summary

> Primary continuity handoff. Read this before resuming an established OS conversation. Verify canonical files before making changes.

**Last updated:** 2026-12-29  
**OS version:** Stage 2 initial routing and lifecycle (0.3.0)  
**Current stage:** Stage 2 — Project Routing and Lifecycle Workflows  
**Status:** Initial router, engagement modes, shared lifecycle, and workflow catalogue created; static repository verification pending completion; fresh-chat Stage 1 pilot remains unrun and formal Stage 1 acceptance remains pending.  
**Progression note:** User explicitly authorised proceeding to Stage 2 despite the pending Stage 1 pilot. This is not a retroactive Stage 1 pass.

## 1. Purpose
AI Creative OS is a modular, reusable operating framework for AI-assisted research, strategy, design, product development, build, QA, and delivery. It should support individual designers, developers, freelancers, and community members in configuring capable personal agents without re-teaching their working methods every time.

This is a reusable OS, not merely a prompt collection. Initial environment: ChatGPT; architecture should remain tool-neutral where possible and allow future adapters.

## 2. Working model
- Semi-autonomous: research, analysis, drafting, and reversible low-risk work can proceed within scope.
- User owns final decisions.
- Approval required for consequential, destructive, external, paid, production, or materially scope-changing actions.
- Evidence and honest verification over invented certainty.
- UX, accessibility, usability, maintainability, and quality matter alongside visual craft.
- Avoid generic AI copy, interchangeable layouts, arbitrary effects, and style without rationale.

## 3. Approved architecture decisions
1. **Responsive design — Hybrid:** universal baseline principles with project/content/platform-specific adaptation. Exact values are not universally fixed.
2. **File management — Balanced:** cohesive focused files and practical ranges; no rigid 100-line cap. Split when retrieval/maintainability benefits.
3. **Methodology — Hybrid:** shared iterative lifecycle plus distinct specialist workflows for different project types.
4. **Community vision — Both:** reusable community OS plus separate personal-agent configuration.

See `01-CORE/ARCHITECTURE-DECISIONS.md` for the canonical decision record.

## 4. Shared lifecycle
Discover → Define → Explore → Design → Prototype/Build → Validate → Deliver → Measure/Improve.

This is iterative, not a rigid waterfall. Specialist workflows tailor deliverables, decisions, and quality gates to the project type. See `02-WORKFLOWS/SHARED-LIFECYCLE.md`.

## 5. Stage 2 — Project routing and lifecycle workflows
Initial modules created:
- `02-WORKFLOWS/PROJECT-ROUTER.md` — routes by engagement mode and project family; defines intake and routing output.
- `02-WORKFLOWS/ENGAGEMENT-MODES.md` — create, audit, revamp, extend, maintain, troubleshoot, research, advise.
- `02-WORKFLOWS/SHARED-LIFECYCLE.md` — lifecycle goals, activities, possible outputs, exit checks, cross-stage rules.
- `02-WORKFLOWS/WORKFLOW-CATALOG.md` — routes website, web app/SaaS, mobile, branding, communication design, motion/video, research, presentations/reports, and design systems.
- `02-WORKFLOWS/STAGE-2-ROUTING-PILOT.md` — six fresh-chat scenarios and pass criteria for routing validation.

The catalogue is a routing map, not a claim that detailed specialist playbooks already exist. Specialist modules and minimum design foundations remain future work.

## 6. Validation strategy
- **Stage 1 core pilot:** still pending. It checks continuity recovery, missing-information behaviour, approval boundaries, and evidence/decision discipline using `01-CORE/STAGE-1-PILOT-TEST.md`.
- **Stage 2 workflow validation:** now required. Test the router with representative briefs across project families and engagement modes; verify it asks only material questions and selects sensible workflows.
- **Design pilot:** after minimum UX/UI workflow and design foundations exist, use a realistic, preferably anonymised client-style brief in a clean chat.
- **Broader validation:** repeat end-to-end testing as additional specialist workflows are built. Do not call the OS production-proven based on one successful pilot.

## 7. Stage 1 status and progression exception
Stage 1 repository/static documentation work is complete as documented, but its fresh-chat pilot has not been run and formal user acceptance remains pending. On 2026-12-29, the user explicitly instructed: "Ok proceed to stage 2 .." This authorises Stage 2 work despite the pending pilot. Do not rewrite the Stage 1 status as passed or accepted. Keep the pilot open for later review.

## 8. Continuity system
- `summary.md` is the active compact handoff.
- Update after meaningful decisions, approvals, scope changes, research conclusions, deliverables, validation, blockers, and next-step changes.
- Use dated snapshots under `CHAT-SUMMARIES/YYYYMMDD_HHMM_chatsummary.md` when the active summary approaches approximately 180 lines or 6,000 tokens.
- `CHAT-SUMMARIES/README.md` documents archive naming and handling.
- Keep the summary as an index/handoff, not a replacement for detailed canonical documents.
- Verify every file write before reporting success.
- The exact thresholds are maintenance heuristics, not AI context hard limits.

Canonical rules: `AGENTS.md` and `01-CORE/CONTEXT-MANAGEMENT.md`.

## 9. Repository structure
- `AGENTS.md`
- `OS-INDEX.md`
- `README.md`
- `summary.md`
- `CHATGPT-PROJECT-INSTRUCTIONS.md`
- `CHANGELOG.md`
- `01-CORE/` — universal foundation and Stage 1 validation.
- `02-WORKFLOWS/` — project router, engagement modes, shared lifecycle, workflow catalogue.
- `CHAT-SUMMARIES/` — dated continuity snapshots.

## 10. Next actions
1. Verify the newly created Stage 2 files and all updated navigation/instruction files.
2. Review routing coverage and remove contradictions or unnecessary process.
3. Run the six scenarios in `02-WORKFLOWS/STAGE-2-ROUTING-PILOT.md` in a fresh chat and record observed results.
4. Correct routing failures and retest.
4. Correct routing failures and record actual evidence.
5. Build the first detailed specialist workflow and minimum relevant design foundations; then plan the separate design pilot.
6. Run the Stage 1 core pilot when practical and record its results independently.

## Archive
No dated snapshot required yet; active summary remains below the documented maintenance heuristic.
