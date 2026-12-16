---
key: L20
title: "Learn: reading a potentiometer accurately on the ESP32 (ADC)"
parent: T13
labels: learning, track:controls, start-now
blocked_by:
---
**Feeds:** {{T13}} Axis limits and motion | **Can start:** now

### Why this matters
The axial and lateral axes only know where they are through this reading, and the artificial limits depend on it. The ESP32's ADC has quirks that catch people out.

### Questions to answer (read with these open)
- [ ] `analogRead` or `analogReadMilliVolts`: which gives a calibrated value, and why?
- [ ] What does attenuation do to the voltage range you can measure?
- [ ] Which pins are on ADC2, and why can't ADC2 be read reliably while Wi-Fi is running? This matters if {{T03}} picks Wi-Fi.
- [ ] How noisy is a reading? Log a few hundred samples with the pot held still. What filtering is reasonable?
- [ ] How do you convert millivolts to degrees and calibrate the two ends of travel?
- [ ] How far inside the hard stop should the artificial limit sit, given noise and stopping distance?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [arduino-esp32 ADC API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/adc.html) | The OneShot API | `analogReadMilliVolts`; attenuation settings |
| [Espressif FAQ: ADC](https://docs.espressif.com/projects/esp-faq/en/latest/software-framework/peripherals/adc.html) | Whole page | ADC2 and Wi-Fi; measurable range versus attenuation |

### Try it (throwaway)
Any ESP32 and any potentiometer: log readings while still, then sweep end to end.

### Done when
- [ ] Answers posted as a comment, with noise numbers or a plot from the try-it.
