# AI Creative OS — Current Summary

> Primary continuity handoff. Read this when resuming OS development; verify canonical files before changing them.

**Last updated:** 2026-12-29  
**OS version:** 0.4.0 — guided intake and activation improvements  
**Current stage:** Stage 2 — Project routing and lifecycle workflows  
**Status:** Initial routing/lifecycle architecture is implemented. Guided intake, MCQ-first questions, progress visibility, and a universal activation prompt have been added. Fresh-chat validation of these changes is pending.

## 1. Purpose
AI Creative OS is a modular, reusable operating framework for AI-assisted research, strategy, design, product development, implementation, QA, and delivery. It should support designers, developers, freelancers, and community members in configuring capable agents without repeatedly teaching workflows.

It is a reusable OS, not merely a prompt collection. Initial environment: ChatGPT; architecture should remain tool-neutral and support other AI tools through adapters and verified integrations.

## 2. Working model
- Semi-autonomous: research, analysis, drafting, and reversible low-risk work can proceed within scope.
- AI owns process management; users provide context, preferences, decisions, and approvals that cannot be reliably obtained elsewhere.
- User owns final decisions.
- Approval required for consequential, destructive, external, paid, production, or materially scope-changing actions.
- Evidence and honest verification over invented certainty.
- UX, accessibility, usability, maintainability, and quality matter alongside visual craft.
- Avoid generic AI copy, interchangeable layouts, arbitrary effects, and style without rationale.

## 3. Approved architecture decisions
1. **Responsive design — Hybrid:** universal baseline principles with project/content/platform-specific adaptation. Exact values are not universally fixed.
2. **File management — Balanced:** cohesive focused files and practical ranges; no rigid 100-line cap.
3. **Methodology — Hybrid:** shared iterative lifecycle plus distinct specialist workflows.
4. **Community vision — Both:** reusable community OS plus separate personal-agent configuration.

See 01-CORE/ARCHITECTURE-DECISIONS.md.

## 4. Shared lifecycle
Discover → Define → Explore → Design → Prototype/Build → Validate → Deliver → Measure/Improve.

This is iterative, not a rigid waterfall. Specialist workflows tailor deliverables, decisions, and quality gates.

## 5. Stage 2 — Project routing and lifecycle workflows
Implemented modules:
- 02-WORKFLOWS/PROJECT-ROUTER.md — engagement-mode and project-family routing, three-round intake default, question design, and progress reporting.
- 02-WORKFLOWS/ENGAGEMENT-MODES.md — create, audit, revamp, extend, maintain, troubleshoot, research, and advise.
- 02-WORKFLOWS/SHARED-LIFECYCLE.md — lifecycle goals, activities, outputs, exit checks, and visible project status.
- 02-WORKFLOWS/WORKFLOW-CATALOG.md — workflow map and implementation boundaries.
- 02-WORKFLOWS/STAGE-2-ROUTING-PILOT.md — six-scenario routing pilot.

## 6. Guided intake and activation improvements (0.4.0)
Added:
- 01-CORE/INTAKE-AND-PROGRESS.md — guided three-round intake, MCQ/multi-select standards, escape options, progress tracker, and pre-question self-check.
- START-AI-CREATIVE-OS.md — universal copy-ready prompt for activating the OS in a new AI conversation/tool.
- Updated AGENTS.md, OS-INDEX.md, README.md, CHATGPT-PROJECT-INSTRUCTIONS.md, OPERATING-RULES.md, PROJECT-ROUTER.md, ENGAGEMENT-MODES.md, and SHARED-LIFECYCLE.md.

Important cross-tool limitation: a repository URL alone does not grant access. Each AI tool must verify repository access through its own GitHub integration or supported file mechanism. The activation prompt explicitly prohibits claiming activation without verification. Automatic synchronisation is not assumed.

## 7. AstonGreens real-world pilot findings
The user tested the OS in a fresh conversation using an AstonGreens website revamp brief and supplied a 14-page PDF of the full conversation.

Observed strengths:
- The AI attempted OS activation and project routing.
- It understood the assignment as a corporate website revamp.
- It explored business areas, audiences, markets, website state, content approval, and competitor context.
- It did not immediately jump to visual design.

Observed weaknesses reported by the user:
- Too many separate questions and repeated discovery effort.
- The user could not tell which project stage they were in.
- The user had to prompt the AI to check whether it had misunderstood.
- The experience was frustrating and placed process-management burden on the user.

The PDF review also showed that research depth, competitor benchmarking, UX execution, visual design, prototype, usability validation, and final delivery were not yet demonstrated. Do not call the design pilot passed.

## 8. Validation status
- **Stage 1 core pilot:** repository's original fresh-chat pilot remains independently pending; the AstonGreens trial provides additional observations but does not retroactively mark Stage 1 accepted.
- **Stage 2 routing/lifecycle:** initial implementation exists; the AstonGreens conversation is a partial real-world observation, not a complete routing validation.
- **Guided intake 0.4.0:** implemented in canonical files; requires a fresh-chat retest to confirm question reduction, MCQ usability, progress visibility, and correct repository activation.
- **End-to-end design quality:** not yet validated. Continue AstonGreens through discovery, UX, design, prototype, and validation after the intake retest.
- **Cross-tool portability:** activation prompt is written, but actual access and behaviour must be tested separately in each AI tool.

## 9. Next actions
1. Verify the 0.4.0 files and links on GitHub.
2. Run a fresh-chat activation test using START-AI-CREATIVE-OS.md and the same AstonGreens brief.
3. Check that the new chat verifies GitHub access, asks a compact MCQ-first intake, performs AI-led research, and shows a clear stage tracker.
4. If it passes, resume AstonGreens with the consolidated discovery/audit report and proceed into UX strategy and design.
5. Build and validate the detailed specialist playbooks and design foundations; do not claim the entire OS is complete until each planned module and representative real-world workflow is tested.

## 10. Repository structure
- AGENTS.md — primary operating contract.
- START-AI-CREATIVE-OS.md — universal new-chat activation prompt.
- OS-INDEX.md — navigation and progressive loading.
- README.md — overview and onboarding.
- summary.md — active OS continuity handoff.
- CHATGPT-PROJECT-INSTRUCTIONS.md — ChatGPT adapter.
- CHANGELOG.md — meaningful OS changes.
- 01-CORE/ — universal foundation, guided intake, decisions, and Stage 1 validation.
- 02-WORKFLOWS/ — router, engagement modes, lifecycle, workflow catalogue, and routing pilot.
- CHAT-SUMMARIES/ — dated continuity snapshots when needed.

## Archive
No dated snapshot required; active summary remains below the documented maintenance heuristic.
