*[Version française](fr-Volets)*

# Devices

**Home › Devices** lists all your devices: shades, blinds, awnings, curtains, garage doors, gates and dry contacts. Up to **30 devices**.

The list is sorted like Home: one section per room, in room order, then *No room*. Each row shows the drawing of its type and its radio address. The order only matters within a room: only rooms with several devices have a handle. Drag a row by its handle, or tap the handle for **Move up** / **Move down** (keyboard: up and down arrows on the handle). The order of the rooms is set in [Rooms and groups](Rooms-groups-remotes#rooms).

## Adding a device

![The device list](images/en/shades-list.png)

1. Press **Add Device**. The sheet opens on a new device with a unique remote address already chosen.
2. Fill in the **General** tab (name, room, type) and press **Create**.
3. Pair it with the motor (see [Pairing](#pairing-a-motor)).
4. Calibrate its travel times (see [Travel and calibration](#travel-and-calibration)).
5. Link your physical remotes (see [Linked remotes](#linked-remotes)).

Pairing, linking a remote and the rolling code only become available once the device is created.

## The device sheet

The sheet has five tabs: **General**, **Travel and calibration**, **Sensors and outputs**, **Linked remotes**, **Advanced**. If you leave with unsaved changes, the interface asks whether to save or leave without saving.

### General

![Device sheet, General tab](images/en/shade-general.png)

- **Name**: 1 to 20 characters. Commas are not allowed (they are removed as you type).
- **Room**: where the device shows on Home. *No room* puts it at the end.
- **Type**: Shutter, Roller shade, Blind, Drapery (left, center, right), Awning, Garage (1 or 3 buttons), Dry contact (1 or 2 buttons), Gate (left, center, right) and Gate with one button. One-button types show a single **Trigger** button on Home.
- **Behaviour**:
  - **Commands**: swaps Up and Down, for a motor wired the other way round.
  - **Position**: inverts the percentage.
  - **Favorites**: simulates the My position. My then becomes a timed move to the stored position, computed by the board, instead of the motor's own My.

### Travel and calibration

The board does not know where a shade is: it computes the position from the time the shade has been moving. These values make that computation right.

![Device sheet, Travel and calibration tab](images/en/shade-travel.png)

| Field | Range | Meaning |
|---|---|---|
| **Up time / Down time** | 1 to 180 000 ms | full travel, closed to open and open to closed |
| **Slat lift time** | 0 to 60 000 ms (0 = off) | shutters only: time the slats take to stack or unstack at the closed end, before the shade really starts to rise |
| **Winding correction** | 0 to 0.95 (0 = linear) | the roll gets thicker as the shade goes up, so it moves faster near the top: this corrects the % |
| **Step duration** | 1 to 1 000 ms, default 100 | 80-bit RTS only: used to estimate the position after a Step Up / Step Down |

Each field in milliseconds shows its value in seconds below it.

For blinds, a tilt block sets the **tilt type** (none, tilt motor, integrated, tilt only, Euro tilt) and the **tilt time** (default 7 000 ms).

The **Up / My / Down / Toggle** buttons on this tab send real commands, to test your settings.

#### Calibrate with the remote

![The calibration wizard](images/en/shade-calibrate.png)

**Calibrate with the remote** measures the times for you. Save the device first. Two modes:

- **Guided measurement (about 3 min)**: needs a remote linked to the shade. Five measurements: going down from open to the sill, to mid-height and to fully closed, then going up from closed to mid-height and to the top. For each one the wizard brings the shade back to the start, then asks you to press Up or Down **on your remote** and **Stop (My)** when the shade reaches the mark. The timer follows the frames of your remote, so your reaction time is the only error. Pressing the opposite direction cancels a measurement and starts it again; a measurement can also be skipped. At the end, the wizard shows the down and up times, the lift time and the winding correction, checks the top limit, and **Apply** saves them. It then offers to copy the result to other shades (a warning shows when their down time differs by more than 15 %).
- **Copy (no measurement)**: copies up time, down time, lift time and winding correction from one shade to others. Useful for identical windows.

### Sensors and outputs

- **Sun sensor**: for devices driven by a Somfy sun or wind sensor. Adds the sun flag button and the sun and wind badges.
- **Lighting**: a light driven over RTS (a garage light, a lighting receiver) has an address of its own: on a garage motor, its key is memorised separately, through the lighting memorisation step of the motor's manual. Add it as a device of its own, of type **Dry contact**: 1 button when a press toggles it, 2 buttons when it has separate on and off. It becomes a switch in Home Assistant.
- **Low level trigger**: GPIO protocols only; inverts the active level of the outputs.

### Linked remotes

Link the remotes and sensors that already drive this motor, so the board follows what they do. Up to **7 per device**.

![Device sheet, Linked remotes tab](images/en/shade-remotes.png)

1. Press **Link Remote**.
2. Press any button on the remote.

The window shows the remote it heard, and the device it is already linked to, if any: **Link** records it (address and rolling code), **Ignore** keeps listening (useful if it was a neighbour's). Linking only listens: nothing is sent to the motor and the remote stays paired as before. Remove a link with ✕.

### Advanced

![Device sheet, Advanced tab](images/en/shade-advanced.png)

- **Protocol**: RTS, RTW, RTV, or two wired modes, *IO-Relay* and *IO-Remote* (see [Wired motors](#wired-motors-relays)).
- **Bits**: 56 or 80, depending on the motor.
- **Remote ID**: the address this device uses to talk to the motor (1 to 16 777 215, unique). On a device already paired, changing the ID, the protocol or the bits asks for confirmation: the motor only knows the identity it was paired with and would no longer obey. Unpair first, change, then pair again.
- **Unpair**: see below.
- **Command repeats** (0 to 20, default 2): each repeat sends the order again, which gives the motor another chance to hear it. At 0 the order leaves once, with no catching up. A repeat adds about 0.1 s of transmission. **Keep at least 2**: with 0, shades miss orders, especially when several are sent at once.
- **Set Rolling Code**: edits the rolling code. The motor expects the codes of a remote to follow each other: on a device that is already paired, changing it can make the motor stop answering. When in doubt, leave it alone and pair the device again instead.

## Pairing a motor

A device that is not paired yet opens on a card that says so, at the top of the **General** tab, with **Pair** as the main button. Once the device is paired the card goes away, and **Unpair** waits in **Advanced**.

![A device not paired yet](images/en/shade-pair-card.png)

![The pairing wizard, first step](images/en/shade-pair-wizard.png)

**Pair** opens a three-step wizard:

1. **Prepare the motor**: on a remote already paired with this motor, hold **Prog** until the shade jogs (short up and down move). The motor is now listening for two minutes.
2. **Send the pairing signal**: press **Prog** in the wizard (hold it if needed). The shade jogs again when it accepts the device.
3. **Check**: did the motor jog? **It moved: paired** records the state in the board (nothing is sent); **It did not move** goes back one step to try again. At step 2, **Next** only turns on once **Prog** has been sent.

Garage doors follow the same steps with texts adapted to them. **Unpair** works the same way, in reverse. Once you know the procedure, the **Expert** switch at the top of the wizard skips the explanations and puts the **Prog** and confirmation buttons on a single page; the browser remembers the choice.

Before deleting a device, unpair it and remove it from its groups: otherwise its address stays in the motor's memory. If the device still belongs to a group, the interface names the group and offers to open it. If it is still paired, it offers **Unpair first** (or **Delete anyway**).

## Wired motors (relays)

For motors without radio, the board drives relay modules through GPIO pins:

- **IO-Relay**: one pin for Up and one for Down, held active during the move. A dry contact uses a single pin, switched on or off.
- **IO-Remote**: the board presses the Up, Down and My buttons of a remote wired to its pins (one pulse of 200 ms per repeat).

Pick the pins in the **Advanced** tab. The board refuses pins already used by the radio, by Ethernet or by another device. No radio frame is sent in these modes. For the wiring itself, see [Controlling motors with GPIO](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Controlling-Motors-with-GPIO) on the original project's wiki (its configuration paragraph describes the old interface: use the Advanced tab described here).
