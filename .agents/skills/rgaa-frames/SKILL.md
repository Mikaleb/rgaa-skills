---
name: rgaa-frames
description: Perform frontend accessibility checks on frames (iframe, frame) based on the French RGAA 4.1.2 criteria (2.1 to 2.2).
---

# RGAA 4.1.2 - Frames (Theme 2, Crit 2.1-2.2)

Ensure frame elements are accessible to assistive technologies.

## Quick Start
- **Every Frame**: Must have a descriptive `title="..."` attribute. (e.g. `title="YouTube Video Player"`).

## Workflow
1. **Identify Frame Elements**: Find all `<iframe>` and `<frame>` tags in the page layout.
2. **Apply Naming Requirements**:
   - Check if the frame has a `title` attribute -> [Crit 2.1 (Title existence)](REFERENCE.md#21-does-each-frame-have-a-frame-title-criterion-21).
   - Check if the title text accurately describes its purpose -> [Crit 2.2 (Title relevance)](REFERENCE.md#22-for-each-frame-with-a-frame-title-is-that-frame-title-relevant-criterion-22).
3. **Verify Examples**: Refer to [EXAMPLES.md](EXAMPLES.md) for compliant and non-compliant code.

## References
- [View detailed tests and WCAG mapping (REFERENCE.md)](REFERENCE.md)
- [View code templates (EXAMPLES.md)](EXAMPLES.md)
