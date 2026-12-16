---
key: L02
title: "Learn: how to measure a gesture classifier, and which mistakes matter most"
parent: T02
labels: learning, track:gcs, start-now
blocked_by:
---
**Feeds:** {{T02}} GCS test criteria | **Can start:** now

### Why this matters
"95% accurate" can hide a system that moves the C-arm when nobody asked it to.

### Questions to answer (read with these open)
- [ ] What is a confusion matrix, and how would you read one with 8 or more gestures?
- [ ] On a C-arm, which is worse: a false positive (it moves when nobody meant it to) or a false negative (it ignores a real command)? Which metric tracks each?
- [ ] Why can accuracy look great when most frames are "none"?
- [ ] Why do frames from one recording session leak between training and test sets, and how should test data be collected instead?
- [ ] What variety must the test set cover to represent a real OR: different people, skin tones, nitrile gloves, lighting, distance from the camera?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [ML Crash Course: accuracy, precision, recall](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall) | Whole page and the "check your understanding" questions | Definitions; when to favor precision or recall; F1 |
| [ML Crash Course: dividing the original dataset](https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets) | Whole page | Training, validation and test roles; duplicates; what makes a test set representative |

### Skip for now
ROC/AUC (unless curious) and regression metrics.

### Done when
- [ ] Answers posted as a comment here.
- [ ] A draft list of metrics you'd propose for {{T02}} (no target numbers yet).
