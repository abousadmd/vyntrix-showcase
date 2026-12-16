# Development roadmap

## 1. Document repeatable prototype behavior

Record local selection, an observed physical delivery or failure, and recovery from a controlled interruption as separate outcomes. Compare a commanded action with what a person actually observes at the machine.

## 2. Evaluate isolated RS485 and Modbus

**Proposed evaluation. Not yet run.** Use a suitable isolated RS485 controller with a compatible low-voltage Modbus temperature or monitoring module. One candidate is the [ESP32-S3-RS485-CAN development board](https://docs.waveshare.com/ESP32-S3-RS485-CAN). Verify module compatibility and safe operating conditions before powering the bench.

| Measure | Evaluation objective |
| --- | --- |
| Read reliability | Report successful reads and total attempts over a stated test period. |
| Response time | Report typical and slow responses under documented conditions. |
| Timeouts and recovery | Observe how communication resumes after a controlled interruption. |
| Freshness | Check whether the operator view clearly indicates old or missing readings. |

Proposed outputs: a public-safe setup summary, sanitized measurements, a short bench demonstration, and observations useful to other developers. No mains testing or commercial deployment is part of this evaluation.

## 3. Explore longer-term improvements

Once basic telemetry and fault reporting are repeatable, evaluate predictive maintenance, computer vision and AI-assisted troubleshooting separately. None of these is presented as complete.
