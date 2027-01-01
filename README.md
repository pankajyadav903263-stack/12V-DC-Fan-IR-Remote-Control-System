# 12V DC Fan IR Remote Control System

A work-in-progress DIY electronics project to control a 12V DC fan using an infrared (IR) remote.

## Project overview

The goal is to build a practical remote-control system for a 12V DC fan, with electronic control of fan operation and speed.

## Known hardware details

- Fan: 12V DC 777-type fan
- Measured current at full speed: approximately 2.7–2.8 A
- Power source under consideration: 12V-class laptop battery pack with BMS
- Battery pack voltage noted: approximately 12.6 V
- Charging arrangement: a suitable charging setup is still to be finalized

## Project status

This is the initial project record. The exact controller, IR receiver, driver stage, wiring, firmware, and tested remote commands have not yet been documented here. They will be added only after the actual hardware and working behavior are confirmed.

## Planned documentation

- [ ] Confirm controller board and IR receiver
- [ ] Add verified circuit diagram and pin connections
- [ ] Add tested source code
- [ ] Document remote buttons and fan speed behavior
- [ ] Add build photos and test results
- [ ] Document safe power, battery, BMS, and charging specifications

## Safety

A 12V fan drawing around 2.7–2.8A at full speed requires a driver and wiring rated for the actual current, with suitable protection. Do not connect the fan directly to a microcontroller pin. Battery charging must use a charger appropriate for the exact battery chemistry and series configuration; do not assume a 14V supply is a suitable charger.

## Contributions and updates

This repository is a development log for the project. Hardware details and code will be updated as they are verified.
