---
key: L21
title: "Learn: limit switches (fail-safe wiring, debouncing, interrupts or polling)"
parent: T13
labels: learning, track:controls, start-now
blocked_by:
---
**Feeds:** {{T13}} Axis limits and motion | **Can start:** now

### Why this matters
On three axes the limit switch is the last thing between motion and a hard stop. How it's wired and read decides what happens when a wire breaks.

### Questions to answer (read with these open)
- [ ] Normally open or normally closed: if a wire breaks, which one reads as "limit reached"? Which is fail-safe?
- [ ] What does `INPUT_PULLUP` do, and which logic level means "pressed" with it?
- [ ] Why do switch contacts bounce, and how does the Debounce example handle it?
- [ ] Interrupt or poll on every loop pass? What are the rules for code inside an interrupt routine (keep it short; `volatile` shared variables)?
- [ ] How are limit switches used for homing at start-up ({{T15}})?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Arduino Debounce](https://docs.arduino.cc/built-in-examples/digital/Debounce/) | Whole page | Time-based debouncing |
| [Arduino attachInterrupt()](https://docs.arduino.cc/language-reference/en/functions/external-interrupts/attachInterrupt/) | The notes on interrupt service routines | ISR rules; `volatile` |

### Done when
- [ ] Answers posted as a comment, and the NO/NC question added to {{X01}}.
