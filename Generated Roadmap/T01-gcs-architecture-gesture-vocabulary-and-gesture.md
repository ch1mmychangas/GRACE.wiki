---
key: T01
title: "TODO: GCS architecture: gesture vocabulary and gesture-to-command flow"
labels: todo, track:gcs
milestone: Phase 1 - Foundations
blocked_by:
---
**Whiteboard:** Section 6, Gesture Control System
**Flowchart:** Gesture control system lane, first box

### Where this sits
Nothing blocks this, and two things wait on it. {{T05}} can learn now but can't record *our* training data until the gesture set exists, and {{T02}} can't define "acceptable" until it knows what's being recognized.

### Decisions this TODO has to produce
- The gesture vocabulary: which gestures, and what each one means in each mode (plane select, move, menu, stop).
- How the system tells an intentional command apart from a hand that just happens to be in view.
- What happens with no hand, two hands, or a low-confidence frame.
- Which steps run on the Limelight and which on the ESP32 (agree this with {{T03}}).

### Learning sub-issues
{{L01}}
