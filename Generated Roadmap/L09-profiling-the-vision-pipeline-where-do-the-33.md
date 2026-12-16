---
key: L09
title: "Learn: profiling the vision pipeline (where do the 33 ms go?)"
parent: T06
labels: learning, track:ai
blocked_by: L06
---
**Feeds:** {{T06}} Optimize for 30 fps | **Can start:** after {{L06}}

### Why this matters
At 30 fps each frame gets about 33 ms. Optimizing the wrong stage wastes weeks; measuring first takes an afternoon.

### Questions to answer (read with these open)
- [ ] Split one frame into stages: capture, palm detection, landmark model, our classifier, sending the result. Which do you expect to dominate? Then measure it.
- [ ] MediaPipe skips palm detection while tracking succeeds. How often does it run again in your test, and what does that do to the average frame versus the worst frame?
- [ ] Average or worst-case (95th percentile) frame time: which one matters for a controller?
- [ ] Does lowering the camera resolution change the landmark model's cost, or only the detector's? Look at the model input shapes listed in the docs.

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Gesture Recognizer overview](https://developers.google.com/edge/mediapipe/solutions/vision/gesture_recognizer) | Models section | Model input shapes; palm detection is the expensive step and is skipped while tracking |
| [Hand Landmarker overview](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) | Configuration options | Which confidence setting triggers detection again |
| [Python `time.perf_counter`](https://docs.python.org/3/library/time.html#time.perf_counter) | The function entry | Timing each stage |

### Done when
- [ ] A timing table (stage | mean ms | 95th percentile ms) from a laptop, posted on {{T06}}. Repeat on the Limelight once {{T04}} has an answer.
