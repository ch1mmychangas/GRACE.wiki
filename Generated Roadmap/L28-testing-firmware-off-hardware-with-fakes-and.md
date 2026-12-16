---
key: L28
title: "Learn: testing firmware off-hardware with fakes, and planning bench tests"
parent: T19
labels: learning, track:integration
blocked_by: L14
---
**Feeds:** {{T19}} Integration and testing | **Can start:** after {{L14}}

### Why this matters
The interfaces from {{T09}} pay off here. The state machine, preset math and command filtering can be tested on a laptop in seconds, which saves bench time for what truly needs hardware.

### Questions to answer (read with these open)
- [ ] What is a "native" test environment in PlatformIO, and what can't run there (anything that includes `Arduino.h` directly)?
- [ ] How does the Unity test framework lay out a test file?
- [ ] With the interfaces from {{T09}}, how would a fake ToF sensor let you test the "halt on obstacle" logic with no hardware?
- [ ] Which features can be tested natively, which need the bench, and which need the full system?
- [ ] How does each test trace back to a criterion in {{T02}}?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [PlatformIO Unit Testing](https://docs.platformio.org/en/latest/advanced/unit-testing/index.html) | Overview, test runner, test hierarchy | Native versus embedded tests; folder layout |
| [PlatformIO: Unity](https://docs.platformio.org/en/latest/advanced/unit-testing/frameworks/unity.html) | Whole page | Assertions and test entry points for Arduino and native |
| [Example: faking Arduino and Wire in native tests](https://github.com/maxgerhardt/pio-unit-test-mock-ioabstraction) | README and `test/test_desktop` | A concrete fake-hardware setup |

### Done when
- [ ] A three-column list posted as a comment: test natively | test on the bench | test on the full system.
