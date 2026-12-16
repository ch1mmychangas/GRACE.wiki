---
key: L18
title: "Learn: our time-of-flight sensor (range, timing, running more than one)"
parent: T12
labels: learning, track:controls, start-now
blocked_by:
---
**Feeds:** {{T12}} ToF anti-collision | **Can start:** now

### Why this matters
The anti-collision stop is only as good as the sensor's rate, range and field of view, and the common ToF sensors all share one I2C address.

### Questions to answer (read with these open)
- [ ] Which ToF part do we have (VL53L0X, VL53L1X, something else)? What are its range, field of view and measurement rate?
- [ ] What is the "timing budget", and how does it trade accuracy for speed?
- [ ] With more than one sensor, how do the XSHUT pins let each one take its own address at boot? What happens to those addresses after a power cycle?
- [ ] What does the library return when nothing is in range, or when the sensor fails?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Adafruit VL53L0X guide](https://learn.adafruit.com/adafruit-vl53l0x-micro-lidar-distance-sensor-breakout) | Overview, Arduino code, connecting multiple sensors | Default address 0x29; using SHUTDOWN/XSHUT to assign addresses |
| [Adafruit VL53L1X guide](https://learn.adafruit.com/adafruit-vl53l1x) | Overview and the multiple-sensor example | The longer-range part; `set_address` |
| Our part's datasheet | Range, field of view, timing budget table | |

If our sensor is a different part, find the same sections in its datasheet.

### Done when
- [ ] A one-paragraph spec summary of our sensor posted as a comment.
