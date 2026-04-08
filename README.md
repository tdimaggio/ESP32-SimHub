# ESP32 SimHub Dashboard — Cheap Yellow Display (CYD)

A SimHub custom protocol dashboard for the **ESP32-2432S028** "Cheap Yellow Display" (CYD).  
Displays RPM bar, gear, lap times, delta, speed, TC/ABS/brake bias, and tyre pressures over USB serial.

Based on [eCrowneEng/ESP-SimHub](https://github.com/eCrowneEng/ESP-SimHub) with display code adapted from [1achy's SUNTON screen repo](https://github.com/1achy/https---github.com-1achy-SIMHUB-ESP32---SUNTON-screen).  
Refactored to be CYD-only — all unused peripheral libraries and hardware support have been stripped out.

---

## Hardware

**Device:** ESP32-2432S028 ("Cheap Yellow Display" / CYD)

| Component | Details |
|-----------|---------|
| MCU | ESP32-WROOM-32E, 240MHz dual core |
| Display | 2.8" ILI9341 TFT, 240×320, resistive touch |
| USB | USB-C for power and flashing |
| USB-Serial | CH340 chip |

**Display pinout (ILI9341 via SPI):**

| Signal | GPIO |
|--------|------|
| SCLK   | 14   |
| MOSI   | 13   |
| MISO   | 12   |
| DC     | 2    |
| CS     | 15   |
| BL     | 21   |

**Touch pinout (XPT2046 via SPI):**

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

Touch the top-left corner to toggle to page 2 (button pad — in progress).

---

## Key Files

| File | Purpose |
|------|---------|
| `src/SHCustomProtocol.h` | All display logic: layout, data parsing, drawing |
| `src/lgfx_user/LGFX_ESP32_esp32-2432s028.hpp` | LovyanGFX pin config for CYD hardware |
| `src/main.cpp` | SimHub protocol engine — don't modify unless you know what you're doing |
| `platformio.ini` | Build config: board, env, lib deps |

---

## Dependencies

```ini
lovyan03/LovyanGFX@^1.1.12
locoduino/RingBuffer@^1.0.4
```

---

## Build & Flash

### Requirements

- [VS Code](https://code.visualstudio.com/) + [PlatformIO extension](https://platformio.org/platformio-ide)
- CH340 driver version **3.5.2019.1** — if Windows auto-updated your driver and it broke, roll back in Device Manager

### Steps

```bash
git clone https://github.com/tdimaggio/ESP32-SimHub.git
cd ESP32-SimHub
# Open in VS Code, let PlatformIO initialize
# Hit the Upload button (→) in the bottom toolbar
```

**If you get `ModuleNotFoundError: No module named 'intelhex'`:**
```bash
C:\Users\<YOUR_USER>\.platformio\penv\Scripts\pip.exe install intelhex
```

### platformio.ini board config

```ini
[env:esp32]
platform = espressif32@^6.9
board = esp32doit-devkit-v1
framework = arduino
```

`esp32doit-devkit-v1` is the correct board target for the CYD despite the name mismatch.

---

## SimHub Configuration

### Custom Protocol Formula

In SimHub → Arduino → My Hardware → Custom Protocol → **EDIT**, paste:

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

### Arduino Mode Settings

- Mode: **Single arduino** (Multiple arduinos mode breaks the connection)
- Baud rate: **115200**
- Scan all serial ports, or select the CH340 COM port explicitly
- Increase maximum connection attempts to at least **10**

### Data Flow

```
SimHub → Custom Protocol formula → USB serial (ARQ) → ESP32 → SHCustomProtocol.read() → display
```

SimHub wraps data in an ARQ (Automatic Repeat reQuest) packet format with CRC checksums. The firmware handles the protocol handshake; your custom protocol receives parsed data via `FlowSerialReadStringUntil(';')`.

---

## Customizing the Display

All display logic lives in `src/SHCustomProtocol.h`. The layout uses a 5×5 grid:

```cpp
static const int SCREEN_WIDTH  = 320;
static const int SCREEN_HEIGHT = 240;
static const int ROWS = 5;
static const int COLS = 5;
static const int CELL_WIDTH  = SCREEN_WIDTH  / COLS;  // 64px
static const int CELL_HEIGHT = SCREEN_HEIGHT / ROWS;  // 48px
```

### Adding a new data field

1. Add a private member variable to `SHCustomProtocol`
2. Read it in `read()` with `FlowSerialReadStringUntil(';')` — order must match the SimHub formula exactly
3. Add the matching field to the SimHub custom protocol formula
4. Draw it in `drawPage1()` using `drawCell()`

### `drawCell()` signature

```cpp
void drawCell(
    int32_t x,        // x position
    int32_t y,        // y position
    String data,      // value to display
    String id,        // unique key for change detection
    String name,      // label text
    String align,     // "left", "right", or "center"
    int32_t color,    // TFT_WHITE, TFT_RED, TFT_GREEN, etc.
    int fontSize,     // 1–7
    bool forceUpdate  // force redraw even if unchanged
)
```

### LovyanGFX drawing primitives

```cpp
tft.fillRect(x, y, w, h, color)
tft.drawRect(x, y, w, h, color)
tft.fillRoundRect(x, y, w, h, radius, color)
tft.setTextColor(fg, bg)
tft.drawString(str, x, y, fontSize)
tft.drawCentreString(str, x, y, fontSize)
tft.drawRightString(str, x, y, fontSize)
```

---

## Troubleshooting

**SimHub shows "Unrecognized"**
- Roll back CH340 driver to 3.5.2019.1
- Switch SimHub to Single arduino mode
- Increase max connection attempts to 10+
- Verify `#define VERSION 'j'` is present in `main.cpp`

**Blank screen after flash**
- Normal — the screen waits for SimHub data. Load into an active game session, not just the garage.

**`esp32-hal-periman.h` compile error**
- Make sure the `moononournation/GFX Library for Arduino` lib is not in `platformio.ini` — it conflicts and isn't needed.

**`ModuleNotFoundError: No module named 'intelhex'`**
```bash
C:\Users\<YOUR_USER>\.platformio\penv\Scripts\pip.exe install intelhex
```

**PlatformIO FileNotFoundError on pioarduino**
- Delete any `[env:espnow-bridge]` or `[env:esp8266]` sections from `platformio.ini`
- Nuke and rebuild the `.pio` folder: `Remove-Item -Recurse -Force .pio`

---

## Credits

- Protocol engine: [eCrowneEng/ESP-SimHub](https://github.com/eCrowneEng/ESP-SimHub)
- Display config inspiration: [1achy's SIMHUB ESP32 SUNTON screen](https://github.com/1achy/https---github.com-1achy-SIMHUB-ESP32---SUNTON-screen)
- Display driver: [LovyanGFX](https://github.com/lovyan03/LovyanGFX)
