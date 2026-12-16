---
key: T13
title: "TODO: Axis limits and motion: potentiometer axes and limit-switch axes"
labels: todo, track:controls
milestone: Phase 2 - Motor commands
blocked_by: T10, X01
---
**Whiteboard:** Section 3, "Implement the enforcement of artificial limits and movement for axial and lateral (via potentiometer)" and "Implement the movement of the orbital, vertical, longitudinal (via limit switch)"

### Where this sits
After Gate 1. Feeds {{T14}}.

### Decisions this TODO has to produce
- How potentiometer readings become angles, and how they're calibrated.
- Soft-limit margins.
- Limit switch wiring and handling.
- The motor driver interface for each axis.

### Learning sub-issues
{{L20}}, {{L21}}, {{L22}}
