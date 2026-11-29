# Home Assistant

Firmware 9.0.0. The board is an MQTT client. It publishes under `<prefix>/<node>/`, with `prefix` `ironear` unless changed in the broker settings and `node` always the board's serial. The client id is `ironear-<serial>`, the keepalive 45 s. Alerts and discovery are sent with QoS 1. Discovery messages under `homeassistant/` create one device per board. Nothing is sent while the broker is not configured.

## Topics the board publishes

| Topic | Retained | Payload | When |
|---|---|---|---|
| status/online | yes | `online` or `offline`; `offline` is also the will | on connect, on a clean stop, by the broker when the connection dies |
| alert | no | `{event_type, name, label, conf, snr, db, kind, room}` | when a trigger, a filter or the sound phrase routed to Home Assistant fires, at most 30 a minute unless the cap is changed; a scene sends no alert |
| last_alert | yes | `{t, name, label, conf, snr, kind}`; `t` is left out until the clock is set | with every alert, and again on every new connection |
| activity | yes | `ON` or `OFF` | sound above the room floor started or ended |
| sound | yes | `{class, conf, db, floor}` | class change, confidence moved by 15, level moved by 3 dB, or every 60 s; `class` is empty while the room is quiet |
| infrasound | yes | `{db, floor, over, peak}` | 10 to 40 Hz band, mean of 10 s, when it moved by 1 dB or every 10 min |
| diag | yes | `{batt_pct, batt_v, charging, usb, rssi, uptime_s, fw, lora, channel, gps_fix, sats, gps_src, heap}` | every 60 s and when charging, USB or the radio change |
| position | yes | `{latitude, longitude, gps_accuracy}` | moved more than 5 m or every 10 min, only with a fix |
| motion | yes | `ON` or `OFF` | presence sensing detected or cleared motion |
| scene/{slug}/state | yes | `{on, score}` while on, with `lat` and `lon` when GPS is ticked for the scene; `{on}` when off | a learned scene routed to Home Assistant turned on, stays on or turned off |
| ctrl | yes | `{lora, protocol, presence, light}` | after a command and within 5 s of a change made elsewhere |
| report | no | `{serial, name, id, t, label, idx, conf, kind, db, floor, snr, lat, lon, fix, motion}`; `lat`, `lon`, `fix` only with a position, `motion` only once presence sensing has seen motion | with every trigger, filter or scene fire routed to Home Assistant, for other software |
| peer_report | no | the same record plus `peer` and `rssi` | an alert of a house link neighbour that has no broker |
| fleet_nodes | yes | `{n}` | master only, every 60 s |
| relay/{serial}/alert | no | `{event_type, name, conf, snr, db, kind, room, t}` | master only, once per alert of a board heard over the mesh that has no broker |
| relay/{serial}/last_alert, health, position, scene/{slug} | yes | the alert record, `{t, seen_s, batt_pct, batt_v, gps_fix, uptime_min}`, `{latitude, longitude, gps_accuracy}`, `{on, name}` | master only, for boards heard over the mesh that have no broker; discovery creates a device "<name> (via <master>)" with Last alert, Last alert time, Last heard, GPS fix, Battery, Position, an Alert event typed by the alert name like the master's own, and one binary sensor per scene |

## Entities created by discovery

| Entity | Type | Source topic |
|---|---|---|
| Alert | event | alert; `event_type` is the trigger or filter name |
| Last alert, Last alert time | sensor | last_alert |
| Sound activity | binary sensor | activity, turns off 30 s after the last message |
| Detected sound, Sound level est., Room floor est. | sensor | sound; the levels are dBFS plus 120 |
| Infrasound 10-40 Hz est. | sensor | infrasound |
| Battery, Charging, USB power, WiFi signal, Uptime, Firmware, LoRa mesh, Mesh channel set, GPS fix, GPS satellites | sensor and binary sensor | diag |
| the board's serial (its id ends in `_position`) | device tracker | position |
| Motion | binary sensor | motion, only while presence sensing is on, turns off after 60 s |
| one binary sensor per learned scene | binary sensor | scene/{slug}/state, turns off after 90 s |
| LoRa radio | switch | ctrl |
| Radio protocol, Presence sensing, Indicator light | select | ctrl |
| Setup access point, Radio test, Reboot | button | none |
| Boards heard | sensor | fleet_nodes, master only |

## Commands the board accepts

Topic `<prefix>/<node>/cmd/<key>`, one payload per message. A message that arrives retained is ignored. A button acts at most once per 30 s, a setting at most once per 2 s. The board subscribes to `<prefix>/<node>/cmd/#` and `<prefix>/+/status/online`.

| key | Payload | Effect |
|---|---|---|
| lora | `ON` or `OFF` | radio on or off; needs a channel |
| protocol | `Meshtastic` or `MeshCore` | protocol for the next switch-on; a radio that is on changes over at once |
| presence | `off`, `slow` or `fast` | presence sensing mode |
| light | `normal`, `dim` or `off` | indicator light |
| ap | `PRESS` | setup access point for 10 min |
| radio_test | `PRESS` | one test line on the channel |
| reboot | `PRESS` | reboot after 1.5 s |

## Broker settings

| Field | Meaning |
|---|---|
| enabled | the client runs only with `enabled` true and a host |
| host, port | broker address, `/api/mqtt/discover` finds a Home Assistant instance on the home network |
| user, pass | broker credentials, the password is stored and never read back |
| tls | `true` for MQTT over TLS with the board's certificate bundle; set `port` as well (8883 is usual), the flag does not change it; the broker needs a certificate from a public authority and a host name, a self-signed certificate is refused |
| prefix | topic prefix: letters, digits, `_` and `-`, parts separated by `/` |
| last_error | read only: why the last connection attempt failed, empty while connected |

## Examples

The board appears in Home Assistant as soon as the broker is set. An alert arrives only when its trigger or filter is routed to Home Assistant on the Broadcast page, and a scene gets its sensor only when it is routed there.

| Rule | Value |
|---|---|
| entity id | `<type>.ie_<last six digits of the serial, lower case>_<key>`: serial IE-1A2B3C gives `event.ie_1a2b3c_alert`, `sensor.ie_1a2b3c_sound`, `sensor.ie_1a2b3c_sound_level` |
| alert name | the `event_type` attribute of the Alert event entity is the name of the trigger, filter or sound phrase as written on the Broadcast page; a scene is a binary sensor and sends no event |
| scene entity | `binary_sensor.ie_<serial>_scene_<slug>`; the slug is the scene name in lower case; letters and digits stay, each other character becomes `_`: "Silent night" gives `silent_night` |
| conf | 0 to 100 |
| snr, db | dB; the sound level sensors read dBFS plus 120 |

An automation on one alert name:

```yaml
- alias: Whistle turns on the light
  triggers:
    - platform: state
      entity_id: event.ie_1a2b3c_alert
  conditions:
    - condition: template
      value_template: "{{ trigger.to_state.attributes.event_type == 'Whistle' }}"
  actions:
    - action: light.turn_on
      target:
        entity_id: light.hall
```

An automation on a level:

```yaml
- alias: Loud room for one minute
  triggers:
    - platform: numeric_state
      entity_id: sensor.ie_1a2b3c_sound_level
      above: 80
      for: "00:01:00"
  actions:
    - action: notify.notify
      data:
        message: "The room has been above 80 dB est. for a minute."
```
