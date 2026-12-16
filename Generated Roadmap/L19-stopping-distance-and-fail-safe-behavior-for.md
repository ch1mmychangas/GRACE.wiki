---
key: L19
title: "Learn: stopping distance and fail-safe behavior for the anti-collision stop"
parent: T12
labels: learning, track:controls
blocked_by: L18
---
**Feeds:** {{T12}} ToF anti-collision | **Can start:** after {{L18}}

### Why this matters
"Halt on obstacle" has to finish before contact. Whether it can depends on arithmetic you can do now, before any hardware exists.

### Questions to answer (read with these open)
- [ ] Stopping distance is roughly speed x (sensor period + loop delay + message delay) + braking distance. Which of these do we know, and which have to be measured?
- [ ] What does a deceleration limit (a motion profile) add to braking distance?
- [ ] If the sensor stops answering (I2C error, timeout), should the arm stop? Can stopping be the default when data is missing?
- [ ] Does a ToF stop override every other command, presets and gestures included? Who can clear it?
- [ ] Which axes can move toward the patient or table, and which directions are always safe?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [WPILib: Trapezoidal Motion Profiles](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/trapezoidal-profiles.html) | The constraints section | Maximum velocity and acceleration as design limits |
| [arduino-esp32 I2C API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html) | `endTransmission` return values | How a missing sensor shows up in code |

### Done when
- [ ] A worked stopping-distance estimate with placeholder numbers, plus the list of numbers hardware must supply (add them to {{X01}}).
