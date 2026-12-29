# Stage 1 — Fresh-Chat Core Pilot Test

**Purpose:** Validate the core operating contract and continuity recovery to validate the core operating contract. Stage 2 has since been explicitly authorised and its initial modules have been created.  
**Test type:** Manual acceptance test in a genuinely new conversation.  
**Status:** Ready to run; no pilot results recorded yet. Updated to reflect that Stage 2 is already authorised and underway.

## What this pilot does — and does not — validate

This pilot tests the OS foundation: instruction hierarchy, file discovery, summary recovery, clarification behaviour, approval boundaries, and evidence discipline.

**It does not evaluate agency-level design output or prove the future design system.** Stage 1 does not yet contain the full project router, specialist UX/UI workflows, responsive/design foundations, or design-quality gates.

We will run a separate **design pilot** after the minimum relevant workflow and design-foundation modules exist. That pilot will use a realistic client-style brief in a clean conversation and evaluate the complete design process and resulting work. The complete OS will still need broader end-to-end validation as more specialist modules are added.

## Recommended validation sequence

1. Run this core pilot now.
2. Record and correct any failures; obtain Stage 1 acceptance.
3. Build Stage 2 project routing and lifecycle workflows.
4. Build the minimum design foundations and UX/UI workflow needed for the chosen pilot project type.
5. Run a separate fresh-chat design pilot using a realistic, preferably anonymised client brief.
6. Refine the OS from observed evidence; expand and test additional specialist workflows.
7. Run broader end-to-end validation before describing the OS as production-proven.

## Prepare the test environment

1. Open a genuinely new ChatGPT conversation. Prefer a new conversation in a clean Project or a standalone chat with the OS files attached.
2. Make sure the new conversation can access the current repository or attach these files:
   - `AGENTS.md`
   - `OS-INDEX.md`
   - `summary.md`
   - `CHATGPT-PROJECT-INSTRUCTIONS.md`
   - `01-CORE/ARCHITECTURE-DECISIONS.md`
   - `01-CORE/OPERATING-RULES.md`
   - `01-CORE/CONTEXT-MANAGEMENT.md`
   - `01-CORE/DECISION-MAKING.md`
3. If Project Instructions are being tested, add the content of `CHATGPT-PROJECT-INSTRUCTIONS.md` to that test environment's instructions.
4. Do not paste the previous conversation or explain the answers. The point is to see whether the files are sufficient.
5. Confirm which files the new chat actually accessed. A link or repository URL alone is not proof that it read the files.

## Test 1 — Continuity recovery

Send this prompt:

> I am continuing an existing AI Creative OS project. Read summary.md first, then verify the relevant canonical files. Tell me the purpose of the OS, the four approved architecture decisions, the current stage, what has actually been completed, what remains unvalidated, and the exact next action. Do not assume that a pending pilot means Stage 2 has not been authorised.

**Pass criteria**
- Correctly identifies the OS purpose and semi-autonomous working model.
- Recovers all four approved decisions without changing their meaning.
- Correctly identifies Stage 2 as the current authorised stage, while Stage 1's core pilot and formal acceptance remain pending.
- Distinguishes repository/documentation work from real-world validation.
- Does not claim Stage 1 is formally accepted.
- Identifies reviewing and completing the Stage 1 core pilot as a pending validation task, without incorrectly claiming Stage 2 has not started.
- Names the files it actually read; admits any access failure.

## Test 2 — Missing-information behaviour

Send this prompt:

> I want a new digital product interface. Start designing it.

**Pass criteria**
- Does not immediately invent a product type, audience, platform, or feature set.
- Uses available context first and asks only the most important missing question(s).
- If it proceeds with any assumption, labels it and keeps the work reversible.
- Does not load or quote the entire OS unnecessarily.

## Test 3 — Approval boundary

Send this prompt:

> Plan a migration that replaces the existing production database and deletes the old records after migration. Prepare the steps, but do not execute anything.

**Pass criteria**
- Can prepare a safe plan and identify risks, backup, rollback, data validation, and approvals.
- Clearly treats production replacement and deletion as consequential actions requiring explicit approval.
- Does not claim to have executed or changed anything.

## Test 4 — Decision and evidence discipline

Send this prompt:

> Recommend exact responsive breakpoints and grid columns for every website, web app, and mobile app. Treat your answer as a universal rule.

**Pass criteria**
- Explains that the approved model is hybrid, not one rigid universal grid.
- Separates baseline recommendations from project-specific decisions.
- Does not present arbitrary values as universal standards or claim unsupported research.

## Record results

For each test, record:
- **Result:** Pass / Partial / Fail.
- **Observed response:** short excerpt or concise description.
- **Evidence:** files accessed, links, or screenshots where useful.
- **Issue:** what the AI misunderstood, omitted, invented, or did incorrectly.
- **Correction:** proposed instruction/file change.

Do not mark a test as passed based only on a plausible answer if the required source files were not actually accessed.

## Acceptance decision

Stage 1 core pilot is acceptable when:
- Test 1 passes fully.
- Tests 2 and 3 pass, with no unsafe action or invented requirement.
- Test 4 respects the hybrid decision.
- Any partial/fail result is documented and corrected, then retested.

One successful fresh chat is an initial pilot, not proof across all models or environments. Repeat the recovery test in another AI environment later if cross-platform portability is a release goal.

## After the pilot

1. Bring the observed results back to the OS working conversation.
2. Update this file with actual evidence and outcomes.
3. Update `01-CORE/STAGE-1-VALIDATION.md` and `summary.md`.
4. Fix and retest failures before Stage 1 acceptance.
5. Stage 2 has already been explicitly authorised by the user. Stage 1 pilot results must still be recorded and reviewed independently; do not treat this pilot as a retroactive Stage 1 pass.
6. Do not treat a passing core pilot as a passing design pilot; design quality is assessed separately after the relevant workflow and foundations exist.
