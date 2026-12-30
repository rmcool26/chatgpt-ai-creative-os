# Accessibility Checklist

## Purpose and limits
Use this as a practical design and QA review aid, not a substitute for the applicable standard, specialist evaluation, or testing with people with disabilities. Select criteria relevant to the product and context. Do not make a WCAG conformance claim from this checklist alone.

## Reference baseline
For web content, use **WCAG 2.2** as the default technical reference unless a contract, regulation, procurement requirement, or client policy specifies another target. Confirm the required conformance level and jurisdiction with the responsible owner. WCAG conformance is assessed against the full applicable requirements; passing selected checks is not equivalent to conformance.

Primary reference: https://www.w3.org/TR/WCAG22/
W3C overview and supporting resources: https://www.w3.org/WAI/standards-guidelines/wcag/

## Perceivable
- Text alternatives communicate the purpose of meaningful images; decorative images are ignored by assistive technology.
- Audio/video alternatives, captions, and transcripts are provided where applicable.
- Content structure, headings, labels, and reading order are meaningful.
- Colour is not the only way information or status is communicated.
- Text and meaningful non-text UI elements have sufficient contrast against adjacent colours.
- Text can be resized and content reflows without loss of information or functionality, within applicable criteria.
- Content is not dependent on visual position, shape, or sensory characteristics alone.
- Charts and complex visuals have an equivalent explanation or data representation where needed.

## Operable
- All essential functionality is available from a keyboard.
- Keyboard focus is visible, logical, and not trapped or obscured.
- Focus order follows a meaningful sequence.
- Controls and targets are usable without unnecessary precision; check WCAG 2.2 target-size requirements where applicable.
- Dragging actions have an alternative single-pointer method where required.
- Hover/focus content can be accessed and dismissed appropriately.
- Time limits, moving content, flashing, and animation do not create avoidable barriers.
- Authentication does not rely on an inaccessible cognitive test where alternatives are required.
- Help mechanisms are consistently located where applicable.

## Understandable
- Page and content language are identified correctly.
- Labels, instructions, and error messages are clear and specific.
- Required fields, formats, and consequences are explained before avoidable errors occur.
- Navigation and repeated patterns are predictable.
- Input errors identify the affected field and explain how to correct the issue.
- Users are not asked to re-enter information unnecessarily.
- Unexpected context changes do not occur merely because a control receives focus or input.

## Robust
- Semantic elements and accessible names, roles, and states are implemented.
- Dynamic status changes are exposed to assistive technology where appropriate.
- Custom components work with supported browsers and assistive technologies.
- Markup and component behaviour follow platform accessibility patterns.

## Motion, animation, and advanced interaction checks
- Every essential interaction is operable by keyboard and has a visible, logical focus state.
- Animated content does not create avoidable distraction, vestibular discomfort, flashing risk, or time pressure.
- Respect the user's reduced-motion preference and provide a meaningful non-motion experience.
- Hover-only content has a touch, keyboard, and assistive-technology equivalent.
- Loading skeletons do not replace accessible status communication; announce meaningful asynchronous state changes where appropriate.
- Resizing, drag, scroll-linked, canvas, 3D, and immersive interactions have understandable alternatives where needed.
- Decorative effects do not reduce text contrast, obscure controls, or interfere with reading and task completion.

## Test beyond automated scans
Combine automated checks with manual review. At minimum, evaluate keyboard operation, focus visibility/order, zoom/reflow, contrast, names/roles/states, forms and errors, and critical task flows. Include screen-reader testing and people with relevant lived experience when risk, scope, or assurance needs justify it. Automated tools can identify some issues but cannot establish accessibility by themselves.

## Record findings
For each issue capture:
- Page, component, and user task.
- Applicable WCAG criterion or other requirement, if identified.
- Test method, environment, and assistive technology.
- Expected and actual result.
- Evidence and reproducible steps.
- Severity, user impact, and scope.
- Owner, remediation, and retest result.

## Sources
- W3C, Web Content Accessibility Guidelines (WCAG) 2.2: https://www.w3.org/TR/WCAG22/
- W3C Web Accessibility Initiative, WCAG overview: https://www.w3.org/WAI/standards-guidelines/wcag/
