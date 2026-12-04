# sonoff_yaml

#### Hardware
[Sonoff M5 SwitchMan](https://devices.esphome.io/devices/Sonoff-M5), 2-gang and 3-gang

| Device | Model | Left | Middle | Right |
|---|---|---|---|---|
| `living-room-switch` | M5-3C-86 | Track Light Phase 1 | Track Light Phase 2 | All Off (button only, relay unused) |
| `wardrobe-switch` | M5-2C-86 | Ceiling Light | – | Shelf Light |
| `hall-switch` | M5-3C-86 | Ceiling Light | Corridor Light (HA event; LED shows corridor light state) | Flat Off (hall light off + HA event, relay unused) |
| `bathroom-switch` | M5-3C-86 | Ceiling Light | Mirror Light | All Off (button only, relay unused) |

#### Pinout
| Function | 3-gang | 2-gang |
|---|---|---|
| Button Left | GPIO04 | GPIO04 |
| Button Middle | GPIO00 | – |
| Button Right | GPIO15 | GPIO15 |
| Relay Left (+ red LED) | GPIO23 | GPIO23 |
| Relay Middle (+ red LED) | GPIO19 | – |
| Relay Right | GPIO22 (+ red LED) | GPIO19 |
| Red LED Right | (wired to relay) | GPIO22, separate output |
| Status LED (blue) | GPIO05 | GPIO05 |
| Background LED PWM | GPIO18 | GPIO18 |

On the 2-gang there is no button on GPIO00: pull GPIO00 to GND on the flash header to enter flash mode.

#### Connections
Flash once over USB-TTL (3.3V!) with the switch disconnected from mains:
`3V3-3V3`, `GND-GND`, `TX-RX`, `RX-TX`. Hold the middle button (GPIO00) while powering up.
After that, updates go over the air from Home Assistant.

#### Notes
- Matter version (part number ending in `W`, e.g. `M5-3C-86W`) is locked and cannot be flashed
- USB-TTL may have enough power to flash but not to boot; it boots normally on mains
- Red LEDs are wired to the relays, `Background Brightness` sets their glow when OFF
