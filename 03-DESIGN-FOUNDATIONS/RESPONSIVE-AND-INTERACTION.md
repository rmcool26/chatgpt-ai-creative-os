# Responsive and Interaction Foundations

## Motion and interaction quality
Treat motion as communication: establish cause and effect, hierarchy, continuity, feedback, spatial relationships, and state change. Choose duration and easing to support the task rather than applying a global animation preset. Consider entry, exit, interruption, loading, success, error, hover, focus, touch, and reduced-motion behaviour.

Use interaction libraries and effects (for example skeletons, card resizing, border beams, staged product demos, and animated primitives) only when they improve comprehension, feedback, orientation, or delight without obscuring content. Check keyboard and pointer parity, focus visibility, semantic roles, screen-reader announcements, performance, and graceful fallback. A decorative effect must never become the only way to access information or complete a task.

## 1. Responsive approach
Use the approved hybrid model. Start with content, tasks, and available space—not a fixed device list. Define breakpoints where content, layout, or interaction stops working.

Consider:
- Fluid grids and flexible dimensions.
- Content-driven wrapping and reflow.
- Readable text measures and spacing.
- Navigation changes based on task and available space.
- Images, tables, charts, and dense data at constrained widths.
- Zoom, text resizing, orientation, and reduced-motion settings.
- Touch, pointer, keyboard, and assistive-technology use.
- Localisation, long labels, and variable content.

Do not treat a named phone, tablet, or desktop preset as proof of responsive quality.

## 2. Layout adaptation
For each key layout decide:
- What remains essential at narrow widths?
- What changes order, alignment, density, or visibility?
- Which content may scroll horizontally, and is that genuinely necessary?
- How do tables, charts, navigation, side panels, and dialogs behave?
- Does zoom or text enlargement cause clipping, overlap, or loss of content?
- Can users complete the same core task without a precision pointer?

Do not simply shrink desktop layouts. Reorganise around the task and available space.

## 3. Interaction states
For each interactive component, consider relevant states:
- Default and hover (where applicable).
- Focus-visible and focus-within.
- Active, pressed, selected, and expanded.
- Disabled and read-only.
- Loading / pending.
- Success / completed.
- Error / invalid.
- Empty / no results.
- Offline / unavailable.

Define what triggers each state, what the user sees, and what action is possible next. Do not add decorative states that have no behavioural meaning.

## 4. Input and feedback
- Support keyboard, pointer, touch, and assistive technology as applicable.
- Keep focus visible, logical, and unobscured.
- Ensure controls expose an accessible name, role, and state.
- Use appropriate native controls and semantic structure where possible.
- Do not make hover the only way to reveal essential information.
- Provide clear feedback for actions and operations that take time.
- Prevent accidental duplicate submissions where appropriate.
- Make errors recoverable and preserve entered data when possible.
- Provide a non-drag alternative when dragging is used for an essential action.
- Avoid unexpected context changes when a control receives focus or input.

## 5. Forms and validation
Specify labels, required/optional status, format hints, validation timing, error placement, correction guidance, and successful submission feedback. Associate errors with the relevant field and provide a summary for long or complex forms where useful. Do not rely on placeholder text as the only label.

## 6. Motion
Motion may communicate hierarchy, continuity, cause and effect, or state change. Define purpose, trigger, duration, and reduced-motion behaviour. Avoid motion that delays tasks, causes distraction, or exists only as decoration. Respect operating-system reduced-motion preferences and provide user control for non-essential ongoing motion.

## 7. Responsive and interaction validation
Test representative widths and real content. Include:
- Narrow, intermediate, and wide layouts based on actual breakpoints.
- Browser zoom and text resizing.
- Keyboard-only task completion and visible focus.
- Touch usability and target spacing.
- Screen reader checks for critical flows where applicable.
- Loading, empty, error, success, and interrupted states.
- Reduced motion and orientation changes.
- Long labels, localisation, and realistic data.

Record actual browser/device/OS, assistive technology, viewport, test method, result, and limitations. Do not claim universal device support from a small test set.
