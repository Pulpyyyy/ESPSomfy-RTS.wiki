*[Version française](fr-Integrations)*

# Integrations

**Integrations › Home Assistant and MQTT** gathers the two ways to connect the board to your home automation.

## Home Assistant

![The Home Assistant and MQTT page](images/en/integrations.png)

### ESPSomfy-RTS Companion (recommended)

[ESPSomfy-RTS Companion](https://github.com/Pulpyyyy/ESPSomfy-RTS-companion) is the integration made for this firmware. Install it from HACS (the **Open in HACS** button on the page does it in one click, **Installation guide** shows the steps). It finds the board on its own and connects with your security code.

With this firmware (4.3.0 or later), Companion 4.5.0 makes each remote a device, with one trigger per button and short or long presses of up, down and My. A Somfy remote that drives nothing on the board can be added from the integration page (**Add remote**) and used as a scene switch. Commands sent by Home Assistant are reported as such, the favorite position has its button and setting, and a repair warns about a restart after a crash or about shades shown twice by the MQTT discovery.

Home Assistant finds the board on its own: the board announces itself over UPnP (SSDP, as `urn:schemas-pulpyyyy-org:device:Somfy:1`, which can be turned off in **Device › Preferences › Discovery and updates**) and over mDNS (the `_espsomfy_rts._tcp` service). Neither crosses routers: if Home Assistant sits on another network segment (VLAN), add the board by its IP address.

### The official integration

The original ESPSomfy-RTS-HA integration also finds the board and works with it; Companion is the one made for this firmware.

### Over MQTT

You can also skip the integrations and use Home Assistant's MQTT discovery (see below, **Publish Discovery**). Shades appear as `cover` entities (dry contacts as `switch`), grouped under one device per board. Groups get no discovery entity.

## MQTT

| Field | Default | Notes |
|---|---|---|
| **MQTT Connection** | off | turns the client on; under the switch, a line says whether the board is connected to the broker (read when the page opens and a few seconds after saving) |
| Protocol | MQTT | **MQTTS** for TLS (port 8883). The broker certificate must be signed by a public authority: there is no "insecure" mode |
| Host, Port | 1883 | the port follows the protocol while it is at 1883 or 8883 |
| **Username**, **Password** | empty | the password is never shown again once saved; leave it empty to keep it |
| **Root Topic** | `espsomfy-xxxxxx` | prefix of every topic. Required; no `+` or `#`, does not start with `/` or `$`, 64 characters max. Left empty, it is set from the board's id |
| **Client ID** | `client-<mac>` | |
| **Publish Discovery** | off | publishes the Home Assistant configuration |
| **Discovery Topic** | `homeassistant` | shown when discovery is on |

The board does not try to connect while a shade is moving, and retries every 10 s, then less and less often (up to every 5 min).

### Published topics

All under `<root>/`. *R* = retained.

- `status`: `online`, or `offline` (last will) *R*; `ipAddress`, `host`, `firmware`, `serverId` *R*; `mac`.
- `shades` and `groups`: JSON list of ids *R*.
- `rooms/<id>/name`, `sortOrder` *R*.
- `shades/<id>/...`: `name`, `remoteAddress`, `shadeType`, `tiltType`, `flipCommands`, `flipPosition` *R*; `position`, `target`, `direction`, `mypos`, `myTiltPos` *R*; `tiltPosition`, `tiltTarget`, `tiltDirection` when the shade has tilt *R*; `sunny`, `sunFlag` (sun sensor), `windy`, `lastRollingCode`, and command events `cmd`, `cmdSource`, `cmdAddress`.
- `groups/<id>/...`: `name`, `remoteAddress`, `groupType`, `direction`, `flipCommands`... *R*; `sunny`, `sunFlag`, `windy`.

Values are plain text: `true` / `false`, numbers in decimal. `direction` is `-1` going up, `0` stopped, `1` going down. Positions published while a shade moves are not retained; the final one is.

Discovery configurations go to `<discovery topic>/cover/espsomfy_<serverId>/shade<id>/config` (or `switch/...`), retained.

### Commands

Publish a whole number to `<root>/shades/<id>/<command>/set` (or `groups/<id>/...`):

| Command | Payload | Effect |
|---|---|---|
| `target` | 0 to 100 | go to a position |
| `tiltTarget` | 0 to 100 | go to a tilt position |
| `direction` | negative / 0 / positive | Up / My / Down |
| `mypos`, `myTiltPos` | -1 to 100 | set or clear the My position |
| `sunFlag` | 1 / 0 | sun flag on / off |
| `sunny`, `windy` | 1 / 0 | send a sensor frame |
| `position`, `tiltPosition` | 0 to 100 | correct the stored position, **without** moving the shade |

Groups accept `direction`, `sunFlag`, `sunny` and `windy`.

## HTTP API

The web interface and the API share port **80**. A second port, **8081**, serves the subset Home Assistant uses (shade lists, commands, `/discovery`).

### Authentication

When security is on (see [Device settings](Device-settings#security)), call `/login` with `{"pin": "1234"}` or `{"username": "...", "password": "..."}`. The answer carries an `apiKey`; send it in an `apikey` header on the following requests. The key is tied to your IP address and stays valid until the PIN or password changes. After 5 wrong attempts, each new attempt waits longer (up to 5 min).

With **Protect configuration only**, reading the state and sending commands need no key; only changes to the configuration do.

On port 80, the board also refuses requests coming from another site: send an `Origin` (or `Referer`) header equal to the `Host` you call, or none at all. This matters for scripts that upload files (`/updateFirmware`, `/updateApplication`, `/restore`).

### Main routes

| Route | Use |
|---|---|
| `GET /controller` | everything: shades, groups, rooms, radio, version |
| `GET /shades`, `/groups`, `/rooms` | lists |
| `/shadeCommand?shadeId=1&command=up` | `up`, `down`, `my`, `stop`, `stepUp`, `stepDown`, `toggle`, `prog`... or `target=0..100`; optional `repeat` |
| `/tiltCommand?shadeId=1&target=50` | tilt |
| `/groupCommand?groupId=1&command=down` | group |
| `/setPositions` | correct the stored position, no radio |
| `/setSensor` | send a sun or wind frame |
| `GET /backup?attach=1` | download a backup |
| `GET /discovery` (port 8081) | identity and version, time since start (`uptime`), reason of the last restart (`resetReason`), MQTT discovery on (`mqttDisco`) |

Commands accept GET, PUT or POST, with query parameters or a JSON body.

## WebSocket

Port **8080** pushes live events in the form `42[<event>,<json>]`: `shadeState`, `shadeCommand`, `groupState`, `roomState`, the added and removed events of each, `fwStatus`, `updateProgress`, `memStatus`, `wifiStrength`, `ethernet`, `frequencyScan`. Raw radio frames (`remoteFrame`) are only sent after joining room 0 (`join:0:<apiKey>` when security is on). The button presses of every remote heard (`remoteHeard`: address, command, `phase` press or release, duration, signal strength, no rolling code) are sent after joining room 1 (`join:1:<apiKey>`).
