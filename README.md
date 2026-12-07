# Arduino–LabVIEW LIFA Base Firmware

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Platform: Arduino](https://img.shields.io/badge/Platform-Arduino%20AVR-00979D.svg)](https://www.arduino.cc/)
[![Host: NI LabVIEW](https://img.shields.io/badge/Host-NI%20LabVIEW-ffdb00.svg)](https://www.ni.com/labview)

Self-contained **LabVIEW Interface for Arduino (LIFA v2.0)** firmware sketch (`LIFA_Base`) bundling all required peripheral drivers in a single directory so it compiles cleanly in the Arduino IDE for laboratory data-acquisition (DAQ) and benchtop automation setups.

---

## Capabilities

The firmware communicates with NI LabVIEW over UART using fixed **15-byte command packets** with checksum validation (`COMMANDLENGTH = 15`):

- **Digital & PWM I/O:** Pin mode configuration, single-pin reads/writes, full digital port writes (`DIO 0–13`), PWM output, and tone generation.
- **Analog Data Acquisition:** Single-channel reads, 6-channel port reads, finite-sample buffered acquisition (`finiteAcquisition`), and continuous streaming (`sampleContinously`).
- **Bus Protocols:** Master **I²C** (`Wire`) and **SPI** (`SPI`) transfers with configurable clock dividers.
- **Actuators & Displays:** Hobby servos (`Servo`), character LCD output (`LiquidCrystal`), 7-segment displays, IR command transmission (`IRremote`), and stepper motor control (`AccelStepper` + `AFMotor`).

---

## Serial Parameters

| Board Target | Default Baud Rate | Packet Size |
| :--- | :--- | :--- |
| **Arduino Uno / Nano** (`ATmega328P`) | `115200` baud | 15 bytes + checksum |
| **Arduino Mega** (`ATmega1280` / `ATmega2560`) | `9600` baud | 15 bytes + checksum |

> Ensure the VISA serial baud rate configured in your LabVIEW `Init.vi` matches `DEFAULTBAUDRATE` in [`LIFA_Base/LabVIEWInterface.h`](LIFA_Base/LabVIEWInterface.h).

---

## Flashing Instructions

1. Open [`LIFA_Base/LIFA_Base.ino`](LIFA_Base/LIFA_Base.ino) in the **Arduino IDE** (keep all companion `.cpp` / `.h` files inside the `LIFA_Base/` sketch folder).
2. Select your target board (**Tools → Board**) and serial port (**Tools → Port**).
3. Click **Upload** to flash the firmware.
4. Connect from **NI LabVIEW** using the LIFA toolkit VIs over NI-VISA. *(For newer LabVIEW releases, consider NI MakerHub LINX as the modern successor toolkit.)*

---

## Repository Contents

```text
LIFA_Base/
├── LIFA_Base.ino          # Main Arduino sketch entrypoint (setup / loop)
├── LabVIEWInterface.h     # Command opcodes, serial constants, and prototypes
├── LabVIEWInterface.ino   # Packet parser, checksum validation, and DAQ handlers
├── AccelStepper.cpp/.h    # Bundled AccelStepper driver
├── AFMotor.cpp/.h         # Bundled Adafruit Motor Shield driver
└── IRremote.cpp/.h/Int.h  # Bundled infrared remote transmitter driver
```

---

## Credits & License

- Original LIFA firmware authored by **Sam Kristoff** and **Kevin Fort** (National Instruments), bundled with open-source `AccelStepper`, `AFMotor`, and `IRremote` drivers.
- Distributed in this repository under the [GNU General Public License v3.0](LICENSE).