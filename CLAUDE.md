# CLAUDE.md — ArduinoPhMeter

## Project Overview

Arduino-based pH meter that monitors pH, water temperature (DS18B20), and room temperature (LM35) in real time. The project consists of two components:

1. **Arduino firmware** (`LCD_Keypad_Shield_with_PH_Meter.ino`) — runs on Arduino UNO R3
2. **Windows desktop client** (`VB Sample Program/SerialPortInterface/`) — VB.NET Windows Forms app for remote monitoring and data logging

There are no tests, no CI/CD pipelines, and no package managers. This is a hardware-interfacing embedded project from 2015.

---

## Repository Structure

```
ArduinoPhMeter/
├── LCD_Keypad_Shield_with_PH_Meter.ino   # Arduino UNO firmware (Arduino C++)
├── README.md
├── LICENSE                                # GNU GPL v2
├── Diagram/
│   └── ph_meter_wiring_600x450.PNG        # Hardware wiring diagram
└── VB Sample Program/
    └── SerialPortInterface/
        ├── Form1.vb                       # Main UI logic (VB.NET)
        ├── Form1.Designer.vb              # Auto-generated UI layout
        ├── SerialPortInterface.vbproj     # MSBuild project file
        ├── SerialPortInterface.sln        # Visual Studio 2010 solution
        ├── My Project/                    # Assembly metadata and settings
        ├── bin/Debug/                     # Compiled debug binary (committed)
        └── bin/Release/                   # Compiled release binary (committed)
```

---

## Hardware Setup

### Required Hardware
- Arduino UNO R3
- LCD Keypad Shield (16x2 LCD + 5 buttons)
- pH Meter Board (analog output)
- DS18B20 digital temperature sensor (water temp)
- LM35 analog temperature sensor (room temp, amplified 3x via CA3140 op-amp)
- 3D printed case

### Pin Connections
| Arduino Pin | Connected To |
|---|---|
| D2 | DS18B20 OneWire bus (water temp) |
| A0 | LCD keypad button ADC |
| A1 | LM35 via CA3140 3x amplifier (room temp) |
| A2 | pH board analog output |
| D4–D7 | LCD data lines |
| D8–D9 | LCD RS and Enable |

---

## Arduino Firmware

### File: `LCD_Keypad_Shield_with_PH_Meter.ino`

**Required Libraries** (install via Arduino IDE Library Manager):
- `LiquidCrystal` — built-in Arduino library
- `OneWire` — from http://www.pjrc.com/teensy/td_libs_OneWire.html
- `DallasTemperature` — from http://milesburton.com/Dallas_Temperature_Control_Library

**Target board**: Arduino UNO (ATmega328P)

**Baud rate**: 9600

### Display Modes (state machine via `CurrentMode`)

| Mode | Value | Description | Navigation |
|---|---|---|---|
| Normal | 0 | Shows Room Temp, Water Temp, pH | UP → Debug1, RIGHT → Debug2, SELECT → CalSelect |
| Debug1 | 1 | Shows raw ADC and calculated values for LM35 and pH | DOWN → Normal |
| Debug2 | 2 | Shows pH ADC raw reading, ratio, and computed pH | LEFT → Normal |
| CalSelect | 3 | Choose PH4 or PH7 calibration buffer | UP/DOWN = select, RIGHT = enter, LEFT/SELECT = exit |
| PH4 Cal | 4 | PH4 calibration mode — shows current and stored readings | LEFT → CalSelect |
| PH7 Cal | 5 | PH7 calibration mode — shows current and stored readings | LEFT → CalSelect |

### Sensor Averaging
Both LM35 and pH use a **10-sample rolling average** (circular buffer, `NumReadings = 10`). This reduces noise. The average updates once the buffer is full.

### pH Calculation
```cpp
PhRatio = (Ph4Reading - Ph7Reading) / (Ph7Buffer - Ph4Buffer);
PhValue = (Ph7Reading - PhAverage) / PhRatio + Ph7Buffer;
```
Default calibration constants:
- `Ph7Buffer = 6.86`, `Ph7Reading = 528`
- `Ph4Buffer = 4.01`, `Ph4Reading = 655`

### LM35 Calculation
```cpp
TempValue = (double)TempAverage / 3.4 * (5 / 10.24);
```
The factor of 3.4 accounts for the CA3140 3x amplifier gain and ADC scaling.

---

## Serial Communication Protocol

The Arduino listens for binary commands over serial (9600 baud, 8N1).

### Command Format
```
AA <cmd1> <cmd2> BB
```
- `AA` (0xAA) = STX (start of transmission)
- `BB` (0xBB) = ETX (end of transmission)
- `cmd1` is always `0x01`
- `cmd2` selects the sensor

### Commands

| Hex Command | Description | Response |
|---|---|---|
| `AA 01 01 BB` | Query DS18B20 (water temp) | Float with 2 decimal places + newline |
| `AA 01 02 BB` | Query LM35 (room temp) | Float with 2 decimal places + newline |
| `AA 01 03 BB` | Query pH reading | Float with 2 decimal places + newline |
| `AA 01 04 BB` | Query all three sensors | Three floats, one per line |

Responses are plain ASCII decimal strings terminated with `\r\n`.

---

## Windows Desktop Client (VB.NET)

### File: `VB Sample Program/SerialPortInterface/Form1.vb`

**Language**: VB.NET
**Framework**: .NET Framework 4.0 Client Profile
**IDE**: Visual Studio 2010 Express Edition
**Platform**: x86 (32-bit)

### Building
Open `SerialPortInterface.sln` in Visual Studio 2010 (or compatible version) and build. Pre-compiled binaries are already committed to `bin/Debug/` and `bin/Release/`.

### UI Components (from `Form1.vb`)
| Control | Purpose |
|---|---|
| `cmbPort` | COM port selector (auto-populated on load) |
| `cmbBaud` | Baud rate selector (only 9600 supported) |
| `btnConnect` / `btnDisconnect` | Serial port management |
| `btnWaterTemp` | Send `AA 01 01 BB` |
| `btnRoomTemp` | Send `AA 01 02 BB` |
| `btnPh` | Send `AA 01 03 BB` |
| `bntReadAll` | Send `AA 01 04 BB` |
| `CheckBoxWTauto/RTauto/PHauto/ALLauto` | Enable timer-based auto-polling |
| `CheckBoxWTlog` | Enable CSV file logging to `c:\temp\` |
| `labelWaterTemperature/labelRoomTemperature/labelPhReading` | Display current readings |
| `rtbReceived` | Timestamped log of all received data |

### Threading Model
Serial data is received on a background thread. `ReceivedText()` uses `InvokeRequired` + `SetTextCallback` delegate to safely marshal UI updates to the main thread.

### Data Logging
When `CheckBoxWTlog` is checked, readings are appended to hard-coded CSV files:
- Water temp → `c:\temp\water.csv`
- Room temp → `c:\temp\room.csv`
- pH → `c:\temp\ph.csv`

Format: `HH:mm:ss,<value>`

### Command Tracking
`CommandSend` (string: `"WT"`, `"RT"`, `"PH"`, `"ALL"`) tracks which command was last sent, so the data receiver knows which label to update. For `"ALL"`, `AllIndex` ("1", "2", "3") tracks the multi-response sequence.

---

## Development Conventions

### Arduino Code Style
- camelCase for local variables (`adc_key_in`, `TempValue`)
- ALL_CAPS `#define` constants (`STX`, `ETX`, `btnRIGHT`)
- Single monolithic `.ino` file (no separate header files)
- Inline comments on the same line as the code
- `delay()` used for debouncing and serial timing (not timer-based interrupts)

### VB.NET Code Style
- `OptionStrict Off` — implicit type coercion is allowed
- `OptionInfer On` — type inference is used
- PascalCase for controls (standard WinForms naming)
- Minimal comments; the serial protocol is documented inline as repeated comment blocks

---

## Key Constraints and Gotchas

1. **No `.gitignore`** — compiled binaries (`bin/`, `obj/`) are committed to the repo. Do not delete these unless intentional.

2. **Hard-coded log path** — CSV logging always writes to `c:\temp\`. This directory must exist on Windows. There is no configuration for the path.

3. **Only 3 bytes are written** — `SerialPort1.Write(Buffer, 0, 3)` sends only 3 bytes (index 0–2), not 4. The ETX byte (`BB`) at index 3 is never sent by the VB client. The Arduino's ETX detection still functions because `BB` terminates the while loop on the Arduino side — but the client doesn't send it. This is a known quirk.

4. **pH calibration is volatile** — `Ph4Reading` and `Ph7Reading` are hardcoded constants in the Arduino source. Calibration done via the LCD keypad updates these in-memory only; values are lost on reset. To persist calibration, the `.ino` must be updated and reflashed.

5. **Sensor averaging fills slowly** — The 10-sample average only updates once the circular buffer index wraps to 0. Initial readings may be inaccurate for the first 10 sensor cycles.

6. **LM35 amplifier dependency** — The LM35 temperature formula assumes the CA3140 op-amp provides exactly 3x gain. If the amplifier circuit is different, `TempValue` will be incorrect.

7. **Auto-poll mutual exclusion is partial** — `CheckBoxWTauto`, `CheckBoxRTauto`, and `CheckBoxPHauto` uncheck each other when selected, but `CheckBoxALLauto` disables the others entirely (different behavior). All four share one `Timer1`.

---

## No Build Automation

There is no `Makefile`, shell script, or task runner. To build:

- **Arduino**: Open the `.ino` file in Arduino IDE, select Board = Arduino UNO, select the correct COM port, and click Upload.
- **VB.NET**: Open the `.sln` in Visual Studio 2010+, set configuration (Debug or Release), and build.

There are no automated tests for either component.
