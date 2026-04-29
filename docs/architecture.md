# Architecture

## Firmware Style
The code is Arduino-style C++ firmware (`setup()` / `loop()`) using the `Keypad` library.

## File Layout
- `src/main.cpp`: original control logic and pin assignments (preserved behavior)
- `docs/wiring.md`: electrical connections, BOM, and GPIO mapping
- `docs/architecture.md`: software architecture and behavior
- `README.md`: quickstart and run instructions
- `CMakeLists.txt`: repository scaffold note for C/C++ layout consistency

## Runtime Flow
1. **Initialization (`setup`)**
   - Iterate all 12 LED pins.
   - Configure each as `OUTPUT`.
   - Drive each LOW at startup.
2. **Main Loop (`loop`)**
   - Poll keypad with `keypad.getKey()`.
   - If key is valid, route via `switch`.
   - Execute one of:
     - single LED ON (`1`..`8`, `A`..`D`)
     - grouped ON/OFF operations (`9`, `0`, `*`, `#`)
   - Delay 10 ms.

## Behavior Guarantees
- Core logic and key mapping are unchanged from provided source.
- LED control is latching ON for direct keys; explicit OFF commands are only `0` and `#` group commands.

## Portability Note
Although organized as a C/C++ repository, this specific source depends on Arduino APIs (`pinMode`, `digitalWrite`, `delay`) and `Keypad.h`. Build with an Arduino-compatible RP2040 toolchain.
