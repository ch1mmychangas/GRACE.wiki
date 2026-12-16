---
key: L13
title: "Learn: know our ESP32 board (variant, pins, Arduino core version)"
parent: T08
labels: learning, track:firmware, start-now
blocked_by:
---
**Feeds:** {{T08}} Firmware architecture | **Can start:** now

### Why this matters
Many ESP32 tutorials are written for a different chip variant or an older Arduino core, and their code quietly doesn't apply. Ten minutes here saves days of "why doesn't this work".

### Questions to answer (read with these open)
- [ ] Which exact board and chip do we have (ESP32, S3, C3, ...)? Is it dual-core?
- [ ] Which pins are on ADC1 and which on ADC2? Which are strapping pins or input-only?
- [ ] Which arduino-esp32 core version is installed? What changed in the LEDC (PWM) API between major versions?
- [ ] Arduino IDE or PlatformIO? PlatformIO makes unit tests on a laptop possible (see {{L28}}).

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [arduino-esp32 ADC API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/adc.html) | Introduction and `analogReadMilliVolts` | ADC channels and pins differ by chip |
| [arduino-esp32 LEDC](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/ledc.html) | The breaking-change note at the top; `ledcAttach` | What the PWM API looks like in current versions |
| [ESP32 dual core (Random Nerd Tutorials)](https://randomnerdtutorials.com/esp32-dual-core-arduino-ide/) | The list of single-core boards | Whether our board is dual-core |
| Our board's pinout and datasheet | Ask hardware via {{X01}} | |

### Done when
- [ ] A pin table (pin | ADC unit | notes) and the core version, pinned as a comment on {{T08}}.
