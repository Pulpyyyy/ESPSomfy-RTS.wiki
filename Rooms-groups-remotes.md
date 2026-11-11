*[Version française](fr-Pieces-groupes-telecommandes)*

# Rooms, groups and remotes

## Rooms

![The rooms list](images/en/rooms.png)

**Home › Rooms and groups › Rooms**. A room only sorts the display: Home shows one section per room, in the order of this list, and its filter chips follow the same order. Drag a room by its handle, or tap the handle for **Move up** / **Move down**. Each row gives the number of devices in the room. Up to **14 rooms**, names of 1 to 20 characters.

Deleting a room does not delete its devices: they go back to *No room*.

## Groups

![The groups list](images/en/groups.png)

![A group sheet with its members](images/en/group-edit.png)

**Home › Rooms and groups › Groups**. A group is a **virtual remote paired with several motors**: one radio command moves all its members at the same time, which is faster and more reliable than one order per shade. Up to **14 groups**, up to 32 devices per group; a device can belong to several groups.

A group has a name, a room, a protocol (RTS, RTW or RTV), a bit length, its own remote ID, an option to swap Up and Down, and its own **command repeats** (same rule as for a shade: keep at least 2).

### Adding a device to a group

Press **Link a Device**. The wizard has four steps:

![The wizard that adds a device to a group](images/en/group-link-wizard.png)

1. **Introduction**: the motor will jog twice during the procedure, once per step that talks to it.
2. **Choose the device** to add (only devices not yet in the group are listed).
3. **Open the motor's memory**: **Open Memory** sends the Prog command with the device's own address. The shade jogs: confirm that it did.
4. **Pair to the group**: hold **Pair to Group**. The shade jogs again; release and confirm. The device is now a member.

Removing a device from a group (✕ on a member) follows the same idea in three steps: open the memory, **Unpair from Group**, confirm.

In the list and on Home, a group shows its **make-up** ("4 shutters, 1 gate") and a stacked thumbnail: the drawing of its types, the back card carrying the next types when there are more than two, dashes for an empty group. When adding a device mixes shutters with a gate or a garage door, the wizard warns that one press would move both; you can go on knowingly. A group's buttons stay off, in its record and on Home, while it has no member; a group with members cannot be deleted, and the interface offers to open it.

![The warning for a group mixing shutters and a gate](images/en/group-mix-warn.png)

The group's Up, My and Down buttons stay disabled until the group has a member. A group that still has members cannot be deleted: remove them first.

## Virtual remote

![The virtual remote](images/en/virtual-remote.png)

**Home › Remotes › Virtual Remote** is a remote whose channels are your devices and groups. The dark screen at the top shows the channel: ‹ and › go to the previous or next one, and a tap on the name opens the full list (groups first, then the devices room by room). The line below the name gives the room and the bit length; it also says when Up and Down are swapped.

The keys match the device: Up, My and Down for shades and awnings, Up, Stop and Down for a 3-button gate or garage door, a single Impulse key for a one-button gate, garage door or dry contact, On and Off for a two-state dry contact. For a venetian blind, a line under the keys says how short and long presses act on the slats. My is sent as a real remote sends it: the motor decides, even if the board simulates the favorite.

Holding a key repeats it until you release it; the key shows how long it was held. The indicator under the screen tells what was sent and when, or that the board did not answer.

**PROG** and the motor settings (My+Up, My+Down, Up+Down, My+Up+Down) only leave after a hold of half a second, so a brush does not open a motor's memory. The panel on the right groups the rest by topic, each shown only when the device supports it:

- **Steps**: Step Up and Step Down, 1 to 127 steps per press (80-bit devices).
- **Other keys**: Stop, Favorite or Toggle when the device has them.
- **Sun and wind**: sun automation on or off, and a frame of the Sun-Wind sensor.
- **Pairing**: a hold of about 3 s on PROG puts the motor in programming mode for 2 minutes, which it leaves on its own. Do not press PROG again meanwhile: a short press would remove this remote from the motor. A link opens the pairing wizard of the device.
- **Motor settings**: the key combinations, with a warning. On a group they change every member at once.

Every key sends a real radio command. Use it for tests and for motor functions that have no button elsewhere.

## Repeater

![The repeater page](images/en/repeater.png)

**Home › Remotes › Repeater** makes the board re-send the frames of a remote that the motor hears badly.

Only use it when the board hears the remote but the motor does not. A repeater adds radio traffic, so never make two boards repeat the same remote.

1. Press **Search Remote**.
2. Press a button on the remote. The window shows the remote it heard (and the device it is linked to, if known): **Repeat** adds it, **Ignore** keeps listening.

The list names, when it knows them, the devices those remotes drive.

Up to **7 remotes**. Remove one with ✕.
