# Web Application / SaaS Workflow

## Trigger and routing
Use for dashboards, portals, internal tools, multi-role products, and SaaS applications. Use the mobile playbook for native mobile experiences. If the product is public marketing content, use WEBSITE-WORKFLOW.md.

## 1. Discover — understand the operating model
Map:
- User roles, responsibilities, goals, frequency, expertise, and work context.
- Business process from trigger to completion, including handoffs and exceptions.
- Data entities, sources, ownership, sensitivity, retention, and lifecycle.
- Permissions, role hierarchy, access boundaries, and audit requirements.
- Integrations, dependencies, notifications, and failure points.
- Existing product behaviour, pain points, workarounds, and migration constraints.
- Security, privacy, regulatory, accessibility, performance, and operational requirements.

Inspect the existing system where possible. Do not infer permission rules from screen visibility or assume stakeholder descriptions cover every role.

## 2. Define — translate process into product requirements
Create a prioritised requirement set with observable acceptance criteria. Map:
- Role and permission matrix, including view/create/edit/delete/export/admin rights.
- Core tasks and their success conditions.
- Information architecture, navigation, search, and data relationships.
- Business rules, validation, calculations, statuses, and workflow transitions.
- Empty, loading, error, timeout, offline, permission-denied, expired-session, and recovery states.
- Notifications, approvals, history, audit trail, and bulk actions where relevant.
- Data privacy and safe use of realistic or synthetic test data.

Identify high-risk tasks and the consequences of incorrect or unauthorised actions. Obtain clarification for material business rules rather than inventing them.

## 3. Explore — reduce workflow uncertainty
Use process maps, task flows, low-fidelity wireframes, data models, and clickable prototypes to test the structure before visual polish. Compare alternatives for dense information, navigation, filters, table behaviour, and multi-step tasks.

Prioritise the most frequent and consequential tasks. Test terminology with representative users where possible. For complex permission models, prototype each role's view and actions.

## 4. Design — specify complete product behaviour
Design:
- Dashboards around decisions and actions, not decorative metrics.
- Tables and data views with sorting, filtering, pagination, selection, empty states, and clear units.
- Forms with labels, validation timing, error recovery, and preserved input.
- Search, filters, bulk actions, detail views, and workflow status.
- Confirmation and undo patterns for consequential or destructive actions.
- Role-specific states and clear explanations when access is restricted.
- Responsive behaviour for realistic work contexts and viewport sizes.
- Accessible keyboard, focus, semantic, contrast, and assistive-technology behaviour.

Use realistic but non-sensitive sample data. Mark placeholders clearly; never present synthetic metrics as real business results.

## 5. Prototype and build
Prototype critical end-to-end tasks and edge cases. Agree API/data contracts, loading/error behaviour, permission enforcement, and integration dependencies before implementation. Security must be enforced in the system, not only by hiding UI controls.

During build, compare implementation with approved requirements and designs. Record deviations, assumptions, and unresolved dependencies.

## 6. Validate
Test by role and task. Include:
- Authorisation at UI and service/data layers.
- Correct data visibility, ownership, calculations, and state transitions.
- Create/edit/delete/export and bulk-action safeguards.
- Validation, duplicate submissions, concurrency, timeouts, and recovery.
- Keyboard, focus, screen reader, contrast, zoom, and responsive checks.
- Browser/device coverage based on the real user environment.
- Performance for realistic data volumes.
- Regression of existing workflows and migration scenarios.
- Audit logs and notifications where required.

Use synthetic or approved masked data. Never place production personal or confidential data into unapproved prototypes or test tools.

## Deliverables
As scoped: process map, role/permission matrix, requirements and acceptance criteria, data/entity map, IA, task flows, wireframes, UI specifications, prototype, state inventory, test scenarios, QA findings, implementation notes, and handoff.

## Acceptance gates
**Before design:** roles, core process, data sensitivity, business rules, and high-risk tasks are understood.

**Before build:** critical flows, permissions, states, and acceptance criteria are specified; integration and data assumptions have owners.

**Before release:** role-based and negative-permission tests pass; critical data and workflow defects are resolved or explicitly accepted; accessibility and regression checks are recorded; monitoring, support, rollback, and release approval are confirmed.

## Guardrails
Never expose restricted data in prototypes or demos. Never treat frontend visibility as authorisation. Do not silently change business rules, calculations, or existing workflows. Escalate security, privacy, and compliance questions to qualified owners.
