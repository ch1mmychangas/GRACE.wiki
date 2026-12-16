# GRACE CS team: learning issues

Each issue below is a learning task, not an engineering task. Copy one issue per GitHub issue and label it `learn` plus its `todo:` label. The Done when line is always something you can say or show in a short share-out, never a feature that ships. The flowchart gates limit when things can be built, not when they can be learned, so read ahead on anything. Learn after only orders prerequisites. Links appear only where verified; everything else is named by title so you can search it.

## Landmark model (`todo:landmark-model`)

### A1.1 Learn: how a classifier learns

**Why:** Nobody on the team has seen inside a model yet; every later AI issue assumes this.\
**Study:** 3Blue1Brown, Neural networks video series (first three chapters). PyTorch Learn the Basics: Tensors, Autograd, Optimization (https://docs.pytorch.org/tutorials/beginner/basics/intro.html).\
**Look for:** what the loss measures; what a gradient tells you in one sentence; why training uses minibatches and epochs.\
**Done when:** you can explain one training step to a teammate without showing code.

### A1.2 Learn: what MediaPipe outputs for a hand

**Why:** The new model trains on these numbers, so we must know what each one means.\
**Study:** Hand Landmarker Python guide (https://ai.google.dev/edge/mediapipe/solutions/vision/hand\_landmarker/python) and the task overview linked at its top.\
**Look for:** 21 landmarks with x, y, z; image vs world coordinates; handedness; why the task bundles a palm detector with a landmark model.\
**Done when:** given a printed result, you can say what every number means and which coordinate set we should train on and why.

### A1.3 Learn: why input representation matters (after A1.2)

**Why:** Raw landmarks change with hand position, size and side; this decides whether the model works live.\
**Study:** PyTorch Transforms page (same Learn the Basics sequence); scikit-learn Preprocessing data (scaling and normalization).\
**Look for:** why subtracting a reference point removes position; why dividing by a size measure removes distance; which gestures change meaning if mirrored.\
**Done when:** you can list three ways two photos of the same gesture give different raw numbers.

### A1.4 Learn: the PyTorch data pipeline (after A1.1)

**Study:** Datasets & DataLoaders (https://pytorch.org/tutorials/beginner/basics/data\_tutorial.html). Skim the image-specific parts; our samples are vectors.\
**Look for:** the methods a custom Dataset must provide; what DataLoader adds (batching, shuffling); why data code stays separate from training code.\
**Done when:** you can describe in words how one row of landmarks becomes one item in a batch.

### A1.5 Learn: evaluating a classifier honestly

**Why:** The old model scored 95% on its dataset yet behaved badly live.\
**Study:** scikit-learn Model evaluation: confusion matrix, precision and recall; Cross-validation (GroupKFold).\
**Look for:** why accuracy misleads with imbalanced classes; why random splits leak when neighboring frames are near-identical; what to split by instead.\
**Done when:** you can explain why a high dataset score and a poor live demo can both be true.

## Optimize the model (`todo:optimize`)

### A2.1 Learn: where the time goes

**Why:** 30 fps leaves about 33 ms per frame for camera, OpenCV, MediaPipe, classifier and output.\
**Study:** PyTorch Profiling your PyTorch Module tutorial; an overview of the Roofline model (the team already has a first estimate to compare against).\
**Look for:** which stage dominates; compute-bound vs memory-bound; what a measurement tells you that an estimate does not.\
**Done when:** you can name the slowest stage and back it with a measurement.

### A2.2 Learn: model size and quantization

**Study:** PyTorch quantization overview docs.\
**Look for:** bytes per parameter in float32 vs int8; typical accuracy loss; which parts of a model shrink and which do not.\
**Done when:** you can compute a model's size from its layers and predict what int8 does to it.

### A2.3 Learn: getting a model out of PyTorch

**Study:** PyTorch ONNX export docs; the Save & Load Model page; the runtime documentation for whichever device we target.\
**Look for:** training framework vs inference runtime; which operations a runtime supports; fixed vs dynamic input shapes.\
**Done when:** you can say what format the target device accepts and what it cannot run.

### A2.4 Learn: the target hardware's limits

**Study:** Vendor and community docs for the Limelight and the Grove Vision AI V2, including how code is deployed to each.\
**Look for:** RAM and storage, supported runtimes, camera path, how Python runs on it, power and thermal limits.\
**Done when:** you can fill a one-page table of limits that any candidate board must meet.

## Gesture-to-motor mapping (`todo:gesture-to-motor`)

### A3.1 Learn: serial communication

**Why:** Model output must reach the ESP32 reliably.\
**Study:** Arduino Serial reference; pySerial short introduction.\
**Look for:** baud rate; why messages need start and end markers and a checksum; what happens when bytes are lost or the cable is unplugged.\
**Done when:** you can describe what the ESP32 should do on a garbled or missing message.

### A3.2 Learn: state machines

**Study:** The State chapter of Game Programming Patterns (free online); any short finite-state-machine intro.\
**Look for:** states, transitions, guard conditions; how illegal transitions are prevented.\
**Done when:** you can draw the start gesture, one-direction-only and closing-gesture rules as a state diagram.

### A3.3 Learn: filtering noisy predictions

**Study:** Arduino Debounce tutorial; moving-average and majority-vote smoothing (any signal-processing intro).\
**Look for:** requiring N consistent frames before acting; reliability vs delay; confidence thresholds vs voting.\
**Done when:** you can say how many frames of agreement you would want and what that costs in latency.

### A3.4 Learn: fail-safe behavior

**Study:** ESP-IDF Watchdog Timers page; a short reading on fail-safe vs fail-operational design.\
**Look for:** what the system should do when the camera, serial link or a sensor stops responding; how a watchdog detects a hung program.\
**Done when:** you can list three failures and the safe state each should end in.

## Firmware architecture (`todo:firmware-architecture`)

### S1.1 Learn: the Arduino framework on the ESP32

**Study:** Arduino-ESP32 getting-started docs; Arduino reference for setup(), loop() and millis().\
**Look for:** when setup and loop run; what blocking means; why delay() is a problem when a system must read sensors and drive motors.\
**Done when:** you can explain the Blink Without Delay pattern.

### S1.2 Learn: layered architecture and hardware abstraction (after S1.1)

**Study:** An introduction to layered and hardware-abstraction-layer design for embedded systems; block-diagram conventions.\
**Look for:** which layer touches hardware, which holds decisions, which can be tested on a laptop.\
**Done when:** you can sketch loop() calling sensors, logic and motors, with arrows showing who knows about whom.

### S1.3 Learn: doing several things at once

**Study:** Arduino BlinkWithoutDelay example; the ESP32 FreeRTOS overview in the Arduino-ESP32 docs.\
**Look for:** cooperative (millis-based) vs FreeRTOS tasks; what a timer interrupt is; what goes wrong when two tasks share data.\
**Done when:** you can explain how motor pulses, sensor reads and serial input can share one chip.

## C++ adapter pattern (`todo:adapter-pattern`)

### S2.1 Learn: C++ classes for Arduino programmers

**Study:** learncpp.com chapters on classes, constructors, header and implementation files, references and const.\
**Look for:** what a class holds vs does; why headers and source files are split; what const guarantees.\
**Done when:** you can read a small class in the repo and say what each member is for.

### S2.2 Learn: interfaces with abstract classes (after S2.1)

**Study:** learncpp, Pure virtual functions and abstract base classes.\
**Look for:** what virtual does; an interface as a promise; the cost of virtual calls on a microcontroller.\
**Done when:** you can explain why code that uses a distance sensor need not know which sensor it is.

### S2.3 Learn: the adapter pattern (after S2.2)

**Study:** Refactoring Guru, Adapter.\
**Look for:** target interface vs the library being adapted; where the adapter lives. Map it onto a real case: our own distance-sensor interface vs the VL53L0X library API.\
**Done when:** you can say what we gain (swapping hardware, testing with fakes) and what it costs (extra code).

### S2.4 Learn: testing embedded code on a laptop

**Study:** PlatformIO Unit Testing docs.\
**Look for:** which code can run on a laptop; how a fake sensor stands in for hardware; where hardware tests are still unavoidable.\
**Done when:** you can name which parts of our firmware could be tested before any hardware exists.

## I2C drivers and sensors (`todo:i2c-drivers`)

### S3.1 Learn: I2C

**Study:** SparkFun I2C tutorial; Arduino Wire reference.\
**Look for:** SDA and SCL; addresses; pull-up resistors; clock speed; how devices share a bus; what a failed read looks like.\
**Done when:** you can explain why two devices with the same address cannot share a bus and what the ways around that are.

### S3.2 Learn: reading a sensor datasheet (after S3.1)

**Study:** VL53L0X datasheet and the Pololu VL53L0X library README; U8g2 docs for the OLED.\
**Look for:** operating modes; timing budget vs speed; address change; the few pages of a datasheet that matter.\
**Done when:** you can state the sensor's range, accuracy and read time without searching again.

### S3.3 Learn: analog input (potentiometer)

**Study:** Arduino-ESP32 ADC documentation for our exact chip; Arduino analogRead basics.\
**Look for:** resolution; noise and jitter; nonlinearity; why averaging helps and what it costs.\
**Done when:** you can explain why a raw reading is not yet an angle.

### S3.4 Learn: digital inputs (limit switches)

**Study:** Arduino Digital Pins and INPUT\_PULLUP; attachInterrupt reference.\
**Look for:** pull-up vs pull-down; switch bounce; polling vs interrupts; wiring so a broken wire is detectable.\
**Done when:** you can say why normally-closed wiring is a safety choice.

## GCS architecture (`todo:gcs-architecture`)

### G1.1 Learn: prior work on gesture control

**Study:** The papers the team printed; search terms: touchless gesture control operating room.\
**Look for:** gesture vocabularies; control modes (incremental, hold to move, target then confirm); error rates; arm fatigue; how others confirm intent.\
**Done when:** you can compare three published designs with one pro and one con each.

### G1.2 Learn: how a C-arm is used

**Study:** Manufacturer user guides and radiologic-technologist training material; shadowing or interviews if arranged.\
**Look for:** the clinical names of the five movements; who gives directions today and with what signals; what makes unexpected movement dangerous.\
**Done when:** you can describe one procedure's C-arm positioning sequence from the operator's side.

### G1.3 Learn: hazard analysis

**Study:** An introduction to FMEA or hazard analysis; FDA guidance, Applying Human Factors and Usability Engineering to Medical Devices (skim for concepts, not compliance).\
**Look for:** severity vs likelihood; how a hazard maps to a mitigation such as a pedal or a confirmation step.\
**Done when:** you can list the five worst outcomes of a misread gesture and a mitigation for each.

## GCS test criteria (`todo:gcs-criteria`)

### G2.1 Learn: testable acceptance criteria

**Study:** Cucumber Gherkin reference (Given, When, Then); any short guide to measurable requirements.\
**Look for:** the difference between works well and a pass/fail statement with a number.\
**Done when:** you can rewrite the system should be accurate as three testable statements.

### G2.2 Learn: metrics for gesture systems (after A1.5)

**Study:** scikit-learn classification metrics; the idea of false activations per hour.\
**Look for:** per-gesture recall; false-activation rate; latency percentiles; which matter most for a safety system.\
**Done when:** you can name the one number you would refuse to ship without.

### G2.3 Learn: designing a test with people

**Study:** Nielsen Norman Group on how many test users you need; any short guide to usability test protocols.\
**Look for:** variety (lighting, backgrounds, hand sizes, sterile gloves); logging what happened; repeatability.\
**Done when:** you can outline a protocol someone else could run.

## Control theory (`todo:pid`)

### C1.1 Learn: feedback control

**Study:** Brian Douglas, Control Systems Lectures (introductory videos).\
**Look for:** setpoint, error, plant, sensor; open loop vs closed loop; why steppers are usually run open loop and where our potentiometers close the loop. Open question: does a stepper axis need PID at all, or does an acceleration profile already cover it?\
**Done when:** you can draw the loop for one axis with every sensor and actuator labeled.

### C1.2 Learn: P, I and D (after C1.1)

**Study:** Brett Beauregard, Improving the Beginner's PID series.\
**Look for:** what each term does; integral windup; derivative kick; why sample time matters.\
**Done when:** you can predict what raising each gain does to a response.

### C1.3 Learn: reading and tuning a step response (after C1.2)

**Study:** MATLAB or Simulink tutorials if available through the university; the python-control library docs as a free route.\
**Look for:** rise time, overshoot, settling time; how a simulation differs from the real axis.\
**Done when:** you can read a step-response plot and say which gain to change.

## ToF anti-collision (`todo:tof-safety`)

### M1.1 Learn: how time-of-flight ranging works

**Study:** VL53L0X datasheet; ST application notes on the sensor.\
**Look for:** how range is measured; accuracy vs distance; ambient light; reflective and dark surfaces; field of view; what it cannot see.\
**Done when:** you can describe two obstacles the sensor could miss.

### M1.2 Learn: stopping distance

**Study:** Kinematics refresher: distance needed to stop from a given speed and deceleration.\
**Look for:** how sensor rate and loop period add to reaction distance; how a safe detection threshold follows from speed.\
**Done when:** you can compute a minimum safe detection distance for a given speed and loop period.

### M1.3 Learn: what halt means for a stepper driver (after M2.2)

**Study:** A4988 datasheet: STEP, DIR, ENABLE and SLEEP pins.\
**Look for:** stopping pulses vs disabling the driver; what happens to holding torque; whether the arm can drift once released.\
**Done when:** you can explain the safest way to halt each axis and why.

## Axis limits and motion (`todo:axis-motion`)

### M2.1 Learn: stepper motor fundamentals

**Study:** A stepper basics guide from a motor manufacturer; Pololu notes on microstepping.\
**Look for:** steps per revolution; microstepping; torque falling with speed; missed steps.\
**Done when:** you can compute how many pulses an axis needs for a given movement, given its gearing.

### M2.2 Learn: the A4988 driver

**Study:** Pololu A4988 product page and datasheet.\
**Look for:** STEP, DIR and ENABLE; microstepping pins; the current limit and why a wrong setting is dangerous (the electrical team owns it).\
**Done when:** you can explain what each pin does to a teammate outside electrical.

### M2.3 Learn: generating step pulses (after M2.1, S1.3)

**Study:** AccelStepper library documentation; FastAccelStepper as an alternative.\
**Look for:** blocking vs non-blocking run calls; how acceleration is generated; how pulse timing competes with everything else in loop().\
**Done when:** you can say why motor pulses and sensor reads can interfere and name two ways to avoid it.

### M2.4 Learn: knowing where an axis is

**Study:** Marlin documentation on homing (G28) and endstops; the ADC docs again for potentiometer mapping.\
**Look for:** why the position at power-up is unknown; hard limits (switches) vs soft artificial limits; mapping a reading to an angle.\
**Done when:** you can explain how each of the five axes learns its position after power-up.

## Smoothing and motion profiles (`todo:smoothing`)

### M3.1 Learn: smoothing a signal

**Study:** Arduino Smoothing tutorial; an exponential moving average overview.\
**Look for:** lag vs noise; one-parameter filters; which signals we smooth (sensor readings, commands, or both).\
**Done when:** you can show how one filter setting trades jitter for delay.

### M3.2 Learn: motion profiles

**Study:** Articles on trapezoidal vs S-curve profiles; AccelStepper acceleration docs.\
**Look for:** jerk; why sharp starts and stops load a 7 kg off-center arm more; profile length vs responsiveness.\
**Done when:** you can sketch velocity vs time for both profiles and say which the structure prefers.

## Presets (`todo:presets`)

### P1.1 Learn: position without absolute sensors

**Study:** Dead reckoning basics; step counting.\
**Look for:** drift and missed steps; when to re-reference; how go-to-preset turns a stored position into movement from wherever the arm is now.\
**Done when:** you can explain, per axis, what is stored and how it is replayed.

### P1.2 Learn: saving data on the ESP32

**Study:** Arduino-ESP32 Preferences documentation; background on flash wear.\
**Look for:** what survives power loss; keys and namespaces; versioning saved data; how often writing is safe.\
**Done when:** you can say where the three presets live and what happens if the format changes.

### P1.3 Learn: units and coordinate frames

**Study:** An article on sign conventions and frames; the mechanical team's axis definitions.\
**Look for:** steps vs mm vs degrees per axis; the sign of each direction; the zero reference.\
**Done when:** you and the mechanical team can agree on one table converting between them for each axis.

## Preset menu and safety (`todo:preset-menu`)

### P2.1 Learn: a small OLED menu (after A3.2)

**Study:** U8g2 documentation; the menu as a state machine.\
**Look for:** screen update cost; text sizes; how input events select items.\
**Done when:** you can describe the menu as states and transitions.

### P2.2 Learn: error-handling patterns (after G1.3)

**Study:** Readings on retry limits and backoff; your G1.3 hazard list.\
**Look for:** which errors are recoverable; when to stop and ask a human; why a dangerous move should never be retried automatically.\
**Done when:** you can state the halt, display error, try again policy in three sentences.

## Integration and testing (`todo:integration`)

### I1.1 Learn: embedded test levels

**Study:** PlatformIO unit testing docs; an overview of hardware-in-the-loop testing.\
**Look for:** unit vs integration vs hardware tests; what can be simulated.\
**Done when:** you can place each GCS criterion into a test level.

### I1.2 Learn: logging on the ESP32

**Study:** ESP-IDF logging library docs (log levels); serial logging patterns.\
**Look for:** levels; timestamps; keeping logs from slowing the loop.\
**Done when:** you can explain what to log so a missed gesture can be debugged afterward.

### I1.3 Learn: measuring end-to-end latency

**Study:** Timestamps and percentiles; logic-analyzer basics.\
**Look for:** where to timestamp (gesture detected, command sent, motor moving); why p95 matters more than an average.\
**Done when:** you can describe an experiment that measures latency from gesture to motion.
