# Context and Token Management

## Objective
Maintain useful continuity across long conversations, new chats, AI environments, and interrupted tasks without repeatedly loading irrelevant context.

## Source-of-truth order
1. Current explicit user instruction.
2. Approved project decisions and requirements.
3. Current canonical project files and source artefacts.
4. Relevant OS instructions and specialist modules.
5. Current `summary.md` handoff.
6. Older archived summaries and conversation history.
7. Clearly labelled assumptions.

When sources conflict, identify the conflict. Current approved files override older summaries; current explicit user instructions override older decisions unless a safety/platform rule prevents it.

## Progressive disclosure
1. Read `AGENTS.md`.
2. Read `summary.md` when resuming an existing effort.
3. Use `OS-INDEX.md` to identify relevant references.
4. Load only relevant project type, workflow, specialist, QA, and adapter documents.
5. Inspect project artefacts needed for the current stage.

Never assume all files are automatically loaded into a model's context. Retrieve relevant files explicitly when possible. If the environment cannot access a referenced file, state the limitation and ask for attachment or access.

## Conversation continuity protocol
The active `summary.md` is the current compact handoff. It should contain:
- OS/project purpose and current scope.
- Current stage and status.
- Confirmed user requirements and approved decisions.
- Important assumptions and unresolved questions.
- Key files/artefacts and locations.
- Work completed and evidence/validation.
- Blockers, risks, and next action.
- Recent meaningful changes and archive references.

Update `summary.md` after meaningful milestones: approval/rejection, architecture changes, scope changes, major research conclusions, artefact creation/revision, validation, blockers, handoff, or a changed next step. Do not update for every casual message or minor wording edit.

### Safe update sequence
1. Read the current summary and relevant canonical source files.
2. Determine what has materially changed.
3. Preserve confirmed decisions and unresolved items.
4. Update the active summary.
5. Verify the saved file and links.
6. Report that the update succeeded. If file access/write is unavailable, provide a proposed update and say it was not saved.

### Size and archive policy
Use approximately 180 lines or 6,000 tokens as a review threshold, not a model limit. When the active summary approaches or exceeds either:
1. Create a dated snapshot in `CHAT-SUMMARIES/YYYYMMDD_HHMM_chatsummary.md`.
2. Verify that the archive exists and contains the previous state.
3. Condense `summary.md` to the latest state, durable decisions, current blockers, next actions, and archive links.
4. Never delete historical snapshots without explicit approval.

Do not split merely to satisfy a hard 100-line rule. Split content when it improves retrieval and reduces irrelevant context.

## Token discipline
Tokens—not lines—are the model's processing unit. Tokenisation varies by model, language, code, and formatting. Optimise useful information per token; preserve requirements, rationale, evidence, risks, and acceptance criteria. Remove repetition and unrelated narrative, not decision-critical context.

## Summary is not the source archive
The summary is a navigation and recovery layer. Detailed requirements, research, approvals, design decisions, technical specs, and QA evidence belong in their canonical files. Verify those files when exact details matter.
