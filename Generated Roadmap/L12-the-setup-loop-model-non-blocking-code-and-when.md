---
key: L12
title: "Learn: the setup()/loop() model, non-blocking code, and when to use FreeRTOS tasks"
parent: T08
labels: learning, track:firmware, start-now
blocked_by:
---
**Feeds:** {{T08}} Firmware architecture | **Can start:** now

### Why this matters
A five-axis controller with safety sensors has many jobs to do "at the same time". On a microcontroller that means a loop that never blocks, or tasks with priorities, and the architecture diagram should show which.

### Questions to answer (read with these open)
- [ ] What happens to the ToF safety check while the code sits in `delay(500)`?
- [ ] How does the `millis()` pattern let one loop run several timed jobs? How would you measure how fast our loop actually runs?
- [ ] How does the Adafruit guide turn each timed job into a small class with an `update()` method? Why does that fit the adapter plan in {{T09}}?
- [ ] On the ESP32, which core runs `loop()` by default, and what runs on the other core? When is a separate task worth the extra complexity (shared variables, priorities)?
- [ ] How can the diagram live in the repo so it stays current and shows up in the portfolio?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Arduino Blink Without Delay](https://docs.arduino.cc/built-in-examples/digital/BlinkWithoutDelay/) | Whole page | The non-blocking timing pattern |
| [Adafruit: Multi-tasking the Arduino, Part 1](https://learn.adafruit.com/multi-tasking-the-arduino-part-1) | Up to and including "A classy solution" | Timed jobs as objects |
| [ESP32 with FreeRTOS: create tasks (Random Nerd Tutorials)](https://randomnerdtutorials.com/esp32-freertos-arduino-tasks/) | Task creation and core pinning | `xTaskCreatePinnedToCore`, priorities |
| [ESP32 dual core (Random Nerd Tutorials)](https://randomnerdtutorials.com/esp32-dual-core-arduino-ide/) | Introduction | Which core runs Arduino code; which boards are single-core |
| [GitHub: creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) | The Mermaid section | Diagrams that render in READMEs and issues |

### Skip for now
FreeRTOS queues and semaphores, beyond a skim, unless the team chooses tasks.

### Done when
- [ ] Answers posted as a comment, with a rough diagram (Mermaid or paper) of one loop pass.
