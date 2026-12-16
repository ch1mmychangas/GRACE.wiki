---
key: L11
title: "Learn: turning flickering per-frame predictions into stable commands"
parent: T07
labels: learning, track:ai
blocked_by: L06
---
**Feeds:** {{T07}} Gesture-to-motor map | **Can start:** after {{L06}}

### Why this matters
The classifier answers 30 times a second and will sometimes be wrong for a frame or two. A motor should never twitch because of one bad frame.

### Questions to answer (read with these open)
- [ ] If predictions go A, A, B, A, A, what should the arm do? How many frames is 100 ms at 30 fps?
- [ ] What is hysteresis, and how is it different from a single confidence threshold?
- [ ] Should a gesture mean "move while held" (velocity) or "move one step" (position)? What does each imply when the hand leaves the frame mid-move?
- [ ] Debouncing a mechanical button and debouncing a classifier are the same idea in time. Read the button version: what carries over?
- [ ] Once a command is chosen, how do you stop the speed from jumping? (Rate limiting.)
- [ ] What's the safe output when there's no hand, two hands, or a stale message?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Gesture Recognizer overview](https://developers.google.com/edge/mediapipe/solutions/vision/gesture_recognizer) | Configuration options | Score threshold; allowlist and denylist |
| [Arduino Debounce example](https://docs.arduino.cc/built-in-examples/digital/Debounce/) | Whole page | The "state must hold for N ms" pattern |
| [WPILib: Slew Rate Limiter](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/filters/slew-rate-limiter.html) | Whole page | Limiting how fast a command can change |

### Skip for now
WPILib's Java and C++ classes: read for the idea.

### Done when
- [ ] Answers posted as a comment, with a small sketch (paper is fine) of the path from "prediction" to "command" that marks the safe default.
