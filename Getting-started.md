*[Version française](fr-Mise-en-route)*

# Getting started

## Hardware

You need an **ESP32** board (4 MB of flash at least) and a **CC1101** 433 MHz radio module, connected by 8 wires: power, ground, the four SPI pins (SCK, MOSI, MISO, CSN) and the two data pins GDO0 (TX) and GDO2 (RX).

The original project documents the hardware in detail, and it still applies:

- [Simple ESPSomfy-RTS device](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Simple-ESPSomfy-RTS-device): choosing an ESP32 and a CC1101, wiring, suggested pins for each board, cases.
- [Mini ESP32-S3 device build](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Mini-ESP32s3-Device-Build): a compact build, step by step.
- [Controlling motors with GPIO](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Controlling-Motors-with-GPIO): wired motors through relays.

The other pages of that wiki (software configuration, installation, updates) describe the original firmware and its interface: follow the pages of this wiki instead.

The pins do not have to match a given table: you choose them in the interface. Presets exist for the common boards (see [Device settings › Radio](Device-settings#radio)).

## Which image for which board

| Board | Image |
|---|---|
| ESP32 (DevKit, D1 mini, Ethernet boards) | `esp32` |
| ESP32-WROVER | `esp32wrover` |
| ESP32-C3 | `esp32c3` |
| ESP32-S2 | `esp32s2` |
| ESP32-S3, 4 MB flash | `esp32s3_4mb` |
| ESP32-S3, 8 MB flash | `esp32s3_8mb` |

## Installing the firmware

The first installation is done once over USB. Every later update goes over the network.

**From the browser** (Chrome or Edge): open the [flash page](https://pulpyyyy.github.io/ESPSomfy-RTS/), plug the board in, choose its type and press Install. Nothing to install on the computer.

**With esptool**: download `SomfyController.onboard.<board>.bin.zip` from the [releases page](https://github.com/Pulpyyyy/ESPSomfy-RTS/releases), unzip it, then flash the file it contains at offset 0:

```
esptool.py -p <PORT> write_flash 0x0 SomfyController.onboard.bin
```

Replace `<PORT>` with your serial port (`COM5`, `/dev/ttyUSB0`...).

> Coming from the original project or a 2.x fork? Read [MIGRATION.md](https://github.com/Pulpyyyy/ESPSomfy-RTS/blob/main/MIGRATION.md) first: it keeps your shades paired.

## First start

1. The board opens its own Wi-Fi network: join **`ESPSomfyRTS`**, password **`espsomfy`**.
2. Open **http://192.168.4.1**.
3. In **Device › Network**, press **Scan Wi-Fi**, choose your network, enter its password and save. The board restarts and joins your network; its own network disappears.
4. Open the interface at **http://espsomfyrts.local**, or at the address your router gave it.

As long as no room, device or group exists, Home shows the welcome page:

![The welcome page](images/en/welcome.png)

- **Language first**: Français, English, Deutsch or Español, each written in its own language. The choice applies at once.
- **The steps**: Network, Radio, then Add a device. A step that is done is ticked; the next one to do is outlined.
- At the bottom, **Security** and **Preferences**, to set later if needed.

Then:

1. **Device › Security**: set a PIN or a password. A new board starts without protection.
2. **Device › Radio**: choose your board in **GPIO Assignment**, turn the radio on and save.
3. **Device › Preferences**: language, time zone, colour.
4. [Add your first shade](Shades#adding-a-device).
