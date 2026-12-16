---
key: T18
title: "TODO: Preset safety: halt, display error, retry"
labels: todo, track:presets
milestone: Phase 3 - Mapping and presets
blocked_by: T17, T12
---
**Whiteboard:** Section 4, "Safety: how to reconcile movements with collision sensing. Halt, then display error, then try again."

### Where this sits
After {{T17}}, and needs the ToF stop from {{T12}}. Feeds {{T19}}.

### Decisions this TODO has to produce
- Which faults clear on their own and which need someone to acknowledge them.
- Retry count, and what changes between retries.
- What each motor does during a fault.
- What the display says.

### Learning sub-issues
{{L27}}
