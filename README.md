# Pico W Keypad-to-LED Controller

A Raspberry Pi Pico W-compatible firmware project that reads a 4x4 matrix keypad and controls 12 LEDs.

> **Important:** The firmware logic is preserved exactly from the provided source (Arduino-style C++).

## Features
- 4x4 keypad scanning via `Keypad` library
- 12 independent LED outputs
- Group LED controls:
  - `9` / `0` for LEDs 1..8
  - `*` / `#` for LEDs A..D
- Clean C/C++ repository structure for RP2040 projects

## Repository Structure

```text
.
├── CMakeLists.txt
├── README.md
├── docs/
│   ├── architecture.md
│   └── wiring.md
├── include/
└── src/
    └── main.cpp
```

## Hardware Summary
See full wiring in [`docs/wiring.md`](docs/wiring.md).
- 1x Raspberry Pi Pico / Pico W
- 1x 4x4 membrane keypad
- 12x LEDs + 12x 220Ω resistors
- 4x 1kΩ pull-up resistors on keypad rows

## GPIO Summary
- **Keypad columns:** GP19, GP18, GP17, GP16
- **Keypad rows:** GP26, GP22, GP21, GP20
- **LEDs:** GP11, GP10, GP9, GP8, GP7, GP6, GP5, GP4, GP3, GP2, GP28, GP27

## Build / Flash Options

### Option A: Wokwi (fast simulation)
1. Create a new Raspberry Pi Pico project in Wokwi.
2. Paste `src/main.cpp` into the sketch source.
3. Add the provided `diagram.json` content into Wokwi diagram.
4. Start simulation.

### Option B: Real Hardware (Pico W)
Use Arduino IDE or PlatformIO with an RP2040 Arduino core.

#### Arduino IDE
1. Install Arduino IDE 2.x.
2. Add/install an RP2040 core (e.g., Earle Philhower "Raspberry Pi Pico/RP2040").
3. Install `Keypad` library from Library Manager.
4. Select board: **Raspberry Pi Pico W**.
5. Copy `src/main.cpp` logic into your sketch and upload.

#### PlatformIO (alternative)
1. Create a new `raspberrypi` environment for Pico W.
2. Add `Keypad` as dependency.
3. Use `src/main.cpp` directly.
4. Build and upload.

## Wi-Fi Notes
- Pico W wireless hardware is not used in this firmware.
- No credentials are required.
- If Wi-Fi is added later, keep credentials outside source (environment vars or ignored config files).

## Behavior Reference
- Keys `1`..`8` turn ON corresponding blue LEDs.
- Keys `A`..`D` turn ON corresponding red LEDs.
- Key `9` turns ON LEDs `1..8`, key `0` turns them OFF.
- Key `*` turns ON LEDs `A..D`, key `#` turns them OFF.
