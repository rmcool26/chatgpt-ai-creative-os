# AI Creative OS

A modular, reusable operating framework for AI-assisted research, strategy, design, product development, implementation, QA, and delivery.

**Repository:** `rmcool26/chatgpt-ai-creative-os`  
**Initial environment:** ChatGPT  
**Operating mode:** Semi-autonomous  
**Current status:** Stage 2 — Project routing and lifecycle workflows (initial implementation)  
**Stage 1 acceptance:** Pending fresh-chat pilot and user review

## What this is

AI Creative OS is not a prompt collection. It separates universal operating rules from specialist workflows, project knowledge, platform adapters, and each user's personal agent configuration.

The long-term goal is a community-reusable OS that helps people configure capable agents without making every user inherit the same personal preferences or design taste.

## Start here

1. Read [`AGENTS.md`](AGENTS.md), the primary operating contract.
2. Read [`summary.md`](summary.md) when continuing an existing conversation or recovering after interruption.
3. Read [`OS-INDEX.md`](OS-INDEX.md) to find the relevant files.
4. For substantial work, route through [`02-WORKFLOWS/PROJECT-ROUTER.md`](02-WORKFLOWS/PROJECT-ROUTER.md).
5. Load only the applicable core references and project/specialist modules.
6. Verify canonical files and artefacts before relying on summary statements.

## Architecture decisions

The Stage 1 architecture follows four user-approved decisions:

- **Responsive design — Hybrid:** universal baseline standards adapted to content, project type, platform, and audience.
- **File management — Balanced:** focused, cohesive documents with practical size ranges; no rigid 100-line rule.
- **Methodology — Hybrid:** a shared iterative lifecycle plus distinct workflows for different project types.
- **Community vision — Both:** a reusable community OS plus a separate personal-agent configuration layer.

See [`01-CORE/ARCHITECTURE-DECISIONS.md`](01-CORE/ARCHITECTURE-DECISIONS.md).

## Stage 2 — Project routing and lifecycle workflows

Stage 2 adds a common way to classify the engagement and route work to the right project family:

- [Project router](02-WORKFLOWS/PROJECT-ROUTER.md) — create, audit, revamp, extend, maintain, troubleshoot, research and advise; routes by project family.
- [Engagement modes](02-WORKFLOWS/ENGAGEMENT-MODES.md) — defines how each mode should be approached.
- [Shared lifecycle](02-WORKFLOWS/SHARED-LIFECYCLE.md) — Discover → Define → Explore → Design → Prototype/Build → Validate → Deliver → Measure/Improve.
- [Workflow catalogue](02-WORKFLOWS/WORKFLOW-CATALOG.md) — maps website, web app/SaaS, mobile, branding, communication design, motion/video, research, presentations and design systems.
- [Stage 2 routing pilot](02-WORKFLOWS/STAGE-2-ROUTING-PILOT.md) — six scenarios to test routing in a clean chat.

The lifecycle is iterative, not a fixed waterfall. Specialist workflows must preserve the different decisions, deliverables, risks, and quality gates of each discipline.

## Current file structure

- `AGENTS.md` — primary operating contract.
- `OS-INDEX.md` — navigation and progressive-loading guide.
- `summary.md` — current conversation/project handoff.
- `CHATGPT-PROJECT-INSTRUCTIONS.md` — ChatGPT adapter instructions.
- `CHANGELOG.md` — meaningful OS changes.
- `01-CORE/` — identity, operating rules, design philosophy, context management, decision-making, architecture decisions, and Stage 1 validation/pilot.
- `02-WORKFLOWS/` — project router, engagement modes, shared lifecycle, and workflow catalogue.
- `CHAT-SUMMARIES/` — dated summary snapshots when the active summary needs archival.

See [`OS-INDEX.md`](OS-INDEX.md) for the full file map and target architecture. Detailed specialist playbooks and design foundations are not yet implemented.

## Continuity and recovery

`summary.md` is the active compact handoff. It records the current stage, approved decisions, completed work, open questions, blockers, relevant file paths, and next action.

Update it after meaningful decisions, approvals, scope changes, research conclusions, major deliverables, validation, or changes to the next step. When it approaches approximately 180 lines or 6,000 tokens, create a dated snapshot under `CHAT-SUMMARIES/YYYYMMDD_HHMM_chatsummary.md` before condensing it. These are maintenance heuristics, not model context limits.

The summary is not a substitute for source files. Detailed requirements, evidence, designs, and technical decisions belong in their canonical documents. Verify file updates before reporting success.

## Stage 1 pilot

The [Stage 1 fresh-chat pilot](01-CORE/STAGE-1-PILOT-TEST.md) checks continuity recovery, missing-information behaviour, approval boundaries, and respect for the hybrid responsive-design decision. It remains pending; Stage 2 was started only after the user explicitly authorised proceeding despite this gate.

## How to use in ChatGPT

Add the relevant instructions to the ChatGPT Project and attach the files the project needs. A GitHub repository is the canonical source of truth, but a chat cannot be assumed to have repository access or automatic synchronization. Confirm access before claiming to have read or updated repository content.

## Change control

- Keep universal rules tool-neutral where possible.
- Separate universal standards from project-specific decisions and personal preferences.
- Add specialist modules when repeatable workflows or capabilities are defined.
- Avoid duplicating rules; link to canonical guidance.
- Record meaningful changes in `CHANGELOG.md` and update `summary.md` when continuity changes.
- Validate file links, consistency, and actual behaviour before calling a stage accepted.

## Validation status

The written Stage 1 structure and continuity rules are documented; its fresh-chat pilot and formal acceptance remain pending. Stage 2 routing/lifecycle modules have been created but have not yet been pilot-tested. Specialist workflows, design foundations, real-project trials, and cross-environment tests remain future work. Do not describe the OS as production-proven.
