<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="DialDisp — Wireless ESP32-C3 Rotary Desk Controller">
</picture>

</div>

<div align="center">
  <img src="https://img.shields.io/badge/ESP32--C3-15161A?style=flat-square&logo=espressif&logoColor=E4E4E7" alt="ESP32-C3">
  <img src="https://img.shields.io/badge/BLE_HID-15161A?style=flat-square&logo=bluetooth&logoColor=E4E4E7" alt="BLE HID">
  <img src="https://img.shields.io/badge/NO_PC_SOFTWARE-15161A?style=flat-square" alt="No PC Software">
  <img src="https://img.shields.io/badge/3D_PRINTED-15161A?style=flat-square" alt="3D Printed">
</div>

<br>

<img src="general%20view.jpg" width="100%" alt="DialDisp 3D-printed wireless rotary desk controller">

<br>

**DialDisp** is a custom 3D-printed wireless desk controller built around an **ESP32-C3**. It pairs an angled **2.01" IPS display (240×296)**, a diffused **24-LED WS2812B halo ring**, and a tactile **EC11 rotary encoder** inside a USB-C rechargeable enclosure.

Once paired over Bluetooth (`DialDisp`), it works natively via standard **BLE HID** — no background companion app, no drivers, no cables.

---

### Modes & controls

Long-press (`> 550 ms`) from any mode returns to the main menu. After 20 seconds of inactivity, the screen dims into a standby digital clock and turns off the LED ring; any turn or click wakes it immediately.

| Mode | Rotate | Short click | Notes |
| :--- | :--- | :--- | :--- |
| **Audio** | System volume (`±5%`) | Mute / unmute | Live 24-LED ring meter + 50% calibration sync in Setup |
| **PC Light** | Screen brightness (`±5%`) | Back to menu | BLE Consumer Control (`0%–100%`) |
| **Media** | Next / previous track | Play / pause | Directional LED pulse feedback |
| **Scroll** | Smooth mouse wheel | `Down Arrow` | Built for feeds, documents, and slides |
| **Workspace** | Switch virtual desktop (`Win+Ctrl+◄/►`) | Lock PC (`Win+L`) | Instant Windows workspace switching |
| **Ambient** | LED brightness (`15–140`) | Cycle 4 themes | Turns TFT backlight off: *Campfire*, *Ocean*, *Aurora*, *Cyberpunk* |
| **Setup** | Navigate / adjust value | Edit / run | 3 UI themes, display/LED brightness, 8 ring colors, manual clock, NVS save |

---

### Gallery

| Desk view & UI | 24-LED diffused halo |
| :---: | :---: |
| <img src="general%20view.jpg" width="100%" alt="DialDisp general view"> | <img src="led%20ring.jpg" width="100%" alt="Diffused 24-LED ring"> |
| Angled 2.01" IPS showing live Audio mode (`65%`) with machined knob. | Top-down view through the translucent 3D-printed diffuser plate. |

| Ambient lamp mode | USB-C charging & switches |
| :---: | :---: |
| <img src="ambient%20light.jpg" width="100%" alt="Ambient campfire mode"> | <img src="usb-c%20charging.jpg" width="100%" alt="USB-C charging port and switches"> |
| TFT backlight off with procedural campfire ember animation. | Integrated USB-C charging port, status LED, and side switches. |

---

### Inside the build

| ESP32-C3 & LED ring wiring | Battery & internal fit |
| :---: | :---: |
| <img src="progress1.jpg" width="100%" alt="ESP32-C3 wiring inside enclosure"> | <img src="progress2.jpg" width="100%" alt="LiPo battery and encoder fit"> |
| ESP32-C3 SuperMini in the base, 24-LED ring under the top diffuser, encoder & side switches. | 3.7V LiPo pouch (`3.7Wh`) tucked neatly behind the 2.01" TFT module. |

---

### Engineering notes

- **Triple-Service BLE HID**: Uses three isolated `0x1812` HID services — Consumer Control (Report `1`), Keyboard (Report `2`), and Mouse Wheel (Report `3`) — to avoid the common ESP32 multi-characteristic notification crash.
- **Boot & background NTP sync**: Runs a ~70 FPS 3-second boot animation, briefly connects to Wi-Fi to sync atomic time (`ptbtime1.ptb.de` / `de.pool.ntp.org` / `time.google.com`, auto CET/CEST), saves time to NVS, shuts Wi-Fi off completely (`WIFI_OFF`), and starts BLE.
- **Zero-bitmap procedural UI**: Every icon, progress bar, and transition is rendered mathematically with `Adafruit_GFX` — no SD card or image arrays required.

---

### Hardware & pinout

**Bill of Materials**
- **MCU**: ESP32-C3 SuperMini
- **Display**: 2.01" IPS TFT (`240×296`, JD9853, SPI)
- **LEDs**: 24-LED WS2812B ring (`NEO_GRB + NEO_KHZ800`)
- **Input**: EC11 rotary encoder with push switch
- **Power**: 3.7V LiPo (`3.7Wh`), USB-C charging module, power switches
- **Case**: Custom 3D-printed enclosure with translucent diffuser top

<details>
<summary><strong>GPIO Pinout (<code>Main code.cpp</code>)</strong></summary>

<br>

| ESP32-C3 Pin | Define | Component | Notes |
| :---: | :--- | :--- | :--- |
| `GPIO 0` | `TFT_RES` | Display `RES` | Hardware reset |
| `GPIO 1` | `TFT_DC` | Display `DC` | Data / command |
| `GPIO 2` | `LED_PIN` | NeoPixel `DIN` | 24× WS2812B data |
| `GPIO 3` | `ENC_CLK` | Encoder `CLK` | Phase A (`INPUT_PULLUP`) |
| `GPIO 4` | `ENC_DT` | Encoder `DT` | Phase B (`INPUT_PULLUP`) |
| `GPIO 5` | `ENC_SW` | Encoder `SW` | Push button, active `LOW` |
| `GPIO 6` | `TFT_SCLK` | Display `SCL` | SPI clock (40 MHz) |
| `GPIO 7` | `TFT_MOSI` | Display `SDA` | SPI MOSI |
| `GPIO 8` | `TFT_BL` | Display `BLK` | Backlight PWM |
| `GPIO 10` | `TFT_CS` | Display `CS` | SPI chip select |

</details>

---

### Flashing

1. In Arduino IDE, install the **esp32** board package (select **ESP32C3 Dev Module**) and these libraries:
   - `Adafruit GFX Library`
   - `Adafruit ST7789 and ST7735 Library`
   - `Adafruit NeoPixel`
2. Open [`Main code.cpp`](Main%20code.cpp) and add your Wi-Fi credentials (and timezone if outside Central Europe):
   ```cpp
   const WifiCred KNOWN_WIFIS[] = {
     { "YOUR_WIFI_SSID_1", "YOUR_WIFI_PASSWORD_1" },
     { "YOUR_WIFI_SSID_2", "YOUR_WIFI_PASSWORD_2" }
   };

   const char* TZ_GERMANY = "CET-1CEST,M3.5.0,M10.5.0/3";
   ```
3. Upload to the ESP32-C3, then pair **`DialDisp`** in your OS Bluetooth settings.
