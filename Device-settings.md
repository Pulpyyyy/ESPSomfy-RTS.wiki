*[Version française](fr-Reglages-appareil)*

# Device settings

The **Device** section holds the board's own settings: **Network**, **Radio**, **Security**, **Updates and backup**, **Preferences**. On every page, a save bar appears as soon as something changes.

## Network

### Connection

![Network page, Connection tab](images/en/network.png)

![Networks found by the Wi-Fi scan](images/en/network-scan.png)

- **Wi-Fi**: **Scan Wi-Fi** lists the networks around (strongest first); tap one to fill in its name, then enter the password. A saved password is never shown again: leave the field empty to keep it.
- **Hidden Wi-Fi network**: joins a network that does not broadcast its name. Roaming is then off.
- **Enable roaming**: when several access points share the same name, the board moves to one that is at least 15 dB stronger (checked every 30 s, at most one move every 10 min).
- **Ethernet**: for wired boards. Pick the **board type** (WT32-ETH01, EST-PoE-32, ESP32-EVB, ESP32-POE, T-Internet POE, wESP32) or set the PHY by hand. **Wi-Fi fallback** keeps Wi-Fi as a backup when the cable is down. Saving in Ethernet mode asks you to confirm: wrong Ethernet settings can make the board unreachable.

Changing the connection type, the Ethernet settings, or the Wi-Fi network restarts the board: the interface says so before saving, and reminds you that if it fails the board opens its ESPSomfyRTS network (192.168.4.1). Afterwards it answers at `http://espsomfyrts.local` (or your hostname) or at the address given by your router.

### IP address

DHCP by default. Turn it off to set a static address, mask, gateway and DNS. These settings apply after a **Reboot**.

![Network page, IP address tab](images/en/network-ip.png)

### Fallback access point

When the board has no network to join, it opens its own Wi-Fi network:

- **Name**: the hostname, `ESPSomfyRTS` by default.
- **Password**: `espsomfy` (fixed and public on purpose: it only guards joining this network; the interface stays protected by your PIN or password).
- **Address**: `http://192.168.4.1`.

It opens on first start, when no Wi-Fi network is set, when the Ethernet cable is down in Ethernet-only mode, or after 20 s without connection. It closes once the board is connected, as long as nobody is using it.

## Radio

![The Radio page](images/en/radio.png)

- **Radio** switch: turns the transceiver on. If it fails to start, the Radio menu shows a *disabled* badge.
- **Protocol** and **Bit**: the defaults for new devices (RTS, 56 bits).
- **GPIO Assignment**: pick your board and its pins are set for you. The list depends on the chip (ESP32, S2, S3, C3). For any other wiring, choose **Set manually (advanced user)**, enter the six pins and confirm that you understand the risk (wrong pins can make the board crash at start).
- **Base Frequency** (433.42 MHz for Somfy RTS), **RX Bandwidth**, **Frequency Deviation**, **TX Power** (up to 12 dBm, 10 by default). Saved settings apply at once, without restart.
- At the bottom, **Frames received** counts the frames heard and **Last signal** gives the strength of the last one.
- **Find the frequency** looks for the frequency of a remote: start it, then press a button of the remote repeatedly. The graph shows the signal live; at the end, **Set Frequency** copies the result into the slider (save to keep it).

| Board | SCK | CSN | MOSI | MISO | TX (GDO0) | RX (GDO2) |
|---|---|---|---|---|---|---|
| Default ESP32 | 18 | 5 | 23 | 19 | 13 | 12 |
| ESP32-D1 mini | 18 | 5 | 23 | 19 | 21 | 22 |
| WT32-ETH01 | 14 | 12 | 15 | 4 | 2 | 35 |
| Olimex ESP32-PoE/EVB | 14 | 13 | 15 | 16 | 4 | 36 |
| LilyGO T-Internet POE | 14 | 12 | 15 | 16 | 4 | 35 |
| wESP POE | 18 | 5 | 13 | 32 | 4 | 39 |
| ESP-PoE-32 | 14 | 5 | 13 | 32 | 2 | 35 |
| ESP32s3 Mini | 7 | 6 | 9 | 8 | 3 | 4 |
| XIAO-ESP32-C3 | 8 | 6 | 10 | 9 | 3 | 4 |

> **ESP-PoE-32 (Everything Smart EST-PoE-32), earlier versions**: the preset used GPIO 4 for TX. It now uses GPIO 2, as in the [original project's wiring guide](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Simple-ESPSomfy-RTS-device). If your board was set up with that preset, the Radio page now shows it as **manual** with your real pins: nothing changes until you choose. If your module is wired to GPIO 4, keep the manual setting; if it is wired to GPIO 2, select the preset again.

For wiring and building the hardware, see [Getting started](Getting-started#hardware).

## Security

![The Security page with a PIN code](images/en/security.png)

**Security type**:

- **None**: anyone on your network can use the board.
- **Pin Code**: 4 digits. The login screen validates on the fourth digit.
- **Password**: username and password (32 characters max each).

**Protect configuration only**: control (Home, Home Assistant, API commands) stays open, only the settings ask for the code. Without it, everything asks for it.

Saving asks for a confirmation: if you forget the code, the only way back is a [reset by power cycles](Diagnostics-and-troubleshooting#reset-by-power-cycles). After 5 wrong attempts, each new attempt waits longer, up to 5 minutes.

## Updates and backup

![The Updates and backup page](images/en/updates.png)

### GitHub update

**Github Update** shows whether a newer version exists ("Not checked yet" until the board has looked). A tap opens the update dialog, which checks GitHub again. **Version to install** opens on the version offered; choosing the installed version **reinstalls** it, choosing an older one shows **Go back to …** with a warning, and pre-releases are marked beta. Your shades, rooms, groups, remotes and settings are kept. On a computer, a backup is downloaded automatically before the update starts.

The board installs at boot: it restarts, downloads and installs the firmware then the interface files with everything else stopped, then restarts on the new version. Its interface cannot be reached for 1 to 3 minutes; the update window follows the steps and reloads the page at the end. If the installation fails three times in a row, the board comes back on its current version and the window says so.

If a new firmware fails to start properly (it must run for 60 s within 3 starts), the board goes back to the previous version on its own.

**Manual action required** means the board still uses the old partition layout (versions 2.x): current images do not fit, a one-time USB flash is needed. See [MIGRATION.md](https://github.com/Pulpyyyy/ESPSomfy-RTS/blob/main/MIGRATION.md).

### Manual update

**Firmware Update** and **Interface update (LittleFS)** send files downloaded from the [releases page](https://github.com/Pulpyyyy/ESPSomfy-RTS/releases): `SomfyController.ino.<board>.bin` for the firmware, `SomfyController.littlefs.bin` for the interface. The board checks the content of the file (not its name) and its size before writing anything. **Reload the interface** helps after an update, if the display looks old.

The **Interface update (LittleFS)** dialog also offers **Reinstall the interface from GitHub**: with no file, the board restarts, downloads the interface that goes with its firmware, then restarts. If the interface and the firmware are not the same version, the GitHub update button says so and points to this dialog.

### Backup and restore

![The restore options](images/en/restore.png)

**Backup** downloads a `.backup` file: devices, rooms, groups, linked remotes, repeaters, rolling codes, and the board settings. **Wi-Fi and MQTT passwords are not in it.**

**Restore System** asks for the file and what to restore:

| Option | Default |
|---|---|
| Restore devices and groups | ticked |
| Restore repeaters | unticked |
| Restore system settings (hostname, time, language, colour, presets...) | unticked |
| Restore network settings (Ethernet only when restoring on the same board) | unticked |
| Restore MQTT settings | unticked |
| Restore radio settings | unticked |

The board restarts after a restore. Backups from the original project and from 2.x forks are accepted; the radio settings of a backup from the original project (2.4.x) or from the cjkas fork are not carried over: set the radio up again on the Radio page. After a restore, check the **command repeats** of your devices (see [Devices](Shades#advanced)): an old backup may bring back 0, which makes shades miss orders.

## Preferences

![The Preferences page](images/en/preferences.png)

![The interface in dark mode](images/en/home-dark.png)

- **Board, language and time**: **Hostname** (letters, digits and `-`, 31 characters max), **Time zone**, **Language** (English, Français, Deutsch, Español: the page reloads), **NTP Server** (`pool.ntp.org`).
- **Discovery and updates**: **uPnP Broadcast (SSDP)** makes the board appear in the network folder of Windows and in UPnP tools (Home Assistant also finds it over mDNS); **Updates**: checks once a day whether a new version exists (an hour after a failed check). A board on a stable release is only offered stable releases; from v4.2.0-beta.5, a board already running a pre-release is offered the newer pre-releases too.
- **Appearance**: **Display mode** (auto, dark, light: remembered by this browser only) and **Color**: four tuned colours, the Home Assistant palette, or any colour; the interface adjusts the contrast so text stays readable.

### Position presets

The chips of the [position panel](Daily-control#the-position-panel), shared by all shades: 0, 25, 50, 75 and 100 by default, from 1 to 6 whole values between 0 and 100. 0 shows as *Closed*, 100 as *Open*, and **★ My** is always added. **Default values** restores the original list.

**Reboot** is in the menu, and on the Network page.
