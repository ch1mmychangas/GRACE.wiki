---
key: T06
title: "TODO: Optimize for 30 fps on the Limelight"
labels: todo, track:ai
milestone: Phase 1 - Foundations
blocked_by: T04, T05
---
**Whiteboard:** Section 7, "Optimizing the AI model size/performance to run on the Limelight's hardware. Goal: 30fps."

### Where this sits
Needs the runtime answer from {{T04}} and a trained model from {{T05}}. Feeds {{T07}}.

### Decisions this TODO has to produce
- Where the time goes, measured rather than guessed.
- Which runtime the model runs in.
- What the "1-2 MB" target applies to: our classifier alone, or the whole landmark pipeline.
- The input resolution we accept.

### Learning sub-issues
{{L09}}, {{L10}}
