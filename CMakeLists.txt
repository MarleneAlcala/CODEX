cmake_minimum_required(VERSION 3.13)
project(pico_w_keypad_led_controller C CXX)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)

# This source is Arduino-style (setup/loop, Keypad library).
# Build with an RP2040 Arduino core (e.g., Earle Philhower core) in Arduino IDE/PlatformIO.
# This CMake file is provided for repository structure consistency only.

add_custom_target(info ALL
  COMMAND ${CMAKE_COMMAND} -E echo "Use Arduino IDE or PlatformIO to compile src/main.cpp for Raspberry Pi Pico W."
)
