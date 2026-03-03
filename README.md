# PSA Automotive LCD I2C Driver

A reverse-engineered library and documentation for driving standard automotive segmented LCDs from the PSA Group (Peugeot/Citroën), specifically the central digital cluster used in models like the Citroën C4 (2004-2010), C-Triomphe, and potentially other similar vehicles using cascaded I2C LCD drivers (like PCF8576/PCF8566).

## Overview
These automotive LCDs feature a large central speed display, peripheral gauges (RPM, fuel, water temperature), and various status icons. Out of the factory, they are driven by the car's BSI/CAN bus via an intermediate board. However, the naked LCD panel itself can be driven directly using a standard I2C protocol (5V logic) by connecting directly to the internal ribbon cable.

This repository contains the full pinout, I2C protocol timing, memory mapping, and example code (for ESP32/Arduino) to bring these screens back to life for sim-racing, custom car gauges, or cyber-deck projects.

![All Segments](assets/screen1.jpg)
![Speed](assets/wiring.png)
![Running demo](assets/demo.gif)

## Hardware Requirements
- An ESP32 or any Arduino-compatible microcontroller.
- The naked automotive LCD panel (ribbon cable exposed).
- **Optional but recommended**: A boost converter (e.g., MT3608) to provide 7V~9V for the LCD driving voltage.

### Pinout
The internal ribbon cable typically uses 5 active pins:
1. **VDD (ACC)**: 5V Logic power (for I2C pull-ups and internal logic).
2. **GND**: Common Ground.
3. **SCL**: I2C Clock (50kHz recommended).
4. **SDA**: I2C Data.
5. **V_LCD_PWR**: LCD Driving Voltage. 
   - *Note*: Connecting this to 5V will work but the screen might be dim. For factory-level contrast, inject 7V~9V directly into this pin. Since VDD remains at 5V, **no I2C logic level shifter is needed**.

## Software Protocol
The internal driver chips (PCF8576 cascaded) use address `0x38`. The panel memory is split into a Main Chip (`0xE0`) and a Sub Chip (`0xCE`). 
A critical quirk of this hardware is that the internal memory pointer auto-increments out of bounds across cascaded chips. You **must** explicitly reset the device select pointer (`0x00`) before every 40-byte transmission block.

For a deep dive into the protocol and the exact segment memory map (Byte, Bit), please read the included `CITROEN_C4_LCD_MASTER_DOC.md` (currently available in Chinese in the original repo, translation WIP).

## Quick Start
Check out the `examples/BasicSpeedometer` folder for a ready-to-flash Arduino sketch.

```cpp
#include <Wire.h>
// Setup I2C at 50kHz
Wire.begin(SDA_PIN, SCL_PIN, 50000);

// Initialize display and send data...
```

## Features
- Fully mapped 3-digit main speedometer (0-299 Km/h).
- Fully mapped cruise control digits (0-299).
- Peripheral gauge mappings: RPM tachometer, Fuel level, Water temperature.
- Dual-buffer rendering system to prevent ghosting.
- Simple API to pass `0.0` to `1.0` float ratios to control gauges.

## License
MIT License. Feel free to use this in your custom builds.
