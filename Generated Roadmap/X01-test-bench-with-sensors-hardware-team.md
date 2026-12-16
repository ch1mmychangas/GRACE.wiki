---
key: X01
title: "External: test bench with sensors (hardware team)"
labels: external, track:controls, needs-hardware
milestone: Phase 1 - Foundations
blocked_by:
---
**Owner:** hardware team (Trevor). Not CS work. It's tracked here because Gate 1 needs it.

From the whiteboard: "Testing requires the sensors to be present and need Trevor to set up a bench for testing. In the mean time, we can work with documentation."

### What CS is waiting on
Every learning issue can go ahead without the bench. Only hands-on testing for {{T12}} and {{T13}} waits on it.

### Questions for the hardware team (collected from the learning issues)
- [ ] ESP32 board model and pinout
- [ ] Motor and driver for each axis; what each axis does when power is cut
- [ ] ToF sensor part number, count and mounting positions
- [ ] Potentiometer part and wiring for the axial and lateral axes
- [ ] Limit switch wiring (normally open or normally closed)
- [ ] Display part and interface
- [ ] Network hardware between the Limelight and the ESP32
