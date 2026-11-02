*[Version française](fr-Diagnostic-depannage)*

# Diagnostics and troubleshooting

## The Diagnostics page

### Radio

The board listens all the time, including to your physical remotes, and keeps statistics on what it hears.

![Diagnostics page, Radio tab](images/en/diag-radio.png)

- **Current frequency**, **Remotes observed**, **Frames analyzed**.
- **Noise floor**: the background level, measured every 10 s while the radio is quiet. It turns red when it is 6 dB or more above its usual level: something nearby is jamming (a power supply, a screen, another 433 MHz device).
- **Board Wi-Fi link**: Wi-Fi signal and reconnections. A weak link (−80 dBm or less, or 5 reconnections or more) is flagged, because the board may then miss commands from Home Assistant.
- **Device table**: for each remote heard, its signal (*Good* from −65 dBm, *Fair* from −80 dBm, *Weak* below), the number of frames and when it was last heard. A **drift** badge means the signal is now 8 dB or more below its own average: a moved antenna, a new obstacle, a battery running low.
- **Recommendations**: for each device, a number of command repeats derived from the margin between its signal and the noise (2 when the margin is large, up to 6 when it is small, with antenna advice). **Apply** writes it into the device.
- **Guided measurement**: press a remote several times; the median of the levels is kept (8 samples at least).
- **Since the last radio change** compares the statistics before and after your last change on the Radio page, to judge whether it helped.

### Logs

The frames received, one per line: key, address, command, rolling code, RSSI, bits, time. **Copy** puts them on the clipboard, for a bug report for example.

![Diagnostics page, Logs tab](images/en/diag-logs.png)

### Board

Chip, processor, memory, flash, file system usage, uptime.

![Diagnostics page, Board tab](images/en/diag-board.png)

## A shade does not always react

1. **Command repeats**: open the device, **Advanced** tab. Below 2, orders get lost, especially when several shades are sent at once. Raise it to 3 or 4 for distant shades, or apply the **Recommendations** of the Diagnostics page.
2. **Use groups** for shades that move together: one group command reaches all of them at once.
3. **Radio level**: check the **Device table** on the Diagnostics page. Move the board or its antenna away from metal and electronic devices.
4. **Frequency**: Somfy RTS uses 433.42 MHz. A motor on 433.92 MHz needs that frequency on the Radio page; one transceiver cannot use both at once.

## Reset by power cycles

If you can no longer reach the interface (wrong network settings, forgotten code), the board can be reset by cutting its power several times in a row.

**One cycle** = plug the board in, then unplug it **less than 5 seconds** later. The count starts over as soon as the board stays powered for 5 seconds. Only real power cuts (or the EN / reset button) count: a crash does not.

- **Exactly 3 cycles**, then leave it powered: Wi-Fi network and password are erased, DHCP is turned back on, **security is turned off**. Devices, groups and every other setting are kept. The board then opens its [fallback access point](Device-settings#fallback-access-point).
- **6 cycles or more**, then leave it powered: **factory reset**. Every setting is erased (network, radio, MQTT, security) along with all devices, groups and rooms. Only the interface files remain.

4 or 5 cycles do nothing. There is no light signal: count carefully. If you can still reach the interface, prefer a restore from a backup.

## Uploads that fail

- **The upload stalls or ends with an empty reply** while pages load fine: if you reach the board through a VPN, the cause is almost always the path MTU (large packets are silently dropped). Lower the MTU of the tunnel (1380 for example), or upload from the same local network as the board.
- **"This file is not a valid ... file"**: the interface checks the content of the file, not its name. Firmware files are `SomfyController.ino.<board>.bin`, the interface is `SomfyController.littlefs.bin`, a backup ends with `.backup`.
- **Size refused**: the board compares the image with its real partition size before writing. Check that the image matches your board. On a board still using the 2.x layout, see [MIGRATION.md](https://github.com/Pulpyyyy/ESPSomfy-RTS/blob/main/MIGRATION.md).
- **Scripts**: when security is on, uploads need the `apikey` header, and an `Origin` header that matches the board's address (see [Integrations](Integrations#authentication)).

## Reporting a problem

![The About page](images/en/about.png)

**About › Report an issue** opens a new issue on GitHub. Mention your firmware version (shown in **Device › Updates and backup**), your board, and if it is a radio problem, copy the relevant lines of **Diagnostics › Logs**.
