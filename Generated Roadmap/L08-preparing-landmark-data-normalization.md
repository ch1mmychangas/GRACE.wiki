---
key: L08
title: "Learn: preparing landmark data (normalization, handedness, collecting a dataset)"
parent: T05
labels: learning, track:ai
blocked_by: L06
---
**Feeds:** {{T05}} Landmark model | **Can start:** after {{L06}}. Recording our dataset waits for the gesture set in {{T01}}.

### Why this matters
Raw landmark coordinates change when the hand moves across the frame or toward the camera, even though the gesture hasn't changed. How inputs are prepared decides whether the model learns the gesture or learns where people stood.

### Questions to answer (read with these open)
- [ ] Why convert landmarks to positions relative to the wrist? What does dividing by a hand-size measure fix?
- [ ] Is z reliable enough to use? Compare with what you saw in the {{L06}} try-it.
- [ ] Left and right hands: mirror one into the other, or keep them separate?
- [ ] How do the projects below record training samples (a key press saves a row)? What goes wrong if one person records all the data?
- [ ] How much data per gesture, per person and per condition (gloves, lighting) is typical? How will you keep test-set people out of the training set (see {{L02}})?
- [ ] Why do these projects include a "none" or background class?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [kinivi/hand-gesture-recognition-mediapipe](https://github.com/kinivi/hand-gesture-recognition-mediapipe) | README training sections; the landmark pre-processing function in `app.py` | A working keypoint-classifier pipeline: logging mode, relative and normalized coordinates, a small MLP |
| [On-device Real-time Hand Gesture Recognition](https://arxiv.org/abs/2111.00038) | The gesture classifier sections | Why keypoints beat pixels; how they handle alignment |
| [Gesture Recognizer customization guide](https://developers.google.com/edge/mediapipe/solutions/customization/gesture_recognizer) | "Get the dataset", loading and splitting | One folder per label, the `none` label, an 80/10/10 split |

Note: the kinivi repo uses TensorFlow, not PyTorch. Read it for the data handling, not the framework.

### Skip for now
The point-history (motion) classifier in the kinivi repo, unless the gesture set in {{T01}} includes moving gestures.

### Done when
- [ ] Answers posted as a comment here.
- [ ] A proposed data-collection protocol (who records, how many samples, which conditions) for the team to review. Collecting waits for {{T01}}.
