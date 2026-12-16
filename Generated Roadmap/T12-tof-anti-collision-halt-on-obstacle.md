---
key: T12
title: "TODO: ToF anti-collision: halt on obstacle"
labels: todo, track:controls
milestone: Phase 2 - Motor commands
blocked_by: T10, X01
---
**Whiteboard:** Section 3, "Implementing safety features. ToF anti-collision."

### Where this sits
After Gate 1 (firmware foundation and bench). Part of Gate 2. Its halt is also what {{T18}} has to reconcile with presets.

### Decisions this TODO has to produce
- Sensor count and placement.
- Stop distance for each axis and direction.
- Behavior when the sensor itself fails.
- Whether the ToF stop overrides every other command.

### Learning sub-issues
{{L18}}, {{L19}}
