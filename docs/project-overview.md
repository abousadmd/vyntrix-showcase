# Project overview

**Developer:** [Mouad Abousad](https://github.com/abousadmd) · Full Stack Development · CMC Marrakech-Safi, OFPPT · Morocco  
**Status:** Physical engineering prototype under integration and validation.

VYNTRIX is a connected vending-machine project. It brings together a physical cabinet, a local product-selection interface and a proposed way for operators to see machine and inventory status remotely. The public evidence shows the cabinet and powered local interface. It does not establish a completed dispense, a verified transaction, a reliable live dashboard connection or commercial deployment.

## System at a glance

![Conceptual diagram: vending hardware, local edge control and the planned monitoring application](../assets/diagrams/system-boundaries.svg)

The diagram shows broad responsibilities, not production infrastructure. It deliberately omits wiring details, message formats, internal addresses and implementation details.

- **Physical prototype:** Cabinet, product shelves and local user controls.
- **Embedded work:** ESP32-based control architecture; local interface and product-selection integration.
- **Full-stack work:** Web operator experience for status, inventory and alerts. The dashboard image in this showcase uses fictional data.
- **Next validation:** Document repeatable local outcomes, then evaluate isolated RS485 and Modbus for low-voltage monitoring.

[Engineering journey](engineering-journey.md) · [Hardware overview](hardware-overview.md) · [Evaluation roadmap](development-roadmap.md) · [VYNTRIX website](https://vyntrix.space-z.ai)
