*[Version française](fr-Pilotage)*

# Daily control

Everything you need to move your shades lives on one page: **Control › Home**. It opens by default.

## The page at a glance

![The Home page on a computer](images/en/home.png)

<img src="images/en/home-phone.png" width="320" alt="The Home page on a phone">

- **Summary line**: how many devices you have and how many are open ("all closed", "1 open", "3 open"...).
- **Room chips**: **All**, then one chip per room with its device count. Tap a chip to show only that room. The chips are hidden until you create rooms. On a phone they stay on one line and scroll sideways.
- **Groups**: one tile per group, shown above the rooms when you have groups.
- **One section per room**, in the order of your rooms. Devices without a room come last, under **No room**.

When a room holds two shades or more, its header offers **Open all** and **Close all**. These send one order per shade, blind or curtain of that room. Garage doors, gates and dry contacts are never moved by these buttons.

## A device tile

The big number is the **opening in percent**: 100 % is fully open, 0 % fully closed. For a tilt-only blind it is the tilt. Below it, the state: *Opening*, *Closing*, *towards 40 %*, *At My position*, *Partly open*, *Open*, *Closed*. Sun and wind badges appear when the device has a sun sensor.

The buttons:

| Button | Short press | Hold 2 s |
|---|---|---|
| **Up** / **Down** | moves the shade | tilts the slats (shades with tilt only) |
| **My** | goes to the My (favourite) position | opens the position panel on the My tab |
| **Stop** | the My button becomes Stop while the shade or its slats move: it stops them | |
| **Trigger** | one-button devices (garage, gate, dry contact): sends their single command | |

Under My, the tile shows the stored My position, or a dash when there is none. The **star** opens the position panel on the My tab directly.

A hold is cancelled if you slide your finger away or scroll, so scrolling the page never moves a shade.

## The position panel

Tap the drawing of the shade on a tile to open it. It has two tabs.

### Go to

![Position panel, Go to tab](images/en/pos-goto.png)

<img src="images/en/pos-phone.png" width="320" alt="Position panel of a venetian blind on a phone, with its tilt slider">

- **Drag** the shade apron to the position you want. The order leaves when you **release**, not while you drag.
- The **preset chips** jump straight to a position: *Closed*, 25, 50, 75, *Open* by default, followed by **★ My**. You can change the presets in **Device › Preferences** (see [Device settings](Device-settings#position-presets)).
- The **−5, −1, +1, +5** steps, under the note, nudge the target from where it is (the arrow keys do the same). Successive steps are grouped into a single order, sent 0.6 s after the last one.
- Shades with tilt get a tilt slider (0 to 100) with ±1 buttons.

### My position

On this tab, neither dragging nor the steps **move the shade**: nothing is sent until you press **Save My at X %**. The tab opens on the shade's current position; its buttons stay at the bottom of the panel, even on a small phone.

![Position panel, My position tab](images/en/pos-my.png)

- If the shade is already at X %, the position is recorded in the motor right away.
- Otherwise the shade first goes to X %, then the position is recorded in the motor.
- **Clear My** makes the motor forget its favourite position (after a confirmation).
- The button is disabled while the shade moves, and when X % already is the My position.

Close the panel with the ✕ button, a tap outside it, Esc, or the Back button on Android.

## Group tiles

A group tile shows the group name, its room and how many devices it contains, with **Up**, **My** and **Down** (and the sun flag when the group has a sun sensor). A group order is **one radio command** that every member receives at the same time. To create groups, see [Rooms, groups and remotes](Rooms-groups-remotes).

## Good to know

- Every button on this page sends a radio command. If a shade does not react, see [Troubleshooting](Diagnostics-and-troubleshooting#a-shade-does-not-always-react).
- Positions are computed from travel times: for accurate percentages, calibrate each shade once (see [Shades](Shades#travel-and-calibration)).
- Your physical remotes keep working. Link them to their shade so the displayed position follows when someone uses them (see [Shades](Shades#linked-remotes)).
