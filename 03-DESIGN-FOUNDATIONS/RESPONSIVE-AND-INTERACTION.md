# Responsive and Interaction Foundations

## Responsive approach
Use the approved hybrid model. Start with content, tasks, and available space—not a fixed device list. Define breakpoints where layout or interaction stops working.

Consider:
- Fluid grids and flexible dimensions.
- Content-driven wrapping and reflow.
- Readable text measures and touch target spacing.
- Navigation changes based on task and available space.
- Images, tables, charts, and dense data at constrained widths.
- Zoom, text resizing, orientation, and reduced-motion settings.

## Interaction states
For each interactive component, consider default, hover (where applicable), focus-visible, active, disabled, loading, success, error, empty, and selected states. Include only states relevant to the component.

## Input and feedback
Support keyboard, pointer, touch, and assistive technology. Make focus visible and logical. Provide timely feedback and prevent duplicate or destructive actions where possible.

## Motion
Motion should communicate hierarchy, continuity, cause and effect, or state change. Respect reduced-motion preferences. Avoid motion that delays tasks, causes distraction, or exists only as decoration.

## Validation
Test representative viewport widths and real content, not just named device presets. Check keyboard flow, focus, zoom/reflow, touch usability, loading, error recovery, and reduced motion. Record devices, browsers, assistive technology, and limitations actually tested.
