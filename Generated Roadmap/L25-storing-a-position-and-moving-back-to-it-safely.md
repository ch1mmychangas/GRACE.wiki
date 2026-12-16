---
key: L25
title: "Learn: storing a position and moving back to it safely"
parent: T16
labels: learning, track:presets
blocked_by: L24
---
**Feeds:** {{T16}} Save and load presets | **Can start:** after {{L24}}

### Why this matters
Saving five numbers is easy. Recalling them safely, from any starting position, with a person nearby, is the real problem.

### Questions to answer (read with these open)
- [ ] What exactly is "the position"? Five axis values: in which units, from which sensors?
- [ ] How would you store a small struct with `putBytes`, and detect a slot that's corrupt or was never written (a version number, a checksum)?
- [ ] On recall, should all axes move at once or one at a time? What does each mean for collision risk and time?
- [ ] What if a stored preset now falls outside the soft limits because they were recalibrated?
- [ ] How does the recall move use the motion profile from {{L23}}?
- [ ] During a recall, what state is the system in, and which gestures still work? (Stop must.)

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [arduino-esp32 Preferences API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/preferences.html) | `putBytes`, `getBytes`, `getBytesLength`, `isKey` | Storing structs |
| [WPILib: Trapezoidal Motion Profiles](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/trapezoidal-profiles.html) | Start and goal states | Moving from the current state to a goal |
| [Refactoring Guru: State](https://refactoring.guru/design-patterns/state) | The Problem section (finite-state machines) | "Moving to preset" as a state with its own rules |

### Done when
- [ ] Answers posted as a comment, with a draft list of preset-related states and transitions.
