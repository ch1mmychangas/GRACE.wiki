---
key: L10
title: "Learn: exporting and shrinking a model for the target runtime"
parent: T06
labels: learning, track:ai
blocked_by: L05, L07
---
**Feeds:** {{T06}} Optimize for 30 fps | **Can start:** after {{L05}} and {{L07}}

### Why this matters
Once {{T04}} says what runs on the camera, the trained PyTorch model has to be exported to that runtime, and the team should know what "1-2 MB" actually refers to.

### Questions to answer (read with these open)
- [ ] How many parameters does a small classifier with 63 inputs have? At 4 bytes per float32 parameter, how big is the file? Is the 1-2 MB target about this model or about the landmark models?
- [ ] What is ONNX, and what does `torch.onnx.export(..., dynamo=True)` produce?
- [ ] How do you check that the exported model gives the same outputs as the PyTorch one?
- [ ] How does OpenCV's `cv2.dnn` load and run an ONNX model?
- [ ] What does quantization trade away, and is it worth it for a model this small?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Export a PyTorch model to ONNX](https://docs.pytorch.org/tutorials/beginner/onnx/export_simple_model_to_onnx_tutorial.html) | Whole tutorial | The recommended exporter; checking outputs with ONNX Runtime |
| [OpenCV: PyTorch classification models in OpenCV Python](https://docs.opencv.org/4.x/dc/d70/pytorch_cls_tutorial_dnn_conversion.html) | Conversion and inference sections | `cv.dnn.readNetFromONNX`; comparing outputs |
| [MediaPipe Model Maker GestureRecognizer API](https://developers.google.com/edge/api/mediapipe/python/mediapipe_model_maker/gesture_recognizer/GestureRecognizer) | The export notes | Google ships its custom gesture classifier unquantized because it's already small |

### Skip for now
The TorchScript-based exporter (no longer recommended) and quantization-aware training.

### Done when
- [ ] Answers posted as a comment, with the parameter count and file size of a toy model and proof that exported outputs match.
