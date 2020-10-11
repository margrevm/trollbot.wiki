This page describes the software architecture of the robot's sub-modules.

## Basic utilities

### Events & Logging

TODO

### Timer lib

TODO

## Sensors

TODO

![Sensor class diagram](diagrams/class_diagrams/Sensors.svg)

## Motor driver

TODO

## GNC (Guidance, Navigation & Control)

To implement numerous GNC modes we use the [State pattern](https://refactoring.guru/design-patterns/state). This enables us to easily add another mode to the architecture without interfering with existing ones.

![GNC (Guidance, Navigation & Control) class diagram](diagrams/class_diagrams/GNC.svg)

## Links

- [Arduino Robot - Service Oriented Architecture](https://create.arduino.cc/projecthub/now/arduino-robot-service-oriented-architecture-61012d)
- [C++ design patterns](https://refactoring.guru/design-patterns/cpp)
