# IR Control Design and Firmware Plan

## Intended behavior

The project goal is to use an IR remote to control a 12V DC fan. The final button mapping and supported functions are still to be confirmed.

Possible functions to define after hardware confirmation:

- Fan OFF
- Fan ON
- Speed up / speed down, or fixed speed levels
- Optional remembered speed after power restoration

These are design targets, not claims that the functions are already implemented.

## Information required before writing final firmware

- Exact controller board and operating voltage
- IR receiver model and signal pin
- Driver component and control pin
- Whether fan speed is controlled by PWM or another method
- IR remote model and decoded button values
- Required startup and power-loss behavior

## Firmware acceptance checks

- IR commands decode reliably at practical distance and angle.
- Unknown remote commands do not cause unsafe output states.
- Fan output starts in a defined safe state.
- PWM frequency and duty range suit the selected driver and fan.
- The controller does not reset when the fan starts or changes speed.
- Driver and wiring temperatures remain within component ratings.

## Code status

No firmware is included yet because the exact controller, receiver, driver and verified pin connections have not been established for this repository. Add the complete tested sketch once those details are available.
