# Light switches

#### Hardware
[Sonoff M5 SwitchMan](https://devices.esphome.io/devices/Sonoff-M5), 2-gang and 3-gang

#### Devices
| Device | Model | Area | Button Left | Button Middle | Button Right |
|---|---|---|---|---|---|
| [`living-room-switch`](../living-room-switch.yaml) | M5-3C-86 | Living Room | Track Light Phase 1 | Track Light Phase 2 | All Off |
| [`living-room-remote-switch`](../living-room-remote-switch.yaml) | M5-3C-86 | Living Room | Track Light Phase 1 (via HA) | Track Light Phase 2 (via HA) | All Off (via HA) |
| [`kitchen-switch`](../kitchen-switch.yaml) | M5-3C-86 | Kitchen | Track Light Phase 1 | Track Light Phase 2 | All Off |
| [`hall-switch`](../hall-switch.yaml) | M5-3C-86 | Hall | Ceiling Light | Corridor Light (HA event only) | Hall light off + Flat Off event |
| [`bathroom-switch`](../bathroom-switch.yaml) | M5-3C-86 | Bathroom | Ceiling Light | Mirror Light (disabled, not wired yet) | All Off |
| [`office-switch-window`](../office-switch-window.yaml) | M5-3C-86 | Office | Window Wall Light (own) | Ceiling Light (via HA) | Door Wall Light (via HA) |
| [`office-switch-door`](../office-switch-door.yaml) | M5-3C-86 | Office | Window Wall Light (via HA) | Ceiling Light (via HA) | Door Wall Light (own) |
| [`bedroom-switch-window`](../bedroom-switch-window.yaml) | M5-3C-86 | Bedroom | Door Wall Light (via HA) | Ceiling Light (via HA) | Window Wall Light (own) |
| [`bedroom-switch-door`](../bedroom-switch-door.yaml) | M5-3C-86 | Bedroom | Door Wall Light (own) | Ceiling Light (via HA) | Window Wall Light (via HA) |
| [`wardrobe-switch`](../wardrobe-switch.yaml) | M5-2C-86 | Wardrobe | Ceiling Light | – | Shelf Light (disabled, not wired yet) |

"All Off" turns off this switch's lights and fires an HA event (`event.<area>_<device>_all_off`) for automations.

#### Relays and red LEDs
| Device | Relay Left | Relay Middle | Relay Right |
|---|---|---|---|
| `living-room-switch` | Track Light Phase 1 | Track Light Phase 2 | unused (LED off) |
| `living-room-remote-switch` | not connected, LED shows Phase 1 state | not connected, LED shows Phase 2 state | unused (LED off) |
| `kitchen-switch` | Track Light Phase 1 | Track Light Phase 2 | unused (LED off) |
| `hall-switch` | Ceiling Light | not connected, LED shows corridor light state | unused (LED off) |
| `bathroom-switch` | Ceiling Light | Mirror Light | unused (LED off) |
| `office-switch-window` | Window Wall Light | not connected, LED shows ceiling light state | not connected, LED shows Door Wall Light state |
| `office-switch-door` | not connected, LED shows Window Wall Light state | not connected, LED shows ceiling light state | Door Wall Light |
| `bedroom-switch-window` | not connected, LED shows Door Wall Light state | not connected, LED shows ceiling light state | Window Wall Light |
| `bedroom-switch-door` | Door Wall Light | not connected, LED shows ceiling light state | not connected, LED shows Window Wall Light state |
| `wardrobe-switch` | Ceiling Light | – | Shelf Light (red LED on GPIO22 follows it) |

The red LEDs on the 3-gang are hardwired to the relays. To show another light's state, the relay is switched too, so it clicks when that light changes.

#### HA entities and setup
| Device | Events | HA setup |
|---|---|---|
| `living-room-switch` | `event.living_room_living_room_switch_all_off` | – |
| `living-room-remote-switch` | `event.living_room_living_room_remote_switch_all_off` | ESPHome integration → device → Configure → tick "Allow the device to perform Home Assistant actions" (buttons do nothing without it). Controls `light.living_room_living_room_switch_track_light_phase_1/_2` (substitutions in the YAML) |
| `kitchen-switch` | `event.kitchen_kitchen_switch_all_off` | – |
| `hall-switch` | `event.hall_hall_switch_corridor_light`, `event.hall_hall_switch_flat_off` | Automations: corridor event → toggle corridor light; flat off event → everything off. Corridor light entity expected as `light.corridor_ceiling_light` (substitution in the YAML) |
| `bathroom-switch` | `event.bathroom_bathroom_switch_all_off` | – |
| `office-switch-window` | – | Tick "Allow the device to perform Home Assistant actions". Ceiling light expected as `light.office_ceiling_light`, Door Wall Light as `light.office_office_switch_door_door_wall_light` (substitutions in the YAML) |
| `office-switch-door` | – | Tick "Allow the device to perform Home Assistant actions". Ceiling light expected as `light.office_ceiling_light`, Window Wall Light as `light.office_office_switch_window_window_wall_light` (substitutions in the YAML) |
| `bedroom-switch-window` | – | Tick "Allow the device to perform Home Assistant actions". Ceiling light expected as `light.bedroom_ceiling_light`, Door Wall Light as `light.bedroom_bedroom_switch_door_door_wall_light` (substitutions in the YAML) |
| `bedroom-switch-door` | – | Tick "Allow the device to perform Home Assistant actions". Ceiling light expected as `light.bedroom_ceiling_light`, Window Wall Light as `light.bedroom_bedroom_switch_window_window_wall_light` (substitutions in the YAML) |
| `wardrobe-switch` | – | – |

All switches also have `Background Brightness` (red LED glow while OFF, default 40%), `Status`, `Restart`, Wi-Fi and uptime diagnostics. Button sensors are internal (not in HA).

#### Pinout
| Function | 3-gang | 2-gang |
|---|---|---|
| Button Left | GPIO04 | GPIO04 |
| Button Middle | GPIO00 (also BOOT) | – |
| Button Right | GPIO15 | GPIO15 |
| Relay Left (+ red LED) | GPIO23 | GPIO23 |
| Relay Middle (+ red LED) | GPIO19 | – |
| Relay Right | GPIO22 (+ red LED) | GPIO19 |
| Red LED Right | (wired to relay) | GPIO22, separate output |
| Status LED (blue) | GPIO05 | GPIO05 |
| Background LED PWM | GPIO18 | GPIO18 |

#### Flashing
Flash once over USB-TTL (3.3V!) with the switch disconnected from mains:

| USB-TTL | Sonoff (flash header) |
|---|---|
| 3V3 | 3V3 |
| GND | GND |
| TX | RX |
| RX | TX |

3-gang: hold the middle button (GPIO00) while powering up.
2-gang: no button on GPIO00, pull GPIO00 to GND on the flash header instead.
After that, updates go over the air from Home Assistant.

#### Notes
- Matter version (part number ending in `W`, e.g. `M5-3C-86W`) is locked and cannot be flashed
- USB-TTL may have enough power to flash but not to boot; it boots normally on mains
- `Background Brightness` sets the red LEDs' glow when the relay is OFF
