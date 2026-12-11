# Smart Gas Guard

An ESP32-based LPG safety system that detects gas leaks, alerts the user, and prevents children from switching on the gas.

![Smart Gas Guard prototype](smart_gas_guard_cover_4x3_A.jpg)

## Problem
- Gas leaks often go unnoticed until it is too late.
- Children can easily turn on a gas regulator or stove knob.

## How it works
1. **Gas sensing:** An MQ-series gas sensor is read by the ESP32 and compared with a set limit.
2. **Alert:** If the gas level crosses the limit, the buzzer sounds and the OLED shows the status.
3. **Child lock:** The system stays **LOCKED** until two push buttons are pressed together, so a child cannot switch on the gas by accident.
4. **Physical control:** A servo motor mounted on the LPG regulator knob opens or closes the gas supply.
5. **Display:** A 0.96" OLED shows the live gas reading, the limit and the lock state.

## Hardware
| Component | Purpose |
|---|---|
| ESP32 | Main controller |
| MQ gas sensor | Gas / leak detection |
| 2 x push buttons | Two-button child lock |
| Buzzer | Leak alert |
| SSD1306 OLED (I2C) | Status display |
| Servo motor | Turns the regulator knob |

## Current status
- Working breadboard prototype: gas sensing, OLED display, two-button lock and servo on the regulator.

## Planned improvements
- Fingerprint sensor so only registered adults can unlock the gas.
- Wi-Fi alerts to the phone on a leak.

## Author
Ragul J, Chennai Institute of Technology
