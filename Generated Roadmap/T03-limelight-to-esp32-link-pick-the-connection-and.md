---
key: T03
title: "TODO (new): Limelight to ESP32 link: pick the connection and define the message"
labels: todo, track:gcs, risk
milestone: Phase 1 - Foundations
blocked_by:
---
**Not on the original whiteboard.** Gesture-to-motor mapping ({{T07}}) needs the gesture result to physically reach the ESP32, and nothing on the board owns that yet.

### Where this sits
Nothing blocks it. Deciding it early lets both lanes build against a stand-in (a script that sends fake gestures, a sketch that prints what it receives) long before integration.

### Decisions this TODO has to produce
- Physical link and protocol.
- What each message carries (for example gesture id, confidence, a heartbeat or frame counter).
- What the ESP32 does when messages stop or freeze.
- Who owns the code on each end.

### Learning sub-issues
{{L04}}
