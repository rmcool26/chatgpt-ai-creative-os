# Mobile Application Workflow

## Trigger and routing
Use for native or cross-platform mobile products and mobile-specific features. For responsive public websites use WEBSITE-WORKFLOW.md; for browser-based multi-role products use WEB-APP-SAAS-WORKFLOW.md.

## 1. Discover
Understand user goals, task frequency, environment, device range, operating systems, connectivity, accessibility needs, existing app structure, business rules, data sensitivity, and release constraints.

Identify relevant device capabilities: camera, location, biometrics, notifications, files, contacts, sensors, background processing, and deep links. Treat each as a capability requiring a clear user benefit and permission rationale—not an automatic feature opportunity.

## 2. Define
Map:
- Primary journeys, navigation model, and platform conventions.
- First-run, sign-in, account recovery, and onboarding needs.
- Permission request timing, denial, revocation, and settings recovery.
- Offline, poor-network, retry, sync, conflict, and data-persistence behaviour.
- Notifications, deep links, app links, and destination states.
- Background/foreground transitions, interruptions, and session expiry.
- Accessibility, localisation, text scaling, and supported OS/device range.
- Store, privacy disclosure, and release requirements.

Define acceptance criteria for the most important tasks and failure conditions.

## 3. Explore and design
Use platform-aware patterns while maintaining the product's identity. Establish navigation and task flows before polishing screens. Design for one-handed reach where appropriate, touch targets, safe areas, system bars, keyboard behaviour, and variable screen sizes.

Specify component states, permission rationale, loading, empty, success, error, offline, and recovery states. Ensure essential information is not communicated by colour or gesture alone. Avoid relying on hover.

## 4. Prototype and build
Prototype the most important journeys on representative device sizes. Validate navigation, gestures, keyboard/input, and system interruptions. During implementation, use platform APIs and native accessibility semantics appropriately. Request permissions in context, after explaining the benefit. Provide a useful experience when permission is declined wherever possible.

## 5. Validate
Test on representative physical devices and OS versions, not only simulators. Include:
- Small and large screens, orientation, safe areas, and text scaling.
- Touch target size, gesture alternatives, keyboard, and assistive technology.
- Permission granted, denied, revoked, and restricted states.
- Poor network, offline mode, retry, sync conflict, and data recovery.
- Background/foreground, interruptions, notifications, and deep links.
- Authentication, session expiry, and sensitive data protection.
- Battery/performance impact and app startup where relevant.
- OS upgrades, supported versions, and regression of existing flows.
- Store metadata, privacy declarations, screenshots, and release configuration.

Record device, OS, build, environment, test data, result, and limitations.

## Deliverables
As scoped: user journeys, navigation model, requirements, permission matrix, flows, wireframes, UI, prototype, platform notes, component/state specs, QA matrix, release checklist, and handoff.

## Acceptance gates
**Before design:** target users, platforms, key journeys, device capabilities, and constraints are known.

**Before build:** permission rationale, offline/error behaviour, navigation, accessibility, and acceptance criteria are documented.

**Before release:** critical flows pass on representative devices; denied/revoked permissions and network failure are tested; privacy/store requirements are reviewed; crash/analytics configuration and rollback/release ownership are confirmed.

## Guardrails
Request only necessary permissions. Do not assume access to location, camera, contacts, files, or notifications. Do not collect data without a clear purpose and approval. Test denied and revoked permissions and unreliable connectivity.
