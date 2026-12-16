---
key: L24
title: "Learn: homing, calibration, and keeping calibration in flash (Preferences/NVS)"
parent: T15
labels: learning, track:presets, start-now
blocked_by:
---
**Feeds:** {{T15}} Start-up preset | **Can start:** now

### Why this matters
At power-on the firmware doesn't know where the limit-switch axes are. Start-up has to find out safely, then remember whatever must survive a reboot.

### Questions to answer (read with these open)
- [ ] What is "homing", and why does it need limit switches ({{L21}})? Which of our axes need it, and which (the potentiometer axes) know their position at boot?
- [ ] In what order should the axes home so the arm can't hit anything?
- [ ] What belongs in flash (potentiometer calibration, soft limits, presets) and what gets recomputed at every boot?
- [ ] How do Preferences namespaces and keys work? How do you tell "never saved" from "saved as zero"?
- [ ] Why do the docs say Preferences suits many small values better than a few large ones?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [arduino-esp32 Preferences tutorial](https://docs.espressif.com/projects/arduino-esp32/en/latest/tutorials/preferences.html) | Whole page | Namespaces, keys, types, checking whether a key exists |
| [arduino-esp32 Preferences API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/preferences.html) | `begin`, the `put`/`get` functions, `putBytes`/`getBytes` | Storing a struct |

### Done when
- [ ] Answers posted as a comment, with a list of "values that must survive a reboot" for the team.
