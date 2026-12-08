# ESP32-S3 System Monitor & OLED Experiment

Educational embedded electronics project using an **ESP32-S3-DevKitC-1 (N16R8)** microcontroller and a **1.3" I2C OLED display (SH1106 / SSD1306)** built with **VS Code** and **PlatformIO** (Arduino framework).

---

## What Was Built & Learned

Over the course of this experimental project, we went through the full hardware-and-software bring-up workflow:

1. **Electronics Fundamentals for Beginners**
   * Understanding a **830-point breadboard** (horizontal 5-hole strips `A–E` and `F–J` vs. vertical power rails `+` / `-`).
   * Powering logic safely at **3.3V (`3V3`)** and **Ground (`GND`)** while avoiding short circuits.
   * Using the **I2C** serial bus (`SDA` and `SCL`/`SCK`) to drive an OLED display with just two signal lines.
   * Handling physical layout constraints of a wide **ESP32-S3-DevKitC-1** board on a breadboard and testing direct **Female-to-Female** jumper connections when breadboard contacts caused intermittent/missing bus signals.

2. **PlatformIO Setup & Windows Troubleshooting**
   * Selecting the `esp32-s3-devkitc-1` board target with the `arduino` framework.
   * Enabling Windows **Long Paths** (`LongPathsEnabled = 1`) and clearing incomplete cache/package folders so `framework-arduinoespressif32-esp32s3-libs` extracted cleanly without path-length errors.
   * Cleaning up a duplicate project folder created inside an untitled VS Code workspace.
   * Resolving `COM6` / `COM7` USB serial upload timeouts and omitting `ARDUINO_USB_CDC_ON_BOOT=1` so `Serial` output prints directly over the board's **UART** USB-C port at `115200` baud.

3. **Hardware Bring-Up, I2C Scanning & OLED Graphics**
   * Running an **I2C Scanner** to confirm the OLED responds at address **`0x3C`**.
   * Displaying a live **System Monitor** dashboard (uptime, free heap RAM, animated progress bar, and onboard RGB LED cycling via `neopixelWrite`).
   * Displaying **custom text messages** and **monochrome XBM bitmaps (`drawXBMP`)** with the `U8g2` library.

---

## Hardware & Wiring

### Components
* **Microcontroller:** ESP32-S3-DevKitC-1 (N16R8)
* **Display:** 1.3" OLED I2C module (labeled `VCC`, `GND`, `SCK`, `SDA` on the board silkscreen; detected at I2C address `0x3C`)
* **Prototyping:** 830-point breadboard and Dupont jumper wires (Male-to-Male and Female-to-Female)

### Pin Connections
| OLED Pin | ESP32-S3 Pin | Role |
| :--- | :--- | :--- |
| `VCC` | `3V3` (left side) | 3.3V power supply |
| `GND` | `GND` | Common ground |
| `SDA` | `8` (`GPIO 8`, left side) | I2C serial data |
| `SCK` | `9` (`GPIO 9`, left side) | I2C serial clock |

> **USB-C Ports Note:** Use the **UART** USB-C port for straightforward flashing and `115200` baud Serial Monitor output when `ARDUINO_USB_CDC_ON_BOOT` is not enabled.

---

## Project Photos & Setup Gallery

To include the photos from your session in your repository:

1. Create a folder named `docs/images/` (or `assets/`) inside your project directory.
2. Save your attached photos into that folder and update the filenames below as needed.

### Breadboard & Wiring Photos
* **Initial Breadboard Layout & OLED Placement:**  
  ![Initial breadboard and OLED placement](docs/images/breadboard-initial-layout.jpg)
* **Wiring Attempt with Male-to-Male Jumpers:**  
  ![Male-to-male jumper wiring](docs/images/wiring-male-to-male.jpg)
* **Close-Up of ESP32-S3 Pins & OLED Header:**  
  ![Close-up of ESP32-S3 and OLED connections](docs/images/closeup-esp32s3-oled.jpg)

---

## PlatformIO Configuration & Code

### `platformio.ini`
```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
monitor_speed = 115200

lib_deps =
    olikraus/U8g2 @ ^2.35.19

```

### Source Code (`src/main.cpp`)

All application source code in `src/`, covering:

* I2C bus discovery (`0x3C`)
* System telemetry dashboard (`Uptime`, `Free RAM`, progress bar, onboard RGB LED)
* Custom messages and `24x24` XBM bitmap slides rendered via `U8g2`

---

## Build, Upload & Shutdown

* **Build:** Click the **Checkmark (✓)** icon on the VS Code / PlatformIO status bar.
* **Upload:** Connect the USB-C cable and click the **Right Arrow (→)** icon on the status bar.
* **Serial Monitor:** Open the **Monitor** (`115200` baud) to view logs and I2C scan results.
* **Powering Down:** Close the Serial Monitor if open, then safely unplug the USB-C cable from the board/PC.