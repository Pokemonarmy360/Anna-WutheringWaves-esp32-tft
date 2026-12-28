<p align="center">
  <img width="1280" height="400" alt="Obsessed with Anna (WuWa) ESP32 Color TFT banner" src="https://github.com/user-attachments/assets/ec98686a-54e9-4fca-907a-8881dad4c7a0" />
</p>

<h1 align="center">Obsessed with Anna (WuWa) — ESP32 Color TFT</h1>

<p align="center">
  <strong>Anna</strong> from <strong>Wuthering Waves (WuWa)</strong> — full-color edit on any <strong>ESP32 / ESP32-S3 / ESP32-C5</strong> + <strong>ILI9341 320×240 SPI TFT</strong>.<br>
  <strong>320×240 @ 30 FPS (15.0s)</strong> · <strong>5.20 MB in flash</strong> · <strong>No SD card</strong> · Built with <a href="https://pokemonarmy360.github.io/esp32-video2h/"><strong>ESP32 Video2H</strong></a> (<a href="https://github.com/Pokemonarmy360/esp32-video2h">repo</a>)
</p>

---

## Preview

<p align="center">
  <img width="320" height="240" alt="Obsessed with Anna WuWa preview GIF" src="https://github.com/user-attachments/assets/b50d8005-1515-4830-a54d-86999567c05a" />
</p>

> [!TIP]
> **Made with [ESP32 Video2H](https://pokemonarmy360.github.io/esp32-video2h/) ([GitHub repo](https://github.com/Pokemonarmy360/esp32-video2h))!**
> This project's `video_data.h` was generated using the free, browser-based **ESP32 Video2H** web app — no installs, no Python, no FFmpeg, and zero uploads. Open it to make your own clip (or a smaller `3 MB Huge APP` copy) in seconds.

> [!IMPORTANT]
> **Download `video_data.h` from [Releases](https://github.com/Pokemonarmy360/wuwa-anna-esp32-tft/releases/latest)!**
>
> Because `video_data.h` stores `5.20 MB` of JPEG data as hex C text (`0xff,` = 5 characters per byte), the `.h` file is **`26.2 MB`** on disk — slightly above GitHub's `25 MB` repository web-upload cap. Grab `video_data.h` from the **Releases** tab and place it in the same folder as `wuwa-anna-esp32-tft.ino` and `partitions.csv` before compiling. *(When compiled, it shrinks straight back down to **`5.20 MB`** in ESP32 flash!)*

---

## What You Need

- **MCU:** Any **ESP32 / ESP32-S3 / ESP32-C5 / ESP32-C6** board with **`≥ 16 MB` flash** *(uses the included **`partitions.csv`** for an **`8 MB app0`** slot — total sketch is **`~5.57 MB`**; tested on Waveshare `ESP32-C5-WIFI6-KIT N32R8`)*
- **Display:** Any **ILI9341 320×240 SPI TFT** *(brand doesn't matter)*
- **Touch:** Optional **XPT2046** resistive touch sharing SPI *(not needed; kept deselected in code)*

---

## Wiring Diagram

### Default Pinout (Waveshare ESP32-C5-WIFI6-KIT N32R8)

| Display Pin | ESP32-C5 GPIO | Touch Pin | ESP32-C5 GPIO |
| :--- | :--- | :--- | :--- |
| **VCC** | **3.3V** *(or 5V if `J1` open)* | **T_CLK** | **GPIO 8** *(shared)* |
| **GND** | **GND** | **T_DIN** | **GPIO 7** *(shared)* |
| **RESET** | **RST / EN** | **T_DO** | **GPIO 2** *(shared)* |
| **DC** | **GPIO 24** | **T_CS** | **GPIO 1** *(held `HIGH`)* |
| **CS** | **GPIO 23** | **T_IRQ** | *Not connected* |
| **SCK** | **GPIO 8** *(not `6`!)* | | |
| **SDI (MOSI)** | **GPIO 7** | | |
| **SDO (MISO)** | **GPIO 2** | | |
| **LED (BL)** | **GPIO 25** | | |

```text
ESP32-C5 (N32R8)                    ILI9341 320x240 SPI TFT
----------------                    -----------------------
3.3V     -------------------------> VCC
GND      -------------------------> GND
RST / EN -------------------------> RESET
GPIO 24  -------------------------> DC
GPIO 23  -------------------------> CS
GPIO 8   ---+---------------------> SCK       (not GPIO 6 — avoids BAT_ADC cap)
            +---------------------> T_CLK     (optional touch)
GPIO 7   ---+---------------------> SDI(MOSI)
            +---------------------> T_DIN     (optional touch)
GPIO 2   ---+---------------------> SDO(MISO)
            +---------------------> T_DO      (optional touch)
GPIO 25  -------------------------> LED (Backlight)
GPIO 1   -------------------------> T_CS      (optional touch, kept HIGH)
                                    T_IRQ     (leave empty)
```

- Wire directly (no 10kΩ resistors needed on 3.3V ESP32 logic).
- **Never use `GPIO 15`** on ESP32-C5 N32R8 (internal PSRAM).
- **Using Classic ESP32 or ESP32-S3?** Uncomment the matching preset at the top of `wuwa-anna-esp32-tft.ino` (and set `TFT_BL` / `TOUCH_CS` to `-1` if unused).

---

## How to Upload (Arduino IDE)

### 1. Board Package & Libraries
- **Additional Boards Manager URL** (**File → Preferences**):
  ```text
  https://espressif.github.io/arduino-esp32/package_esp32_index.json
  ```
- **Boards Manager:** install **`esp32`** by Espressif Systems (`3.3.x`+ for ESP32-C5).
- **Library Manager:** install:
  - **`Adafruit GFX Library`**
  - **`Adafruit ILI9341`**
  - **`JPEGDEC`** *(by Larry Bank, `v1.8.2`+)*

### 2. **Tools** Menu Settings (Important: Custom 8 MB Partition!)

| Setting | Value |
| :--- | :--- |
| **Board** | `ESP32C5 Dev Module` *(pick your board for ESP32 / S3)* |
| **Port** | *COM port for UART USB-C* |
| **USB CDC On Boot** | `"Disabled"` |
| **CPU Frequency** | `"240MHz (WiFi)"` |
| **Flash Frequency** | `"80MHz"` |
| **Flash Mode** | `"QIO"` |
| **Flash Size** | **`"16MB (128Mb)"`** or **`"32MB (256Mb)"`** *(NOT `4MB (32Mb)`!)* |
| **Partition Scheme** | **`"Custom"`** *(loads the included **`partitions.csv`** → `8 MB app0`!)* |
| **PSRAM** | `"Enabled"` *(if your board has PSRAM)* |
| **Erase All Flash Before Sketch Upload** | `"Enabled"` *(first upload over other firmware; `"Disabled"` after)* |
| **Upload Speed** | `"921600"` |

> **Keep `partitions.csv` in the same folder as `wuwa-anna-esp32-tft.ino`!** Arduino IDE automatically picks it up when `Partition Scheme` is set to **`Custom`**.

### 3. Flash & Sync
1. Download **`video_data.h`** from **[Releases](https://github.com/Pokemonarmy360/wuwa-anna-esp32-tft/releases/latest)** and drop it beside **`wuwa-anna-esp32-tft.ino`** and **`partitions.csv`**.
2. Open **`wuwa-anna-esp32-tft.ino`** (`video_data.h` opens as the second tab automatically).
3. Click **Upload (→)**. *(Stuck on `Connecting........`? Hold **`BOOT`**, tap **`RST`**, release **`BOOT`**.)*
4. Press **`RST`** when you hit Play to sync.

---

## Want to Make Your Own Smaller Copy (No Custom Partition)?

To make a lighter copy that fits standard **`3.0 MB Huge APP`** (or swap in any other WuWa edit!), drop the MP4 into the free [**ESP32 Video2H** web app](https://pokemonarmy360.github.io/esp32-video2h/) ([source repo](https://github.com/Pokemonarmy360/esp32-video2h)) and tap **`Full-Motion Anime`** (`15 FPS`, JPEG quality `75`).

---

## Files

| File | Where | Description |
| :--- | :--- | :--- |
| `wuwa-anna-esp32-tft.ino` | Repo | Arduino sketch (deduplicated 320×240 @ 30 FPS MJPEG player) |
| `partitions.csv` | Repo | Custom `8 MB app0` partition table (`~9.1 MB` total layout) |
| `video_data.h` | **[Releases](https://github.com/Pokemonarmy360/wuwa-anna-esp32-tft/releases/latest)** | 288 unique baseline `4:2:0` JPEGs mapped to 450 timeline frames (`5.20 MB` flash / `26.2 MB` text) |
| `Obsessed with Anna{wuwa}.mp4` | Repo | Original `960×720` (`4:3`) source edit |
| `LICENSE` | Repo | MIT License (code & docs only — see below) |

---

## License

Code and documentation are released under the **MIT License** — see [LICENSE](LICENSE).

> **Third-party media exclusion:** The MIT License covers the code and documentation only. It does **not** grant rights to Wuthering Waves (WuWa) / Anna assets, the song, the reference video, the preview GIF, the banner, or the embedded frames in `video_data.h`. All rights to the original game character, artwork, and audio belong to their respective owners.

---

## Author

Created and developed by [@Pokemonarmy360](https://github.com/Pokemonarmy360) — Concept, design, testing, and development.

---

## 💖 Support / Contact

Want to test builds, share feedback, or support this project? Connect directly:

[![GitHub](https://img.shields.io/badge/GitHub-Pokemonarmy360-%23121011.svg?style=flat&logo=github&logoColor=white)](https://github.com/Pokemonarmy360) [![Instagram](https://img.shields.io/badge/Instagram-Pokemonarmy360-%23E4405F.svg?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/pokemonarmy360/) [![Discord](https://img.shields.io/badge/Discord-Pokemonarmy360%20Server-%235865F2.svg?style=flat&logo=discord&logoColor=white)](https://discord.gg/gxNmbHDCXB)

- 🐙 **GitHub:** [@Pokemonarmy360](https://github.com/Pokemonarmy360)
- 📸 **Instagram:** [Pokemonarmy360](https://www.instagram.com/pokemonarmy360/)
- 💬 **Discord Server:** [Pokemonarmy360](https://discord.gg/gxNmbHDCXB)
