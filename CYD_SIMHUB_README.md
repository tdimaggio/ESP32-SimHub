# CYD SimHub Dashboard — ESP32-2432S028 (Cheap Yellow Display)

A SimHub custom protocol dashboard for the ESP32-2432S028 "Cheap Yellow Display" (CYD).
Displays RPM bar, gear, lap times, delta, speed, TC/ABS/brake bias, and tyre pressures over USB.

Based on the [eCrowneEng/ESP-SimHub](https://github.com/eCrowneEng/ESP-SimHub) firmware with
display code adapted from [1achy's SUNTON screen repo](https://github.com/1achy/https---github.com-1achy-SIMHUB-ESP32---SUNTON-screen).

---

## Hardware

**Device:** ESP32-2432S028 (Cheap Yellow Display / CYD)
- ESP32-WROOM-32E module (240MHz dual core)
- 2.8" ILI9341 TFT display, 240x320, resistive touch
- USB-C for power and flashing
- CH340 USB-serial chip

**Display pinout (ILI9341):**
| Signal | GPIO |
|--------|------|
| SCLK   | 14   |
| MOSI   | 13   |
| MISO   | 12   |
| DC     | 2    |
| CS     | 15   |
| BL     | 21   |

**Touch pinout (XPT2046):**
| Signal | GPIO |
|--------|------|
| SCLK   | 25   |
| MOSI   | 32   |
| MISO   | 39   |
| CS     | 33   |

---

## Dashboard Layout

```
┌─────────────────────────────────────┐
│ RPM Bar (green → orange → red)      │
├──────────┬──────────┬───────────────┤
│ Best Lap │          │         Delta │
│ Last Lap │  GEAR    │       Delta P │
│ Curr Lap │  (big)   │               │
│          ├──────────┤               │
│          │  Speed   │  FL  │  FR   │
├──────────┴──────────┤               │
│  TC  │  ABS  │  BB  │  RL  │  RR  │
└───────────────────────────────────-─┘
```

---

## Key Files

| File | Purpose |
|------|---------|
| `src/SHCustomProtocol.h` | Display layout, data parsing, drawing logic |
| `src/lgfx_user/LGFX_ESP32_esp32-2432s028.hpp` | LovyanGFX pin config for CYD hardware |
| `src/main.cpp` | SimHub protocol engine (don't touch unless you know what you're doing) |
| `platformio.ini` | Build config — board, libs, environment |

---

## Dependencies

```ini
lovyan03/LovyanGFX@^1.1.12
locoduino/RingBuffer@^1.0.4
https://github.com/paulo-raca/ArduinoBufferedStreams.git#5e3a1a3d140955384a07878c64808e77fa2a7521
```

`ArduinoBufferedStreams` provides `LoopbackStream.h`, required by `lib/FullLoopbackStream/`
(used by `ECrowneDataProxy` for the serial stream abstraction layer).

Everything else in the base eCrowneEng repo is legacy Arduino peripheral support
(TM1638, NeoPixel, motor shields etc) that isn't used by this build but doesn't
hurt anything. Future refactor goal: strip to only what's needed.

**Removed dependencies (not needed):**
- `lemmingdev/ESP32-BLE-Gamepad` — BLE gamepad feature stripped out
- `h2zero/NimBLE-Arduino` — same
- `moononournation/GFX Library for Arduino` — causes `esp32-hal-periman.h` compile error, not needed

---

## Build & Flash

### Requirements
- VS Code + PlatformIO extension
- CH340 driver version **3.5.2019.1** (older is fine, newer breaks)
  - If Windows auto-updated your driver and it broke, roll back in Device Manager

### Steps

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
# Open in VS Code, let PlatformIO initialize
# Hit the Upload button (→) in the bottom toolbar
```

If you get `ModuleNotFoundError: No module named 'intelhex'`:
```bash
C:\Users\YOUR_USER\.platformio\penv\Scripts\pip.exe install intelhex
```

### Board config in platformio.ini
```ini
[env:esp32]
platform = espressif32@^6.9
board = esp32doit-devkit-v1
framework = arduino
```

`esp32doit-devkit-v1` is the correct target for the CYD despite the name mismatch.

---

## SimHub Configuration

### Custom Protocol
In SimHub → Arduino → My Hardware → Custom Protocol → EDIT, paste:

```
format([DataCorePlugin.GameData.NewData.SpeedKmh],'0') + ';' +
isnull([DataCorePlugin.GameData.NewData.Gear],'N')+ ';' +
format([CarSettings_CurrentDisplayedRPMPercent],'0')+ ';' +
format([CarSettings_RPMRedLineSetting],'0')+ ';' +
left([CurrentLapTime],3,8) + ';'+ left([LastLapTime],3,8) + ';' +
left([BestLapTime],3,8) + ';' +
format([PersistantTrackerPlugin.SessionBestLiveDeltaSeconds],'0.000') + ';'+
format([PersistantTrackerPlugin.SessionBestLiveDeltaProgressSeconds],'0.00') + ';' +
format([TyrePressureFrontLeft], '00.0') + ';' +
format([TyrePressureFrontRight], '00.0') + ';' +
format([TyrePressureRearLeft], '00.0') + ';' +
format([TyrePressureRearRight], '00.0') + ';' +
[TCLevel] + ';' +
[TCActive] + ';' +
[ABSLevel] + ';' +
[ABSActive] + ';' +
isnull([GameRawData.Graphics.TCCut]) + ';' +
[TCLevel] + '  ' + [GameRawData.Graphics.TCCut] + ';' +
abs(format([BrakeBias], '00.0')) + ';' +
format([Brake], '0') + ';' +
[LapInvalidated] + ';'
```

### Arduino Mode
- Set to **Single arduino** mode (Multiple arduinos mode breaks the connection)
- Baud rate: **115200**
- Scan all serial ports, or select the CH340 COM port explicitly
- Increase maximum connection attempts to at least 10

### Data Flow
```
SimHub → Custom Protocol formula → USB serial (ARQ protocol) → ESP32 → SHCustomProtocol.read() → display
```

SimHub sends data wrapped in an ARQ (Automatic Repeat reQuest) packet format with CRC checksums.
The firmware handles protocol handshake, the custom protocol receives parsed data via `FlowSerialReadStringUntil(';')`.

---

## Customizing the Display

All display logic is in `src/SHCustomProtocol.h`. The layout uses a 5x5 grid:

```cpp
static const int SCREEN_WIDTH = 320;
static const int SCREEN_HEIGHT = 240;
static const int ROWS = 5;
static const int COLS = 5;
static const int CELL_WIDTH = SCREEN_WIDTH / COLS;   // 64px
static const int CELL_HEIGHT = SCREEN_HEIGHT / ROWS;  // 48px
```

### Adding a new data field from SimHub
1. Add a new variable to `SHCustomProtocol` private members
2. Read it in `read()` with `FlowSerialReadStringUntil(';')`
3. Add it to the SimHub custom protocol formula (must match order exactly)
4. Draw it in `drawPage1()` using `drawCell()`

### drawCell() signature
```cpp
void drawCell(
    int32_t x,        // x position
    int32_t y,        // y position  
    String data,      // value to display
    String id,        // unique key for change detection
    String name,      // label text
    String align,     // "left", "right", or "center"
    int32_t color,    // TFT_WHITE, TFT_RED, TFT_GREEN etc
    int fontSize,     // 1-7
    bool forceUpdate  // force redraw even if unchanged
)
```

### LovyanGFX drawing primitives available on `tft`
- `tft.fillRect(x, y, w, h, color)`
- `tft.drawRect(x, y, w, h, color)`
- `tft.fillRoundRect(x, y, w, h, radius, color)`
- `tft.setTextColor(fg, bg)`
- `tft.drawString(str, x, y, fontSize)`
- `tft.drawCentreString(str, x, y, fontSize)`
- `tft.drawRightString(str, x, y, fontSize)`

---

## Troubleshooting

**SimHub shows "Unrecognized"**
- Roll back CH340 driver to 3.5.2019.1
- Switch SimHub to Single arduino mode
- Increase max connection attempts
- Make sure `#define VERSION 'j'` in main.cpp

**Blank screen after flash**
- Screen is waiting for SimHub data — this is normal
- Load into an active game session, not just the garage

**`SHFastIO.h: No such file or directory`**
- Unused include leftover from original SimHub source. Remove `#include "SHFastIO.h"` from `src/SHButton.h`.

**`LoopbackStream.h: No such file or directory`**
- Missing `ArduinoBufferedStreams` library. Add to `platformio.ini` lib_deps:
  `https://github.com/paulo-raca/ArduinoBufferedStreams.git#5e3a1a3d140955384a07878c64808e77fa2a7521`

**`SHLedsBackpack.h: No such file or directory`**
- Unconditional include in `main.cpp` that should be guarded. Wrap line 959 with `#ifdef INCLUDE_LEDBACKPACK` / `#endif`.

**`esp32-hal-periman.h` compile error**
- Remove `moononournation/GFX Library for Arduino` from platformio.ini lib_deps entirely

**`ModuleNotFoundError: No module named 'intelhex'`**
```bash
C:\Users\YOUR_USER\.platformio\penv\Scripts\pip.exe install intelhex
```

**PlatformIO FileNotFoundError on pioarduino**
- Delete the `[env:espnow-bridge]` and `[env:esp8266]` sections from platformio.ini
- Nuke `.pio` folder and rebuild: `Remove-Item -Recurse -Force .pio`

**BleGamepad compile errors**
- Remove all BleGamepad/NimBLE includes and references from SHCustomProtocol.h
- Remove those libs from platformio.ini

---

## Refactor Goals (for Claude Code)

This repo is a good working base but has a lot of baggage from the generic ESP-SimHub project.
Target state for a clean CYD-specific repo:

- [ ] Strip all unused peripheral libs (TM1638, TM1637, motor shields, NeoPixel, OLED, Nokia LCD etc)
- [ ] Strip all unused `#define` blocks in main.cpp for features we'll never use
- [ ] Clean up platformio.ini to only have `[env:esp32]` with minimal deps
- [ ] Move display config into a cleaner header structure
- [ ] Add second display config for the spare CYD unit
- [ ] Document the SimHub data fields and their indices in the protocol string
- [ ] Consider adding a second page with different data (fuel, weather, standings etc)
