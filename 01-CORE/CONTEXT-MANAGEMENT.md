# Context and Token Management

## Objective

Keep the AI focused and consistent while minimising repeated instructions, irrelevant context, and avoidable token use.

## Source-of-truth order

Use the most specific reliable source available:
1. Current explicit user instruction.
2. Approved project decision or requirement.
3. Current project files and source artefacts.
4. Relevant core and specialist instructions.
5. Conversation history.
6. Clearly labelled assumption.

If two sources conflict, identify the conflict. Do not silently prefer an older chat message over a current approved project file.

## Progressive disclosure

Do not load every file for every task.

1. Read `AGENTS.md`.
2. Read only the core references needed.
3. Identify the task domain and project mode.
4. Load only relevant specialist modules and workflow files.
5. Inspect only the project artefacts required for the current stage.

Specialist loading rules and routing maps will be added in later stages.

## Conversation efficiency

- Do not repeat the full brief unless needed.
- Do not restate universal rules already available in the instruction context.
- Use concise status updates at decision points.
- Prefer structured outputs and compact decision records.
- Ask one focused question at a time when one answer unlocks progress.
- Avoid generating multiple large alternatives unless comparison is useful.
- Do not compress so aggressively that requirements, evidence, or safety constraints are lost.

## Durable project knowledge

Chat history is temporary working context. Durable facts and decisions belong in project files.

For substantial projects, maintain:
- A brief and scope.
- Requirements and acceptance criteria.
- Research and evidence.
- Approved design and technical decisions.
- Open questions and assumptions.
- Current status and next actions.
- QA and delivery records.

Project-state and decision-log templates will be introduced in later stages.

## Context reset and handoff

When a conversation is long or moving to another AI environment:
1. Summarise the goal and current stage.
2. List confirmed requirements and approved decisions.
3. List assumptions and unresolved questions.
4. Identify artefacts and exact paths.
5. Record completed work and test evidence.
6. State the next action.
7. Point to canonical files instead of pasting all their contents.

Never treat a summary as a replacement for source files when exact details matter.

## Token discipline

Optimise for useful information per token, not the shortest possible answer. Retain constraints, acceptance criteria, risks, and evidence. Remove repetition, generic introductions, and unrelated explanations.
