# sonoff_yaml

ESPHome configurations for Sonoff devices in a Home Assistant smart home: wall light switches and underfloor heating controllers.

## Devices

| Config | Hardware | Purpose |
|---|---|---|
| [`living-room-switch.yaml`](living-room-switch.yaml) | Sonoff M5 3-gang | Living room track lights |
| [`living-room-remote-switch.yaml`](living-room-remote-switch.yaml) | Sonoff M5 3-gang | Second living room switch, controls the lights through HA |
| [`kitchen-switch.yaml`](kitchen-switch.yaml) | Sonoff M5 3-gang | Kitchen track lights |
| [`hall-switch.yaml`](hall-switch.yaml) | Sonoff M5 3-gang | Hall light, corridor light and "Flat Off" events |
| [`bathroom-switch.yaml`](bathroom-switch.yaml) | Sonoff M5 3-gang | Bathroom ceiling and mirror lights |
| [`office-switch-window.yaml`](office-switch-window.yaml) | Sonoff M5 3-gang | Office switch by the window: own wall light, ceiling and door wall light |
| [`office-switch-door.yaml`](office-switch-door.yaml) | Sonoff M5 3-gang | Office switch by the door: window wall light, ceiling and own wall light |
| [`bedroom-switch-window.yaml`](bedroom-switch-window.yaml) | Sonoff M5 3-gang | Bedroom switch by the window: door wall light, ceiling and own wall light |
| [`bedroom-switch-door.yaml`](bedroom-switch-door.yaml) | Sonoff M5 3-gang | Bedroom switch by the door: own wall light, ceiling and window wall light |
| [`wardrobe-switch.yaml`](wardrobe-switch.yaml) | Sonoff M5 2-gang | Wardrobe ceiling and shelf lights |
| [`bedroom-heating.yaml`](bedroom-heating.yaml) | Sonoff Mini R4 Extreme + DS18B20 | Bedroom underfloor heating |
| [`office-heating.yaml`](office-heating.yaml) | Sonoff Mini R4 Extreme + DS18B20 | Office underfloor heating |

## Documentation

- [Light switches](docs/light_switches.md): button layout, pinout, HA entities and flashing
- [Underfloor heating](docs/underfloor_heating.md): wiring and notes

## Usage

1. Put the configs in the ESPHome Device Builder folder (`/config/esphome` on Home Assistant).
2. Create `secrets.yaml` with `wifi_ssid`, `wifi_password`, `ap_password`, `api_key` and `ota_pass`. It is not in this repository.
3. Flash each device once over USB-TTL. After that, updates go over the air from the Device Builder.
