---
key: L22
title: "Learn: commanding our motors from the ESP32 (driver interface and PWM)"
parent: T13
labels: learning, track:controls, start-now, needs-hardware
blocked_by:
---
**Feeds:** {{T13}} Axis limits and motion | **Can start:** now (ask hardware first)

### Why this matters
Motion code depends on the driver. A DC motor driver usually wants PWM plus direction; a stepper driver wants step and direction pulses. Find out which before writing anything.

### Questions for hardware (via {{X01}})
- [ ] Which motor and driver on each axis? Which inputs does the driver take, and what PWM frequency does it accept?
- [ ] Is there a brake? What does each axis do when power is cut, especially the vertical and orbital axes under gravity?

### Questions to answer (read with these open)
- [ ] How do `ledcAttach` and `ledcWrite` set frequency, resolution and duty cycle?
- [ ] What changed in this API in recent core versions, and why do older tutorials use different function names?
- [ ] How many PWM channels does our chip have for five axes?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [arduino-esp32 LEDC](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/ledc.html) | The breaking-change note; `ledcAttach`, `ledcWrite`; the channel table | PWM setup in the current core |
| Motor driver datasheet (from hardware) | Inputs, PWM frequency range, brake and coast | |

### Done when
- [ ] A per-axis table (motor | driver | control signals | safe state when unpowered) posted as a comment.
