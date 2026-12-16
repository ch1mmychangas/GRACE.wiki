---
key: T07
title: "TODO: Gesture-to-motor map: turn model output into motor commands"
labels: todo, track:ai
milestone: Phase 3 - Mapping and presets
blocked_by: T03, T06, T12, T14
---
**Whiteboard:** Section 7, "Connecting the AI model's gesture outputs onto the motor commands"

### Where this sits
The point where the lanes meet. Needs the optimized model ({{T06}}), the link ({{T03}}), and working motor commands (Gate 2: {{T12}} and {{T14}}). Feeds {{T19}}.

### Decisions this TODO has to produce
- Velocity-style ("move while held") or step-style commands.
- How many consistent frames before acting.
- What a lost hand or low confidence does.
- Where filtering lives: on the camera or on the ESP32.

### Learning sub-issues
{{L11}}
