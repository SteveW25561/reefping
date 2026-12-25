# Flashing Guide

Current release: **RC72** (`v0.9.15-rc72`). Download files from the [Releases](../../releases) page, or flash straight from your browser (Option 1 below).

> Use the files for **your** board. Release files are prefixed `4in-`, `7in-` or `7b-` because the boards have different bootloader and partition files. Do not mix them. **`7in-` is for the 800×480 ESP32-S3 boards (4.3-inch and 7-inch); `7b-` is for the 1024×600 ESP32-P4 board (ESP32-P4-WIFI6-Touch-LCD-7B).**

## Files

| Board | Application | Boot files |
|---|---|---|
| 4-inch (ESP32-S3-Touch-LCD-4B) | `Reefping-4in-RC72.bin` | `4in-bootloader.bin`, `4in-partitions.bin`, `4in-boot_app0.bin` |
| 4.3-inch and 7-inch | `Reefping-7in-RC72.bin` | `7in-bootloader.bin`, `7in-partitions.bin`, `7in-boot_app0.bin` |
| 7-inch P4 (7B) | `Reefping-7b-RC72.bin` | `7b-bootloader.bin`, `7b-partitions.bin`, `7b-boot_app0.bin` |

SHA-256:

| File | 4-inch | 4.3-/7-inch | 7-inch P4 |
|---|---|---|---|
| `Reefping-*-RC72.bin` | `3639a49d4812d44bfa8e20525bc22958309ace824490d0f1f674e10e7ec50e35` | `66ff2f34beabf40780b2384ddaab67267342fdf7416464c7d02e27cb502ff4a1` | `4cd3e464bc8fad95dbeb83bd0013f91c6365f88f1051811508392e3805b5d690` |
| `*-bootloader.bin` | `12c9a10fef2d95a3f6d74dc6089fa8fedc51a77a487be834c9207b8c687b8761` | `841b874f41f0561e700fb7c0995cc9ff2102fa759cfdf7e249b749a867362418` | `1846dc869f93f13a7388f29d51adc7061b02c4d3bd5e3cd7079aa828ae2c5399` |
| `*-partitions.bin` | `ace02503447d0f470692e65fa76002f2d77a92dc81cd3813d8aa66718d716da9` | `1d9cca96de0fe07ad7fc0648b9878ddecd9ce565e38b589ad20fea698ed4c80c` | `b5d6fdb00348e35204835a9fabba71c6207e131316d1cfc7a047a3b98622108c` |
| `*-boot_app0.bin` | `f94c5d786a7a8fab06ac5d10e33bf37711a6697636dc037559ea19cc410a17f0` | `f94c5d786a7a8fab06ac5d10e33bf37711a6697636dc037559ea19cc410a17f0` | `f94c5d786a7a8fab06ac5d10e33bf37711a6697636dc037559ea19cc410a17f0` |

What they are (flash offsets; on the ESP32-P4 (7B) the bootloader goes at `0x2000` instead of `0x0`):

| File | Offset | Purpose |
|---|---|---|
| `*-bootloader.bin` | `0x0` | First-stage bootloader |
| `*-partitions.bin` | `0x8000` | Flash layout: settings, OTA slots, history cache |
| `*-boot_app0.bin` | `0xe000` | Resets the OTA slot pointer so the board boots `ota_0` |
| `Reefping-*.bin` | `0x10000` | The ReefPing application (second OTA slot: `0x310000` on the 4-inch, `0x340000` on the 4.3- and 7-inch, `0x610000` on the 7B) |

## A. Update an existing ReefPing panel over Wi-Fi (easiest)

**Panel already on RC72 or newer (or any build with a Check for update button):** on the panel open **Settings** and tap **Check for update** (or use the same button on the setup page), then answer **Yes** on the panel. The panel downloads the latest release from this repository, checks its signature and installs it. The screen is dark for about a minute and alarms are not watched during that time. If anything fails, the old firmware stays. Settings are kept.

**Older panel (RC65 or earlier), or no internet:** upload the file once, as below.

1. Open the panel's setup page in a browser (scan the QR code on the panel's Settings screen).
2. Use **Firmware update** and upload the single matching `Reefping-*-RC72.bin`.
3. The panel writes the inactive slot and reboots into it. Settings are kept.

## B. First-time install on a new board (USB)

A new board needs **all four files** written at their offsets. Put the four files for your board in one folder (never mix 4-inch and 4.3-/7-inch files), connect USB-C, then pick one method below. Offsets for every method:

| File | Offset |
|---|---|
| `4in-` / `7in-bootloader.bin` | `0x0` |
| `7b-bootloader.bin` (ESP32-P4 only) | `0x2000` |
| `4in-` / `7in-` / `7b-partitions.bin` | `0x8000` |
| `4in-` / `7in-` / `7b-boot_app0.bin` | `0xe000` |
| `Reefping-4in-`, `7in-` or `7b-RC72.bin` | `0x10000` |

USB port: 4-inch, either port works. 4.3-inch, use the top (UART) port. 7-inch, use the UART1 port. 7B, use the USB-to-UART port (try the other USB-C port if none appears).

If the board is not detected, hold **BOOT**, tap **RESET** (or plug in USB while holding BOOT), then release BOOT and try again.

### Option 1: one-click install in your browser (easiest)

Open the **ReefPing web installer**: <https://steveW25561.github.io/reefping/>. Choose your board, click **Install**, pick the serial port and wait for it to finish. It uses ESP Web Tools and flashes the same four files at the offsets above. The 7-inch P4 button is new and has not been tried yet; if it fails, use the command line. Chrome or Edge on Mac, Windows, Linux or ChromeOS; Safari and Firefox do not support Web Serial. It does not erase the board's settings.

### Option 1b: web flasher with your own files (no install)

Use Chrome or Edge on Mac, Windows, Linux or ChromeOS. Safari and Firefox do not support Web Serial.

1. Open Espressif's web flasher: <https://espressif.github.io/esptool-js/> (alternative: <https://adafruit.github.io/Adafruit_WebSerial_ESPTool/>).
2. Click **Connect** and choose the board's serial port.
3. Add four rows: choose each file and enter its offset from the table above.
4. Click **Program** and wait for 100% on every file, then press RESET on the board.

### Option 2: command line, Mac / Linux

```bash
python3 -m pip install esptool
ls /dev/cu.usbmodem* /dev/cu.usbserial* /dev/cu.wchusbserial* 2>/dev/null   # Mac; Linux: ls /dev/ttyACM* /dev/ttyUSB*
```

From the folder with your files, replacing `<PORT>`:

**4-inch**
```bash
esptool --chip esp32s3 --port <PORT> --baud 460800 write_flash 0x0 4in-bootloader.bin 0x8000 4in-partitions.bin 0xe000 4in-boot_app0.bin 0x10000 Reefping-4in-RC72.bin
```

**4.3-inch and 7-inch**
```bash
esptool --chip esp32s3 --port <PORT> --baud 460800 write_flash 0x0 7in-bootloader.bin 0x8000 7in-partitions.bin 0xe000 7in-boot_app0.bin 0x10000 Reefping-7in-RC72.bin
```

**7-inch P4 (7B)** (needs esptool 5 or newer; note `esp32p4`, the `0x2000` bootloader, and no faster than 460800 baud)
```bash
esptool --chip esp32p4 --port <PORT> --baud 460800 write_flash 0x2000 7b-bootloader.bin 0x8000 7b-partitions.bin 0xe000 7b-boot_app0.bin 0x10000 Reefping-7b-RC72.bin
```

Older esptool versions use the command name `esptool.py`. If flashing fails, drop `--baud 460800`. Success shows `Hash of data verified.` for each region. On Linux you may need `sudo usermod -aG dialout $USER` and a re-login.

### Option 3: command line, Windows (PC)

1. Install [Python](https://www.python.org/downloads/) (tick *Add python to PATH*).
2. In PowerShell: `python -m pip install esptool`
3. Plug the board in and find its port in **Device Manager > Ports (COM & LPT)**, for example `COM5`. If no port appears, install the USB-serial driver listed in Waveshare's documentation for your board, and try the other USB-C port or cable.
4. In the folder with your files:

**4-inch**
```powershell
esptool --chip esp32s3 --port COM5 --baud 460800 write_flash 0x0 4in-bootloader.bin 0x8000 4in-partitions.bin 0xe000 4in-boot_app0.bin 0x10000 Reefping-4in-RC72.bin
```

**4.3-inch and 7-inch**
```powershell
esptool --chip esp32s3 --port COM5 --baud 460800 write_flash 0x0 7in-bootloader.bin 0x8000 7in-partitions.bin 0xe000 7in-boot_app0.bin 0x10000 Reefping-7in-RC72.bin
```

**7-inch P4 (7B)**
```powershell
esptool --chip esp32p4 --port COM5 --baud 460800 write_flash 0x2000 7b-bootloader.bin 0x8000 7b-partitions.bin 0xe000 7b-boot_app0.bin 0x10000 Reefping-7b-RC72.bin
```

Windows users who prefer a GUI can use Espressif's **Flash Download Tool** (ESP32-S3, Develop mode): add the four files at the offsets above, select the COM port and click Start.

## C. USB update of a board already running ReefPing (keep settings)

A board that was updated over the air may be booting from its second slot and will ignore a write to `0x10000` alone. Always write `boot_app0.bin` too, and **never** run `erase_flash`:

**4-inch**
```bash
esptool --chip esp32s3 --port <PORT> --baud 115200 write_flash 0xe000 4in-boot_app0.bin 0x10000 Reefping-4in-RC72.bin
```

**4.3-inch and 7-inch**
```bash
esptool --chip esp32s3 --port <PORT> --baud 115200 write_flash 0xe000 7in-boot_app0.bin 0x10000 Reefping-7in-RC72.bin
```

**7-inch P4 (7B)** (write the bootloader too, so it matches the app)
```bash
esptool --chip esp32p4 --port <PORT> --baud 115200 write_flash 0x2000 7b-bootloader.bin 0xe000 7b-boot_app0.bin 0x10000 Reefping-7b-RC72.bin
```

## First-time setup

After the first boot, follow the on-screen setup: join your Wi-Fi, let the panel find your Apex, and log in (login is optional for live readings, required for controls). Setup can later be done from a browser on the setup page, which is PIN-protected.

## Troubleshooting

- Blank or boot-looping after a flash: you probably used the other board's boot files. Reflash all four files from the correct release.
- Settings lost: `erase_flash` was used. Re-enter setup or import an exported settings file.
