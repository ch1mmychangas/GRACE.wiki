---
key: L23
title: "Learn: smoothing motion (slew-rate limits, trapezoidal profiles, pairing them with PID)"
parent: T14
labels: learning, track:controls
blocked_by: L16
---
**Feeds:** {{T14}} Smoothing and PID | **Can start:** after {{L16}}

### Why this matters
Gesture commands and presets both ask for sudden changes. Smoothing decides whether the arm glides or jerks, and on a full-scale C-arm that matters.

### Questions to answer (read with these open)
- [ ] Smoothing the *command* and filtering the *measurement* are different problems. Which does each resource address?
- [ ] When is a slew-rate limiter enough, and when do you need a full trapezoidal profile? (Connect this to velocity versus position commands in {{L11}}.)
- [ ] How does a motion profile feed setpoints to a PID loop step by step?
- [ ] Why do the WPILib docs call feedback-only control a poor fit for vertical mechanisms?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [WPILib: Slew Rate Limiter](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/filters/slew-rate-limiter.html) | Whole page | A rate limit as a simple motion profile |
| [WPILib: Trapezoidal Motion Profiles](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/trapezoidal-profiles.html) | Whole page | Constraints; sampling a profile over time |
| [WPILib: Tuning a Vertical Elevator with Motion Profiling](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/tuning-elevator.html) | Do the simulation | Profile plus feedback under gravity |

### Done when
- [ ] Answers posted as a comment, with the smoother you'd propose for gesture moves and for preset moves.
