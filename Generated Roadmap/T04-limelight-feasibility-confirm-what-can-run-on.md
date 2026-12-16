---
key: T04
title: "TODO (new): Limelight feasibility: confirm what can run on the camera"
labels: todo, track:ai, risk
milestone: Phase 1 - Foundations
blocked_by:
---
**Not on the original whiteboard.** The plan assumes our hand-landmark pipeline runs on the Limelight at 30 fps. Limelight's docs list OpenCV and numpy for Python pipelines; MediaPipe and PyTorch aren't mentioned. If they can't run there, {{T06}} changes completely, so this is a short spike to do first, not last.

### Where this sits
Nothing blocks it. {{T06}} waits on its answer.

### Decisions this TODO has to produce
- Can our pipeline run on the Limelight? With which runtime?
- If not, what is plan B, and who decides?

### Learning sub-issues
{{L05}}
