---
key: L16
title: "Learn: PID concepts and tuning intuition, using simulators (no hardware)"
parent: T11
labels: learning, track:controls, start-now
blocked_by:
---
**Feeds:** {{T11}} PID research | **Can start:** now

### Why this matters
The whiteboard already sketches P, I and D. This turns those notes into tuning intuition before there's an arm to break.

### Questions to answer (read with these open)
- [ ] What does each of P, I and D do to rise time, overshoot and steady-state error?
- [ ] Which of our axes work against gravity and behave like the "vertical arm" example? What does feedforward add there?
- [ ] Why does the WPILib material say many mechanisms don't need the I term at all?
- [ ] In the interactive simulators, what does too much P look like? Too much D?
- [ ] Is MATLAB/Simulink worth it here? What would you need to know about the motors and loads to model them?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [WPILib: Introduction to PID](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/introduction-to-pid.html) | Whole page | What each term does; response types |
| [WPILib: Tuning a Turret Position Controller](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/tuning-turret.html) | Do the interactive simulation | Position control with no gravity |
| [WPILib: Tuning a Vertical Arm Position Controller](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/tuning-vertical-arm.html) | Do the interactive simulation | Gravity feedforward plus PID |
| [Control Tutorials for MATLAB and Simulink: PID Controller Design](https://ctms.engin.umich.edu/CTMS/index.php?example=Introduction&section=ControlPID) | The P, PI, PD and PID sections | The MATLAB route the whiteboard asks about |
| [MathWorks: interactive live-script versions of the same tutorials](https://www.mathworks.com/campaigns/products/control-tutorials.html) | "Introduction: PID Controller Design" | The same material, runnable in MATLAB Online |

### Skip for now
WPILib's Java and C++ classes, and the state-space pages.

### Done when
- [ ] Answers posted as a comment, with screenshots of your tuned simulations and the gains you settled on.
