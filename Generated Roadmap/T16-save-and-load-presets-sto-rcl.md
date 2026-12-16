---
key: T16
title: "TODO: Save and load presets (STO / RCL)"
labels: todo, track:presets
milestone: Phase 3 - Mapping and presets
blocked_by: T15
---
**Whiteboard:** Section 4, "System for remembering presets (Save)" and "System for executing commands to do a preset (Loading)". Like the TI-30Xa's STO and RCL: store the current position in one of three slots, and recall drives the arm there from wherever it is.

### Where this sits
After {{T15}}. Feeds {{T17}}.

### Decisions this TODO has to produce
- What a "position" is (five numbers, with units).
- How slots are stored.
- How the arm moves to a preset: all axes together or in sequence.
- What happens to a preset that's outside the current limits.

### Learning sub-issues
{{L25}}
