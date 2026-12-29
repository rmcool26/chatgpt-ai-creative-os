# ChatGPT AI Creative OS

A modular operating system for directing AI-assisted research, strategy, design, product development, and delivery.

**Repository:** `chatgpt-ai-creative-os`  
**Initial environment:** ChatGPT  
**Operating mode:** Semi-autonomous  
**Status:** Stage 1 — Core foundation

## What this is

AI Creative OS is a reusable instruction and workflow system. It is not a prompt collection and it does not replace professional judgement.

The system separates:
- **Core rules:** how the AI must behave on every project.
- **Specialist modules:** how to perform a particular discipline.
- **Workflows:** the stages a project follows.
- **Project knowledge:** facts, decisions, files, and constraints for one client or assignment.

Stage 1 establishes the universal rules only. Project routing, specialist skills, quality gates, and templates will be added in later stages after this foundation is validated.

## Start here

1. Read [`AGENTS.md`](AGENTS.md). It is the primary operating contract.
2. Read [`01-CORE/IDENTITY.md`](01-CORE/IDENTITY.md) for the system's role and boundaries.
3. Read [`01-CORE/OPERATING-RULES.md`](01-CORE/OPERATING-RULES.md) for execution and approval rules.
4. Read [`01-CORE/DESIGN-PHILOSOPHY.md`](01-CORE/DESIGN-PHILOSOPHY.md) for creative standards.
5. Read [`01-CORE/CONTEXT-MANAGEMENT.md`](01-CORE/CONTEXT-MANAGEMENT.md) for context and token discipline.
6. Read [`01-CORE/DECISION-MAKING.md`](01-CORE/DECISION-MAKING.md) for assumptions, evidence, and decisions.

## Current operating mode

**Semi-autonomous:** the AI may analyse, research, draft, and perform reversible low-risk work within the brief. It must request approval before material scope changes, irreversible actions, external publication, spending, destructive edits, production deployment, or decisions that materially affect cost, compliance, security, or user data.

## Scope of Stage 1

Included:
- Universal identity and role.
- Operating rules and approval boundaries.
- Design philosophy and originality principles.
- Context and token management.
- Decision-making and evidence standards.
- A validation checklist.

Not included yet:
- Scratch / revamp / extend / maintain project workflows.
- Discipline-specific skills.
- Detailed QA checklists.
- Client discovery and proposal templates.
- Agent integrations beyond ChatGPT.

## How to use in ChatGPT

For a ChatGPT Project, add the contents of `AGENTS.md` to Project Instructions where practical, and attach the relevant core files as project knowledge. If the instruction field has a length limit, keep `AGENTS.md` as the concise entry point and attach the referenced files. Confirm that the current conversation can access the attached files before relying on them.

A GitHub repository is the canonical source of truth, but ChatGPT does not automatically read a private repository unless an appropriate connection or file attachment is available. Do not assume synchronization.

## Change control

- Keep core rules tool-neutral where possible.
- Add a specialist module only when a repeatable capability or workflow is needed.
- Avoid duplicating rules across files. Link to the canonical rule instead.
- Record meaningful changes in `CHANGELOG.md`.
- Validate cross-file references and conflicts before accepting changes.

## Versioning

Stage 1 is an initial baseline. Do not call it production-proven until it has passed real project trials and the validation record has been updated with evidence.
