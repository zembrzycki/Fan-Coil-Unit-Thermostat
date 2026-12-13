# Z-Rated Thermostat for the Sonoff NSPanel US

A standalone thermostat for a 2-pipe fan coil unit (FCU). It runs ESPHome on a Sonoff NSPanel US with a custom Nextion screen.

![Home screen states](docs/home_states.png)

## Features

- **Runs on its own.** Room temperature comes from the panel's built-in sensor. Home Assistant only supplies the loop-water and outdoor temperatures, and the thermostat keeps working if Home Assistant goes offline.
- **Two relays.** Relay 1 switches the fan and zone valve. Relay 2 switches the fan to high speed.
- **Seasonal changeover.** When the loop water moves into a new band (cooling, heating or inactive), the mode switches once. You can change the mode by hand at any time, and that choice stands until the next real change.
- **Auto fan speed.** During a call, the fan steps up to High when the room is more than a set number of degrees from the setpoint. After every call the speed returns to Low.
- **Settings on the panel.** Hold both hardware buttons for 2 seconds to open Settings: setpoints, fan options, screen, sensors, Wi-Fi and About. Every setting is also exposed in Home Assistant.
- **Gear dial home screen.** The dial face turns blue when cooling, amber when heating and grey otherwise. The status line reads COOLING, HEATING, IDLE, OFF, FAN, STANDBY (the plant turned the unit off) or NO SENSOR. The loop-water coil icon in the header takes the colour of the plant mode, and the fan icon is white on High and grey on Low.
- **Always ready.** The screen dims when idle and never turns off. A touch or a hardware button press while dimmed restores brightness and acts on that press.
- **Self-healing display.** Commands to the screen are paced to avoid overrunning its serial buffer. If an overrun is reported, or once a minute regardless, the firmware resends the current state, so the screen cannot stay out of step with the thermostat.

## Files

| File | Purpose |
|---|---|
| `thermostat.yaml` | ESPHome firmware |
| `thermostat_us.HMI` | Nextion Editor project |
| `thermostat_us.tft` | Compiled screen file, ready to upload |
| `tft_server.py` | Small web server used to upload the screen file (see Install) |
| `Thermostat_Operating_Parameters.pdf` | One-page operating parameters sheet |
| `docs/` | Screen renderings |

## Install

1. **Screen file.** `thermostat_us.tft` is included. To change the layout, open `thermostat_us.HMI` in Nextion Editor, click **Compile**, then use **File → TFT file output**.
2. **Serve it.** Put `thermostat_us.tft` and `tft_server.py` in the same folder and run:
   ```bash
   python3 tft_server.py
   ```
   The server prints the `tft_url` to use. It listens on port 80 by default; change `PORT` at the top of the script if that is taken.
3. **Flash the firmware.** Add your secrets (below), set `tft_url` in `thermostat.yaml`, and install it from the ESPHome dashboard.
4. **Load the screen.** In Home Assistant, open the device page and press **Update Display Firmware**. It takes about 9 minutes.

> [!NOTE]
> Why not host the file in Home Assistant? ESPHome's Nextion uploader needs a plain-HTTP server that answers `HEAD` and `Range` requests. Recent Home Assistant releases return 404 to `HEAD` on `/local`, and the uploader cannot use HTTPS. `tft_server.py` handles both. Any nginx or Caddy server also works.

### Secrets

`thermostat.yaml` expects these keys in `secrets.yaml`:

```yaml
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"
api_key: "your-base64-api-encryption-key"
ota_password: "YourOTAPassword"
ap_password: "YourFallbackAPPassword"
```

## Home Assistant entities

With the default `friendly_name` of `Thermostat`:

| Entity | Purpose |
|---|---|
| `climate.thermostat` | Mode (off / cool / heat), cool and heat setpoints, fan mode (low / high) |
| `switch.thermostat_fan` | Relay 1 (fan and valve) |
| `switch.thermostat_fan_speed` | Relay 2 (high speed); stays in sync with the climate fan mode |
| `switch.thermostat_auto_changeover` | Seasonal changeover on / off |
| `switch.thermostat_auto_fan_speed` | Automatic step-up to High |
| `switch.thermostat_resume_after_plant_off` | Resume heating or cooling after the plant turned the unit off |
| `number.thermostat_*` | Water thresholds, changeover delay, auto fan speed delta, temperature offset, screen brightness and timers |
| `sensor.thermostat_active_setpoint` | The setpoint for the current mode |
| `sensor.thermostat_plant_mode` | Cooling, Heating or Inactive |

Entity ids follow the friendly name. If you rename entities in Home Assistant they survive reflashes; avoid "Recreate entity IDs" on this device.

## Configuration

Everything you are likely to change is in the `substitutions:` block at the top of `thermostat.yaml`:

- the Home Assistant entity ids for loop-water and outdoor temperature;
- `tft_url`, the address of the screen file server;
- the first-boot defaults (changeover thresholds and delay, fan options, brightness and dim timing);
- the setpoint limits;
- the hardware pins.

The first-boot defaults are stored on the device. After the first boot, change them from Home Assistant or from the panel.

## Screens

![All screens](docs/all_screens.png)

## Hardware

Sonoff NSPanel US (ESP32, Nextion NX4832F035, 180° vertical):

| Pin | Function |
|---|---|
| GPIO22 | Relay 1 |
| GPIO19 | Relay 2 |
| GPIO38 | NTC temperature sensor |
| GPIO16 / GPIO17 | Display UART |
| GPIO4 | Display power |
| GPIO14 / GPIO27 | Hardware buttons |

> [!WARNING]
> This device switches mains-powered equipment. Install it to code, or have it installed by a qualified person.

## Credits

- NSPanel US pin mapping from the [Blackymas NSPanel_HA_Blueprint](https://github.com/Blackymas/NSPanel_HA_Blueprint) project.
- Fonts: [Montserrat](https://fonts.google.com/specimen/Montserrat) (SIL OFL 1.1) and [Material Design Icons](https://pictogrammers.com/library/mdi/) (Apache 2.0).
- Nextion file-format research: [newmatik/nextion-hmi-writer](https://github.com/newmatik/nextion-hmi-writer), [hagronnestad/nextion-font-editor](https://github.com/hagronnestad/nextion-font-editor), [leo212/nextion-hmi-tool](https://github.com/leo212/nextion-hmi-tool).
