---
key: L03
title: "Learn: measuring frame rate and end-to-end latency, and writing testable criteria"
parent: T02
labels: learning, track:gcs, start-now
blocked_by:
---
**Feeds:** {{T02}} GCS test criteria | **Can start:** now

### Why this matters
"30 fps" and "the arm responds quickly" only mean something once everyone measures them the same way.

### Questions to answer (read with these open)
- [ ] What's the difference between throughput (frames per second) and latency (milliseconds from gesture to motion)? Can a system run at 30 fps and still have 300 ms of latency?
- [ ] Where are the timestamps in our pipeline: capture, landmarks, classification, message sent, ESP32 receives, motor starts? Which can we measure directly?
- [ ] Which latency and fps numbers does the Limelight already report for free?
- [ ] How do you write a criterion so two people testing it get the same result (conditions, number of trials, pass threshold)?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Python `time.perf_counter`](https://docs.python.org/3/library/time.html#time.perf_counter) | The function entry | Why this is the clock for timing intervals |
| [Limelight Modbus API](https://docs.limelightvision.io/docs/docs-limelight/apis/modbus) | Input registers 0 to 11 | `currentFPS`, `captureLatency`, `targetLatency`: what the camera reports about itself |
| [Arduino Blink Without Delay](https://docs.arduino.cc/built-in-examples/digital/BlinkWithoutDelay/) | The `millis()` explanation | How the ESP32 side can timestamp events |

### Done when
- [ ] Answers posted as a comment here.
- [ ] A draft table for {{T02}}: criterion | how it's measured | under what conditions.
