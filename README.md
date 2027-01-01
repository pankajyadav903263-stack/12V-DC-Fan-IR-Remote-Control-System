# 12V DC Fan IR Remote Control System

**Status: Work in progress — initial documentation**

A DIY project record for developing an infrared remote-controlled 12V DC fan system. This repository separates confirmed measurements from parts and features that still need verification.

## Project goal

Develop a practical 12V DC fan controller that can receive commands from an IR remote and control the fan safely. The exact speed-control method and user controls will be documented after the hardware is confirmed.

## Confirmed project information

| Item | Current information |
|---|---|
| Fan | 12V DC 777-type fan |
| Full-speed current | Approximately 2.7–2.8 A (user measurement) |
| Battery under consideration | Laptop battery pack with BMS |
| Pack voltage previously noted | Approximately 12.6 V |
| Charging arrangement | Not finalized |

These details do not yet establish the final circuit or battery configuration.

## Hardware and firmware status

The exact microcontroller, IR receiver, motor driver/MOSFET, protection parts, wiring, firmware and remote key mapping have not yet been confirmed for this specific build. No unverified pinout or code is presented as working.

See [hardware notes](docs/HARDWARE.md), [control design and firmware plan](docs/CONTROL-DESIGN.md), and [test log](docs/TEST-LOG.md).

## Safety

- Never power the fan from a microcontroller GPIO pin.
- Driver, connectors, PCB tracks and wires must be rated for measured current and startup/stall conditions.
- Add suitable overcurrent and reverse-polarity protection after selecting the actual circuit.
- A BMS is not a substitute for a correctly specified battery charger.
- Do not use a generic 14V supply as a charger without confirming cell chemistry, series count, charging profile and BMS requirements.
- Verify polarity and wiring before connecting the battery.

## Development checklist

- [ ] Confirm controller board and IR receiver
- [ ] Identify and verify the fan driver stage
- [ ] Confirm battery chemistry, series count and BMS
- [ ] Draw and verify the complete circuit
- [ ] Add tested firmware and library versions
- [ ] Record IR remote codes and button functions
- [ ] Test OFF/ON and each speed level
- [ ] Record startup current, running current and temperature
- [ ] Add real build photos and test results

Only tested code, measured values and verified wiring should be marked as working. Planned features must remain clearly labelled as planned until tested.
