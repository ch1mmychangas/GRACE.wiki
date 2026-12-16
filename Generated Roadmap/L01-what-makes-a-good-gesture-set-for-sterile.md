---
key: L01
title: "Learn: what makes a good gesture set for sterile, safety-critical control"
parent: T01
labels: learning, track:gcs, start-now
blocked_by:
---
**Feeds:** {{T01}} GCS architecture | **Can start:** now

### Why this matters
The gesture set is the contract between the AI lane and the firmware lane. The model can only learn gestures you define, and every gesture you add is one more pair that can be confused.

### Questions to answer (read with these open)
- [ ] How does the system know someone *means* to command it, and isn't just gesturing while talking to a colleague? Look for "engagement" or "clutch" ideas.
- [ ] How many distinct commands do we really need? Count: 5 axes x 2 directions, plane select, menu, save/recall, stop. Can modes reduce that count?
- [ ] Which gesture pairs would look alike as 21 landmarks (for example, differing by one finger)?
- [ ] Why do gesture datasets include a "none" class, and what belongs in it?
- [ ] What does an operating room add: gloves, gowns, a team standing close, one hand busy, a sterile field?
- [ ] What should "stop" be, and should it work in every mode?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Touchless Interaction in Surgery (O'Hara et al., Communications of the ACM)](https://www.microsoft.com/en-us/research/publication/touchless-interaction-in-surgery/) | Key insights, and the sections on gesture design and sterile practice | Constraints the OR puts on gestures; how they handled engagement |
| [MediaPipe Gesture Recognizer overview](https://developers.google.com/edge/mediapipe/solutions/vision/gesture_recognizer) | Canned gesture list, configuration options | What a production gesture system exposes as knobs (score threshold, allowlist); the "None" category |
| [Gesture Recognizer customization guide](https://developers.google.com/edge/mediapipe/solutions/customization/gesture_recognizer) | "Get the dataset" | The required `none` label and what it stands for |
| [On-device Real-time Hand Gesture Recognition (Google, arXiv 2111.00038)](https://arxiv.org/abs/2111.00038) | Introduction and the gesture classifier section | Why classify keypoints instead of pixels; running the classifier only while a hand is tracked |

### Skip for now
Training code (that's {{L08}}), and the paper's dataset statistics.

### Done when
- [ ] Answers posted as a comment here (bullets are fine).
- [ ] A short list of "constraints our gesture set must satisfy" posted on {{T01}}, so the team can pick the vocabulary together.
