---
key: T08
title: "TODO: Firmware architecture: setup/loop diagram"
labels: todo, track:firmware
milestone: Phase 1 - Foundations
blocked_by:
---
**Whiteboard:** Section 5, "Diagram how the system will operate based on the setup/loop framework that Arduino provides" (also for the portfolio)

### Where this sits
First box of the firmware lane; nothing blocks it. Feeds {{T09}}, then {{T10}}, then Gate 1.

### Decisions this TODO has to produce
- What runs on every loop pass, and at what rate.
- What, if anything, runs as a separate FreeRTOS task.
- How safety checks are guaranteed to run even when something else is slow.
- The diagram format, kept in the repo so it stays current.

### Learning sub-issues
{{L12}}, {{L13}}
