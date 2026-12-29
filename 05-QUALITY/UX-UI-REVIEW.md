# UX/UI Review Checklist

## Review setup
Record project, audience, primary task, platform, version, review scope, reviewer, date, and evidence available. State whether this is a heuristic review, design review, implementation QA, accessibility evaluation, or user test. Do not blend these methods or imply one was performed when it was not.

## Problem and context
- Is the user group and primary task clear?
- Does the design support the business outcome without undermining user needs?
- Are requirements, assumptions, and stakeholder preferences distinguishable?
- Are important constraints and dependencies represented?

## Structure and content
- Is information architecture understandable?
- Are labels, headings, and content specific to the audience?
- Are important actions and information easy to find?
- Are real content lengths, data ranges, and edge cases represented?
- Are empty, loading, error, success, and permission states covered where relevant?
- Are content claims accurate and approved?

## Interaction and task completion
- Can users understand what each action does?
- Are feedback, validation, errors, and recovery clear?
- Are destructive or consequential actions protected appropriately?
- Is entered information preserved when possible?
- Are keyboard, touch, pointer, and assistive technology considered?
- Are focus order and focus visibility logical?
- Are there unnecessary steps, repeated inputs, or dead ends?

## Visual quality
- Is hierarchy clear and reading order intentional?
- Are typography, spacing, contrast, imagery, and data visualisation appropriate?
- Is the design distinctive for a meaningful reason and appropriate to its brand?
- Does the design work without relying on decorative effects?
- Are icons and visual metaphors understandable and consistent?

## Responsive and technical
- Does the layout adapt to available space rather than merely shrink?
- Are zoom, text resizing, orientation, and long content considered?
- Are performance, maintainability, and implementation constraints understood?
- Have realistic devices, browsers, content, and assistive technology been tested where applicable?

## Review method and findings
For each finding record:
| Severity | Evidence / location | User or business impact | Recommendation | Owner | Status / retest |
|---|---|---|---|---|---|

Prioritise as blocker, high, medium, or low. State whether evidence came from inspection, automated tooling, implementation testing, or user research. Do not report a heuristic review as usability testing, or a visual mockup review as functional QA.

## Decision
Approve / revise / hold. Record decision owner, date, scope, conditions, and unresolved risks. Approval does not prove usability or accessibility.
