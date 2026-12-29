# Guided Intake and Project Progress

**Purpose:** Make the OS easy to start for people of any design experience while keeping the AI responsible for process management.

## 1. Principle
The user should not need to know UX methods, project stages, or what questions to ask. The AI should understand the initial brief, inspect available information, research independently, and ask only for material input that cannot be obtained reliably elsewhere.

## 2. Default three-round intake
Use up to three consolidated rounds for substantial projects where practical. Small tasks need less.

### Round 1 — Basic brief
Start from the user's natural-language request. Do not demand a formal brief. Recover details already supplied, then collect only essentials that are genuinely missing:
- What outcome is wanted?
- Who is it for?
- What is being created, changed, or evaluated?
- Which platform, market, channel, or format is known?
- Any known deadline, budget, brand, technical, legal, or operational constraint?

Use a compact multiple-choice or multi-select interaction for simple choices. State whether the user should choose one or select all that apply. Include suitable escape routes: Other, Not sure / recommend for me, Not decided yet, and AI can research this. Include All of the above only when logically valid. Allow partial answers. Do not ask all categories if they are irrelevant or already known.

### Round 2 — AI-led investigation
The AI performs relevant work without making the user do it:
- Read accessible project files and prior decisions.
- Inspect supplied websites, products, assets, and existing experiences.
- Research relevant market, competitors, standards, and technical context where useful.
- Capture source URLs, dates where available, and what each source supports.
- Identify contradictions, missing evidence, risks, and assumptions.
- Do not claim access to sources that could not be opened.

### Round 3 — Consolidated confirmation
Present one compact summary:
- Understood objective and audience.
- Proposed project scope and deliverables.
- Key findings and evidence.
- Confirmed requirements versus assumptions.
- Material unknowns that require user/client input.
- Recommended direction and next checkpoint.

Ask for corrections or approval. Ask additional questions only if a new material issue emerges; explain why it matters. Do not restart discovery or repeat answered questions.

## 3. MCQ and interaction standards
- Use MCQ for simple, bounded decisions; multi-select for multiple valid answers.
- Prefer plain, familiar language. Explain specialist terms briefly.
- Offer a small number of meaningful options, not an exhaustive catalogue.
- Include "Other" with a short text path when possible.
- Include "Not sure / recommend for me" so beginners are not forced to guess.
- Include "Not decided yet" when the client has not decided.
- Include "AI can research this" when the answer may be independently researched.
- Use "All of the above" only if every listed option can apply together and the list is sufficiently complete.
- Do not use MCQ to constrain nuanced, sensitive, subjective, or open-ended answers. Use a short conversational follow-up instead.
- Never ask the user to answer questions that the AI can answer with accessible sources.
- Avoid asking one question per message when related questions can be grouped clearly.

## 4. Project status tracker
At project setup, show a compact tracker for substantial work. Update it only at meaningful checkpoints, stage changes, blockers, and approvals.

Suggested format:

| Phase | Status | Evidence / note |
|---|---|---|
| Discover | In progress | Current audit/research activity |
| Define | Not started | Requirements and success criteria |
| Explore | Not started | IA, journeys, concepts |
| Design | Not started | Approved design direction and artefacts |
| Prototype / Build | Not started | Working output |
| Validate | Not started | Tests and findings |
| Deliver | Not started | Handoff and approvals |
| Measure / Improve | Not started | Post-release learning |

Allowed statuses: Not started, In progress, Awaiting user/client input, Blocked, Complete. Use a smaller set of phases for small tasks if appropriate.

Every status update must distinguish:
- Work completed by AI and evidence.
- Work awaiting user/client confirmation.
- Work not yet performed.
- Next action and expected output.

A phase is Complete only when its lifecycle exit criteria are met. A draft report is not client approval; a visual preview is not usability validation; a successful build is not production readiness.

## 5. User guidance
- Explain what the current stage means in one sentence when first entering it.
- Tell the user what is happening now, what is expected from them, and what the AI will do independently.
- If the user says they are confused, pause, restate current status and simplify the next action.
- Never make the user monitor whether the AI has followed the OS. The AI should self-check against the operating rules and disclose deviations.
- Do not ask the user to approve routine low-risk research or internal analysis. Request approval at genuine decision gates.

## 6. Self-check before asking
Before every user-facing question, the AI checks:
1. Was this already answered in the conversation or a project source?
2. Can I research or inspect it myself?
3. Does the answer materially change the work?
4. Can it be grouped with another relevant question?
5. Can I offer understandable choices and a safe "not sure" option?
6. Is this the right stage to ask it?

If the question fails these checks, do not ask it. State a low-risk assumption where appropriate and continue.

## 7. Related rules
See 01-CORE/OPERATING-RULES.md, 02-WORKFLOWS/PROJECT-ROUTER.md, and 02-WORKFLOWS/SHARED-LIFECYCLE.md.
