---
key: L27
title: "Learn: fault handling (halt, report, retry) and watchdogs"
parent: T18
labels: learning, track:presets, start-now
blocked_by:
---
**Feeds:** {{T18}} Preset safety | **Can start:** now

### Why this matters
"Halt, display error, try again" sounds simple until the obstacle is still there, or the fault happens mid-move on an axis that gravity is pulling down.

### Questions to answer (read with these open)
- [ ] Which faults should clear on their own (the obstacle moved away) and which need a person to acknowledge them?
- [ ] How many retries, how far apart, and what changes between them? When do you give up?
- [ ] During a fault, should each motor brake, hold position under power, or go limp? (Gravity: see {{L22}}.)
- [ ] How does "fault" fit into the state machine from {{L26}}?
- [ ] What is a watchdog timer, and what does the ESP32's task watchdog do when a task stops responding?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [ESP-IDF: Watchdogs](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/wdts.html) | Overview and the Task Watchdog Timer section | What the task and interrupt watchdogs detect, and what happens on timeout |
| [Refactoring Guru: State](https://refactoring.guru/design-patterns/state) | Reuse from {{L26}} | A fault as a state |
| [Improving the Beginner's PID (Brett Beauregard)](http://brettbeauregard.com/blog/2011/04/improving-the-beginners-pid-introduction/) | The on/off and initialization posts | Resuming control cleanly after a halt |

### Done when
- [ ] A fault table posted as a comment: fault | how it's detected | response | how it clears.
