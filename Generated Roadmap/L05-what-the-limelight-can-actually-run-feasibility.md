---
key: L05
title: "Learn: what the Limelight can actually run (feasibility spike)"
parent: T04
labels: learning, track:ai, start-now, risk, needs-hardware
blocked_by:
---
**Feeds:** {{T04}} Limelight feasibility | **Can start:** now (the reading); the import test needs the camera

### Why this matters
Every other AI task assumes an answer to this question.

### Questions to answer (read with these open)
- [ ] Which Limelight model do we have (3, 3G, 4)? Is a Coral or Hailo accelerator attached?
- [ ] Inside a SnapScript, does `import mediapipe` work? `import torch`? Answer by trying: a few lines that attempt the imports and report the result through `llpython` are enough.
- [ ] If not, which parts of our pipeline could run with OpenCV and numpy alone? (OpenCV's `cv2.dnn` can load ONNX models, and a small fully connected classifier is only matrix multiplies.)
- [ ] OpenCV Zoo hosts ONNX ports of MediaPipe's palm detector and hand-pose model. Which OpenCV version do they need, and does our Limelight have it?
- [ ] Which resolution and frame-rate modes does the camera offer? What do the built-in neural pipelines support?
- [ ] What's plan B if the answer is "no"? (For example, the Limelight streams video to a laptop or single-board computer that runs the model.)

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Limelight 4 specs](https://docs.limelightvision.io/docs/docs-limelight/getting-started/limelight-4) | Specs, the "Python" and neural network lines | OpenCV version; the Hailo add-on and its power requirement; camera modes |
| [Limelight hardware comparison](https://docs.limelightvision.io/docs/docs-limelight/getting-started/hardware-comparison) | The table | Which model we have and its ports |
| [Python SnapScript pipelines](https://docs.limelightvision.io/docs/docs-limelight/pipeline-python/snapscript-pipelines) | Whole page | The sandbox: what's available; `runPipeline` runs once per frame |
| [Limelight neural network pipelines](https://docs.limelightvision.io/docs/docs-limelight/pipeline-neural/getting-started-with-neural-networks) | Whole page | What the built-in pipelines do (detector and classifier) and which accelerator they need |
| [OpenCV Zoo: MediaPipe hand pose (ONNX)](https://huggingface.co/opencv/opencv_zoo/tree/main/models/handpose_estimation_mediapipe) | README and `demo.py` | A MediaPipe-derived landmark model that runs through `cv2.dnn`; the OpenCV version check at the top of the demo |

### Skip for now
AprilTag, retroreflective, and FRC tutorial pages.

### Done when
- [ ] Comment with: (1) model and accelerator, (2) import-test results, (3) measured fps of anything you got running, (4) a recommended path or plan B for the team to decide on {{T04}}.
