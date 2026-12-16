---
key: L17
title: "Learn: PID in real embedded code (sample time, windup, derivative kick, output limits)"
parent: T11
labels: learning, track:controls
blocked_by: L16
---
**Feeds:** {{T11}} PID research | **Can start:** after {{L16}}

### Why this matters
The textbook equation and code that behaves well on a microcontroller differ in a handful of well-known ways. Each one will show up on a C-arm.

### Questions to answer (read with these open)
- [ ] Why does the controller need a fixed sample time, and what happens if `loop()` timing drifts?
- [ ] What is integral windup? What happens to the I term while an axis is held against a limit switch or a ToF stop?
- [ ] What is derivative kick, and why will it appear when a preset suddenly changes the target?
- [ ] How should the output be clamped to what the motor driver accepts?
- [ ] What should happen to the controller's stored state when it's switched off (a fault) and back on?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Improving the Beginner's PID (Brett Beauregard)](http://brettbeauregard.com/blog/2011/04/improving-the-beginners-pid-introduction/) | The whole series; each post is short | Sample time, derivative kick, tuning changes, reset windup, on/off, initialization |
| [WPILib: Common Control Loop Tuning Issues](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/common-control-issues.html) | Whole page | Integral windup and the usual fixes |

### Done when
- [ ] A comment that maps each problem in the series to the moment it would happen on our arm.
