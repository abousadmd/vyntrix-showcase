<p align="center">
  <img src="assets/branding/vyntrix-wordmark.png" width="520" alt="VYNTRIX">
</p>

# VYNTRIX Engineering Showcase

**A physical vending-machine prototype at the intersection of embedded systems, mechanical prototyping and full-stack development.**

Developed independently by **[Mouad Abousad](https://github.com/abousadmd)**, Full Stack Development student at CMC Marrakech-Safi (OFPPT), Morocco.

[Official project website](https://vyntrix.space-z.ai) · [Project overview](docs/project-overview.md) · [Engineering journey](docs/engineering-journey.md) · [Hardware overview](docs/hardware-overview.md) · [Development roadmap](docs/development-roadmap.md)

## What is demonstrated

| Evidence | What it shows |
| --- | --- |
| **Physical prototype** | Built cabinet and product area, with a powered local interface and physical controls. |
| **Local interaction** | Powered local display and physical selection controls. A completed dispense or payment is not established by the public evidence. |
| **Software direction** | An operations dashboard concept for device status, inventory and alerts. All example readings are synthetic. |
| **Next engineering work** | Repeatable dispense and telemetry validation, followed by a proposed low-voltage RS485 / Modbus bench evaluation. |

## Prototype gallery

| Cabinet construction | Powered local controls |
| --- | --- |
| [![Physical enclosure frame under construction](assets/prototype/enclosure-build.webp)](assets/prototype/enclosure-build.webp) | [![Powered display with generic welcome screen and physical controls](assets/prototype/control-panel.webp)](assets/prototype/control-panel.webp) |
| Authentic prototype photo, cropped to the structure. | Authentic prototype photo, cropped to the local interface. |

[Watch the 2.4-second, silent control-panel demonstration](assets/demonstrations/control-panel-demo.mp4). It shows a real button press and the LCD changing from the product menu to a checking message. It does not show a completed payment or dispense.

## System and dashboard

![High-level system diagram showing hardware, edge control and planned monitoring](assets/diagrams/system-boundaries.svg)

![VYNTRIX operations dashboard concept with clearly labeled synthetic data](assets/dashboard/vyntrix-dashboard-concept.svg)

The dashboard is an illustrative mockup, not a production capture or a live monitoring claim.

## Hardware evaluation opportunity

The next proposed bench evaluation focuses on isolated RS485 and a compatible low-voltage Modbus monitoring module. The evaluation would measure read reliability, timeouts, response times and recovery after a controlled interruption, then document the results and limitations. [Read the proposed methodology](docs/development-roadmap.md).

This is a prototype portfolio. It does not claim sponsorship, commercial deployment, completed benchmarks or production readiness. The implementation is not distributed here. [VYNTRIX brand symbol](assets/branding/vyntrix-symbol.png).

**Copyright © 2026 Mouad Abousad. All rights reserved.** See [Copyright and use](COPYRIGHT.md).
