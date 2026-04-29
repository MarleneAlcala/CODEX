# Wiring and GPIO Mapping (Raspberry Pi Pico W)

## Overview
This project connects:
- 1x Raspberry Pi Pico / Pico W
- 1x 4x4 membrane keypad
- 12x LEDs (8 blue + 4 red)
- 12x LED series resistors (220Ω)
- 4x keypad pull-up resistors (1kΩ)

## Components Derived from `diagram.json`
- `wokwi-pi-pico` x1
- `wokwi-membrane-keypad` x1
- `wokwi-led` x12
- `wokwi-resistor` x16
  - 12 x 220Ω (LED current limiting)
  - 4 x 1kΩ (keypad row pull-ups to 3V3)

## Keypad Pin Mapping
| Keypad Signal | Pico GPIO | Code Array |
|---|---:|---|
| C1 | GP19 | `colPins[0]` |
| C2 | GP18 | `colPins[1]` |
| C3 | GP17 | `colPins[2]` |
| C4 | GP16 | `colPins[3]` |
| R1 | GP26 | `rowPins[0]` |
| R2 | GP22 | `rowPins[1]` |
| R3 | GP21 | `rowPins[2]` |
| R4 | GP20 | `rowPins[3]` |

### Keypad Pull-Up Network
Rows R1..R4 are each connected through 1kΩ resistors to 3V3 (as shown in the diagram). This is preserved as-is from Wokwi.

## LED Pin Mapping
All LED cathodes connect to GND. Each anode connects to a GPIO through a 220Ω resistor.

| LED Label | Pico GPIO | `ledPins[]` index | Key action |
|---|---:|---:|---|
| 1 | GP11 | 0 | `1` => ON |
| 2 | GP10 | 1 | `2` => ON |
| 3 | GP9  | 2 | `3` => ON |
| 4 | GP8  | 3 | `4` => ON |
| 5 | GP7  | 4 | `5` => ON |
| 6 | GP6  | 5 | `6` => ON |
| 7 | GP5  | 6 | `7` => ON |
| 8 | GP4  | 7 | `8` => ON |
| A | GP3  | 8 | `A` => ON |
| B | GP2  | 9 | `B` => ON |
| C | GP28 | 10 | `C` => ON |
| D | GP27 | 11 | `D` => ON |

## Functional Key Groups
- `9`: turns ON LEDs 1..8
- `0`: turns OFF LEDs 1..8
- `*`: turns ON LEDs A..D
- `#`: turns OFF LEDs A..D

## Notes / Assumptions
- The provided Wokwi part is `wokwi-pi-pico` (non-W). GPIO mapping remains valid for Pico W.
- No Wi-Fi signals are used by firmware.
