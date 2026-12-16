---
key: L06
title: "Learn: how MediaPipe describes a hand (landmarks, coordinates, running modes)"
parent: T05
labels: learning, track:ai, start-now
blocked_by:
---
**Feeds:** {{T05}} Landmark model | **Can start:** now

### Why this matters
Our classifier, the 30 fps budget and the motor commands all consume this output. Know exactly what's in it.

### Questions to answer (read with these open)
- [ ] What are the 21 landmarks, and what do x, y and z each mean (units, origin, what z is measured from)?
- [ ] What's the difference between image landmarks and world landmarks? Which suits a classifier that shouldn't care where the hand is in the frame?
- [ ] What are the IMAGE, VIDEO and LIVE_STREAM running modes? Which fits a camera feed, and why do two of them need timestamps?
- [ ] What do `min_hand_detection_confidence`, `min_hand_presence_confidence` and `min_tracking_confidence` control? When does the slower palm detector run again?
- [ ] What does "handedness" report? Does it assume a mirrored (selfie) image?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Hand Landmarker overview](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) | Features, configuration options, models | The landmark diagram; what each option does; the two models in the bundle |
| [Hand Landmarker Python guide](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker/python) | Running the task, handling results | Running modes, timestamps, result structure |
| [OpenCV: Getting Started with Videos](https://docs.opencv.org/4.x/dd/d43/tutorial_py_video_display.html) | "Capture Video from Camera" | Reading webcam frames to feed the landmarker |

### Skip for now
The Android and Web guides; drawing utilities beyond a quick visualization.

### Try it (throwaway)
Run the landmarker on a laptop webcam and print the wrist and index-fingertip values while you move your hand toward and away from the camera. Watch what z does.

### Done when
- [ ] Answers posted as a comment, with a log snippet or screenshot from the try-it.
