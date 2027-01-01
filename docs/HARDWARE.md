# Hardware Inventory and Verification Notes

## Known parts and measurements

| Part / item | Information available | Verification status |
|---|---|---|
| DC fan | 12V 777-type fan | Reported by project owner |
| Fan current | About 2.7–2.8A at full speed | User measurement; conditions not yet recorded |
| Battery pack | Laptop battery pack with BMS | Exact cells and configuration unknown |
| Pack voltage | About 12.6V was noted | Needs confirmation at pack terminals |

## Not yet confirmed

- Microcontroller model and board variant
- IR receiver module and pinout
- MOSFET or motor-driver part number
- Driver and protection arrangement
- Fuse rating and wiring gauge
- Battery chemistry, cell count, capacity and BMS current rating
- Charger model and charging voltage/current
- Fan speed-control topology (PWM, voltage control, or another method)

## Verification procedure

1. Read the markings on each module and semiconductor.
2. Confirm the fan's rated voltage and measure current with a suitable meter.
3. Identify battery chemistry and series configuration from pack/BMS documentation.
4. Check the driver datasheet for current, voltage, thermal and gate-drive requirements.
5. Draw the circuit from actual connections; check polarity before applying power.
6. Add photographs and measured results to this repository.

A 12.6V reading alone does not identify the battery chemistry or charging requirements. Do not connect the fan directly to a microcontroller pin.
