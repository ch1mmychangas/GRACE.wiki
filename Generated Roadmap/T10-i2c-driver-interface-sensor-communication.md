---
key: T10
title: "TODO: I2C driver interface: sensor communication"
labels: todo, track:firmware
milestone: Phase 1 - Foundations
blocked_by: T09
---
**Whiteboard:** Section 5, "Establishing communication with sensors via I2C. Driver interface."

### Where this sits
Last firmware-foundation box before Gate 1. The ToF sensor ({{T12}}) and possibly the display ({{T17}}) share this bus.

### Decisions this TODO has to produce
- Bus pins and speed.
- Device list and addresses.
- How bus errors surface through the interfaces from {{T09}}.

### Learning sub-issues
{{L15}}
