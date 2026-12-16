---
key: T09
title: "TODO: C++ adapter pattern: hardware interfaces"
labels: todo, track:firmware
milestone: Phase 1 - Foundations
blocked_by: T08
---
**Whiteboard:** Section 5, "How we'll be implementing the system architecture using C++/Ino. Adapter pattern for interfaces."

### Where this sits
After {{T08}}; before {{T10}}. The payoff: the same safety and preset logic runs against real sensors on the bench and against fakes on a laptop ({{T19}}).

### Decisions this TODO has to produce
- Which hardware roles get an interface.
- What each interface must report, errors included.
- Where the fakes live.

### Learning sub-issues
{{L14}}
