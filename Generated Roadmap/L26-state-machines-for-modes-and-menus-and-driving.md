---
key: L26
title: "Learn: state machines for modes and menus, and driving a small display without stalling the loop"
parent: T17
labels: learning, track:presets, start-now
blocked_by:
---
**Feeds:** {{T17}} Preset menu and display | **Can start:** now

### Why this matters
"Lateral plane", "menu", "saving", "moving to preset 2" and "error" are states. Written as a state machine, gesture meanings stay unambiguous and the display almost writes itself.

### Questions to answer (read with these open)
- [ ] What are states, events and transitions? List ours.
- [ ] How is the State pattern different from one big `switch` on an enum? Which suits five or six states?
- [ ] Which gestures are valid in which state, and what happens to an invalid one?
- [ ] Which display do we have, and how is it connected? If it's I2C, it shares the bus with the ToF sensor (see {{L15}}).
- [ ] How long does a full-screen redraw take, and what happens to the control loop meanwhile? Measure it with `micros()` before and after.

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Refactoring Guru: State](https://refactoring.guru/design-patterns/state) | Problem, Solution, Structure | Finite-state-machine ideas and the State pattern |
| [Mermaid state diagrams](https://mermaid.js.org/syntax/stateDiagram.html) | The basics | Documenting the state machine where GitHub renders it |
| [Adafruit GFX Graphics Library](https://learn.adafruit.com/adafruit-gfx-graphics-library) | Overview, graphics primitives, text | A drawing API shared by many small displays |

### Done when
- [ ] Answers posted as a comment, with a Mermaid state diagram of modes and menus posted on {{T17}}.
