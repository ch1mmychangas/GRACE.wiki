---
key: T05
title: "TODO: Landmark model: train a classifier on x,y,z hand landmarks"
labels: todo, track:ai
milestone: Phase 1 - Foundations
blocked_by: T01
---
**Whiteboard:** Section 7, "Converting the AI model to use landmark positions"

### Where this sits
Learning starts now. Recording *our* training data waits for the gesture set from {{T01}}. Feeds {{T06}}.

### Decisions this TODO has to produce
- Input features: which landmarks, which coordinates, how they're normalized.
- How left and right hands are handled.
- Dataset size per gesture, per person, per condition.
- Model size, and how it's evaluated (using the criteria from {{T02}}).

### Learning sub-issues
{{L06}}, {{L07}}, {{L08}}
