---
key: L15
title: "Learn: I2C on the ESP32 (addresses, bus speed, errors)"
parent: T10
labels: learning, track:firmware, start-now
blocked_by:
---
**Feeds:** {{T10}} I2C driver interface | **Can start:** now

### Why this matters
The ToF sensor and possibly the display share one two-wire bus. When something on that bus misbehaves, the safety logic has to know.

### Questions to answer (read with these open)
- [ ] What is an I2C address, and what happens when two devices share one?
- [ ] Which devices will be on our bus, and what are their addresses? Check the datasheets.
- [ ] What do pull-up resistors do, and which board provides them in our setup?
- [ ] How do you choose pins and clock speed with `Wire.begin()` and `setClock()` on the ESP32?
- [ ] What does `endTransmission()` return on failure, and what should the firmware do when a safety sensor stops answering?
- [ ] How does an I2C scanner sketch work, and why is it the first thing to run on the bench?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [arduino-esp32 I2C API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html) | Common API and master mode | `begin`, `setClock`, `beginTransmission`/`endTransmission`, `requestFrom` |
| [Arduino Wire reference](https://docs.arduino.cc/language-reference/en/functions/communication/wire/) | The function list | The standard API the ESP32 version extends |

### Skip for now
I2C slave mode.

### Try it (throwaway)
Run an I2C scanner on any ESP32 with any I2C breakout you can borrow.

### Done when
- [ ] Answers posted as a comment, with a draft bus table (device | address | pins | speed) for {{T10}}.
