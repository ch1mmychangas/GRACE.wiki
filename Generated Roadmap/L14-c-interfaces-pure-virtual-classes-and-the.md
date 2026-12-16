---
key: L14
title: "Learn: C++ interfaces (pure virtual classes) and the adapter pattern"
parent: T09
labels: learning, track:firmware, start-now
blocked_by:
---
**Feeds:** {{T09}} C++ adapter pattern | **Can start:** now

### Why this matters
Every sensor library has its own API. An interface lets the rest of the firmware ask "what's the distance?" without caring whether the answer comes from the real ToF sensor, a different part next semester, or a fake in a test.

### Questions to answer (read with these open)
- [ ] What makes a C++ class abstract, and why can't you create one directly?
- [ ] In the adapter pattern, who are the client, target, adaptee and adapter in our system?
- [ ] Object adapter (wrap a library object) or class adapter (inherit from it): which fits wrapping a third-party sensor library?
- [ ] Why should an interface class have a virtual destructor?
- [ ] On a microcontroller, is the cost of a virtual call a concern? What about creating objects with `new` inside `loop()`?
- [ ] How should an interface report "the sensor didn't answer" so callers can't ignore it?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [learncpp 25.7: Pure virtual functions, abstract base classes, and interface classes](https://www.learncpp.com/cpp-tutorial/pure-virtual-functions-abstract-base-classes-and-interface-classes/) | Whole lesson | `= 0`, abstract classes, interface classes |
| [Refactoring Guru: Adapter](https://refactoring.guru/design-patterns/adapter) | Problem, Solution, Structure | The roles in the pattern; object vs class adapter |
| [Refactoring Guru: Adapter in C++](https://refactoring.guru/design-patterns/adapter/cpp/example) | Conceptual example | The same thing in C++ |

### Skip for now
The XML-to-JSON story on the Adapter page is only an analogy; don't dwell on it.

### Done when
- [ ] Answers posted as a comment, with a list of the hardware roles our firmware talks to and, for each, the 2 or 3 questions the rest of the code needs it to answer.
