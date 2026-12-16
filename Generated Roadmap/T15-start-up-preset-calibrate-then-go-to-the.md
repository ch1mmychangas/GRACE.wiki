---
key: T15
title: "TODO: Start-up preset: calibrate, then go to the default position"
labels: todo, track:presets
milestone: Phase 3 - Mapping and presets
blocked_by: T12, T14
---
**Whiteboard:** Section 4, "Start-up preset. Calibrating. Default position."

### Where this sits
Needs the software architecture and working motor commands (Gate 2). First in the presets chain: {{T15}}, {{T16}}, {{T17}}, {{T18}}.

### Decisions this TODO has to produce
- Homing order and method for each axis.
- What's stored in flash and what's recomputed at boot.
- The default position.
- What happens if calibration fails.

### Learning sub-issues
{{L24}}
