---
key: L04
title: "Learn: how data can leave the Limelight and reach the ESP32"
parent: T03
labels: learning, track:gcs, start-now, risk
blocked_by:
---
**Feeds:** {{T03}} Limelight to ESP32 link | **Can start:** now

### Why this matters
This is the seam between the AI lane and the firmware lane. If it's settled late, integration becomes the week where everything breaks at once.

### Questions to answer (read with these open)
- [ ] Which output channels does the Limelight offer, and which make sense for a microcontroller rather than an FRC robot controller?
- [ ] What can a Python SnapScript send out, how many values, and in what format?
- [ ] What physical connection would each option need? Which ports does our Limelight have, and what does our ESP32 board have (Wi-Fi only? Ethernet?). Add the board question to {{X01}}.
- [ ] Who asks whom? With a polled protocol, how often must the ESP32 ask, and how much latency does that add?
- [ ] How would the ESP32 notice that the Limelight froze or rebooted? Look for a heartbeat value.
- [ ] If a float is split across two 16-bit registers, how do you put it back together?
- [ ] If an option uses Wi-Fi, read the ADC note in {{L20}} first: it affects which pins the potentiometers can use.

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Limelight Python SnapScript pipelines](https://docs.limelightvision.io/docs/docs-limelight/pipeline-python/snapscript-pipelines) | "Minimal Limelight Python Script" | What `runPipeline` returns; the `llpython` output array; `llrobot` inputs |
| [Limelight Modbus API](https://docs.limelightvision.io/docs/docs-limelight/apis/modbus) | Whole page (it's short) | Port, register map, where `python[0..7]` live, float encoding, the heartbeat register |
| [Limelight REST/HTTP API](https://docs.limelightvision.io/docs/docs-limelight/apis/rest-http-api) | `/results` and `/update-pythoninputs` | The HTTP alternative and its port |
| [modbus-esp8266 library (works on ESP32)](https://github.com/emelianov/modbus-esp8266) | README features, one TCP client example | That an ESP32 can act as a Modbus TCP client; which network hardware the library supports |

### Skip for now
NetworkTables and LimelightLib for WPILib: they target FRC robot controllers.

### Done when
- [ ] A comment comparing 2 or 3 options: link, protocol, added latency, how failures are detected, hardware needed.
- [ ] The open questions for the hardware team added to {{X01}}.
