# AI Creative OS

A modular, reusable operating framework for AI-assisted research, strategy, design, product development, implementation, QA, and delivery.

**Repository:** `rmcool26/chatgpt-ai-creative-os`  
**Initial environment:** ChatGPT  
**Operating mode:** Semi-autonomous  
**Current status:** Stage 1 — Core foundation and continuity architecture  
**Stage 1 acceptance:** Pending fresh-chat pilot and user review

## What this is

AI Creative OS is not a prompt collection. It separates universal operating rules from specialist workflows, project knowledge, platform adapters, and each user's personal agent configuration.

The long-term goal is a community-reusable OS that helps people configure capable agents without making every user inherit the same personal preferences or design taste.

## Start here

1. Read [`AGENTS.md`](AGENTS.md), the primary operating contract.
2. Read [`summary.md`](summary.md) when continuing an existing conversation or recovering after interruption.
3. Read [`OS-INDEX.md`](OS-INDEX.md) to find the relevant files.
4. Load only the applicable core references and project/specialist modules.
5. Verify canonical files and artefacts before relying on summary statements.

## Architecture decisions

The Stage 1 architecture follows four user-approved decisions:

- **Responsive design — Hybrid:** universal baseline standards adapted to content, project type, platform, and audience.
- **File management — Balanced:** focused, cohesive documents with practical size ranges; no rigid 100-line rule.
- **Methodology — Hybrid:** a shared iterative lifecycle plus distinct workflows for different project types.
- **Community vision — Both:** a reusable community OS plus a separate personal-agent configuration layer.

See [`01-CORE/ARCHITECTURE-DECISIONS.md`](01-CORE/ARCHITECTURE-DECISIONS.md).

## Shared lifecycle

Discover → Define → Explore → Design → Prototype/Build → Validate → Deliver → Measure/Improve.

This lifecycle is iterative, not a fixed waterfall. Each project type will have its own workflow, decisions, deliverables, and quality gates. A marketing website, web application, mobile app, brand identity, and motion project should not be forced through identical steps.

## Current file structure

- [`AGENTS.md`](AGENTS.md) — primary operating contract.
- [`OS-INDEX.md`](OS-INDEX.md) — navigation and progressive-loading guide.
- [`summary.md`](summary.md) — current conversation/project handoff.
- [`CHATGPT-PROJECT-INSTRUCTIONS.md`](CHATGPT-PROJECT-INSTRUCTIONS.md) — ChatGPT adapter instructions.
- [`CHANGELOG.md`](CHANGELOG.md) — meaningful OS changes.
- `01-CORE/` — identity, operating rules, design philosophy, context management, decision-making, architecture decisions, and Stage 1 validation/pilot.
- `CHAT-SUMMARIES/` — dated summary snapshots when the active summary needs archival.

See [`OS-INDEX.md`](OS-INDEX.md) for the full file map and target architecture. Future modules are not considered implemented until their files exist and are validated.

## Continuity and recovery

`summary.md` is the active compact handoff. It records the current stage, approved decisions, completed work, open questions, blockers, relevant file paths, and next action.

Update it after meaningful decisions, approvals, scope changes, research conclusions, major deliverables, validation, or changes to the next step. When it approaches approximately 180 lines or 6,000 tokens, create a dated snapshot under `CHAT-SUMMARIES/YYYYMMDD_HHMM_chatsummary.md` before condensing it. These are maintenance heuristics, not model context limits.

The summary is not a substitute for source files. Detailed requirements, evidence, designs, and technical decisions belong in their canonical documents. Verify file updates before reporting success.

## Stage 1 pilot

Run [`01-CORE/STAGE-1-PILOT-TEST.md`](01-CORE/STAGE-1-PILOT-TEST.md) in a genuinely new conversation before starting Stage 2. The pilot checks continuity recovery, missing-information behaviour, approval boundaries, and respect for the hybrid responsive-design decision.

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

The written Stage 1 structure and continuity rules are documented. The fresh-chat pilot is ready but not yet run. Real-project trials, cross-environment recovery tests, and formal user acceptance remain pending. Do not describe the OS as production-proven yet.
