# termo-esphome

**Make a plain electric water heater smart with ESPHome: tank temperature, a display and a hot water meter in Home Assistant.**

A plain electric water heater ("termo") tells you nothing: not how hot the water is, and not how much you use. This repository contains two independent ESPHome configurations that add those measurements. They only measure: the water heater keeps working with its own thermostat, exactly as before.

They go with this video:

> 🎬 **How to make a plain electric water heater smart** — on [youtube.com/@horizonteroot](https://youtube.com/@horizonteroot) *(in Spanish)*

> **Status:** derived from a real installation. This public version **compiles, but has not been tested on a board yet**. If something does not work, please open an issue.

---

## ⚠️ Safety first

A water heater is **230 V mains voltage and water** in the same box. A mistake can kill you, cause a fire or burst the tank. Before you start:

- **Switch the power off at the breaker panel** and check with a tester that there is **no voltage** before opening the water heater.
- **Do not touch, move or bypass** the thermostat, the safety limiter or the safety valve. They are what stops the tank from overheating.
- **The bulbs go back to their place, all the way to the bottom of the sheath.** A bulb left partly out reads less than the real temperature.
- **Never switch the heating element on with the tank empty or half full.** Fill it first, and open a hot water tap until the water runs with no air.
- **If in doubt, call a professional.**

This project is provided as-is, without any warranty — you are responsible for your own installation.

---

## Files

Each ESPHome file works on its own: copy only the one you need.

| File | What it does | Hardware |
| --- | --- | --- |
| [`termo-sensor.yaml`](termo-sensor.yaml) | Measures the temperature in the thermostat's sheath and shows it on a display | Heltec WiFi Kit 32 (V1/V2), MAX6675 board, type K thermocouple |
| [`contador-agua-caliente.yaml`](contador-agua-caliente.yaml) | Counts the liters of hot water: flow, day, week, month, year and total | Wemos D1 mini (ESP8266), water meter with a pulse output |
| [`home-assistant/termo-sensor-home-assistant.yaml`](home-assistant/termo-sensor-home-assistant.yaml) | Optional Home Assistant package: hot water temperature and showers left for the display (needs TankWise), and an automation that turns the display on when motion is detected | None |
| [`secrets.example.yaml`](secrets.example.yaml) | Template for your `secrets.yaml` | None |

## Hardware and wiring

Full details in [docs/wiring.md](docs/wiring.md).

> ⚠️ **Heltec V3: not compatible as is.** The V3 has an ESP32-S3, which is another chip with other pins. `termo-sensor.yaml` is for the **V1 and V2**.

### Temperature sensor

| MAX6675 | ESP32 |
| --- | --- |
| VCC | 3V3 (**never 5V**: the SO output would reach 5 V, and the ESP32 pins are 3.3 V only) |
| GND | GND |
| SCK | GPIO18 |
| SO | GPIO19 |
| CS | GPIO5 |

### Hot water meter

The one in the video is a Sensus with an HRI-A1 pulse module, D=1 (1 pulse = 1 liter).

| HRI-A1 | D1 mini |
| --- | --- |
| White | D5 (GPIO14) |
| Brown | GND |

**The HRI has its own battery: do not connect it to 3.3 V or 5 V.**

Any other water meter with a dry contact or open collector output should work by adjusting `liters_per_pulse`. A turbine flow sensor will not: it gives hundreds of pulses per liter, and this file is made for 1 or more liters per pulse.

## Requirements

- [ESPHome](https://esphome.io) (ESPHome Builder in Home Assistant, or the ESPHome CLI). Compiled with 2026.12.2.
- [Home Assistant](https://www.home-assistant.io). The meter also takes the time from it, to reset the day, week, month and year.
- A USB cable for the first flash (later updates are OTA).

## Quick start

1. Copy `termo-sensor.yaml`, `contador-agua-caliente.yaml` or both into your ESPHome configuration folder.
2. Copy `secrets.example.yaml` to `secrets.yaml` (or merge it into your existing one) and fill in your values.
3. Edit the `substitutions:` block at the top of each file (see below). For the meter, set `initial_reading` **before the first flash**.
4. Connect the board over USB, **with nothing else wired to it**, then **Install → Plug into this computer** in ESPHome Builder.
5. Home Assistant discovers the device automatically. Add it.
6. Test it on the table before going near the water heater: warm the tip of the thermocouple with your hand and check that the temperature goes up.
7. Read [Safety first](#️-safety-first) again, switch the power off, and install it.
8. Optional: install the [Home Assistant package](#home-assistant-package-optional).

## Configuration

All the settings you are expected to change live in the `substitutions:` block at the top of each file. Names and texts are in Spanish by default, as in the video; the English ones are in a comment next to each line.

### `termo-sensor.yaml`

| Substitution | Default | Description |
| --- | --- | --- |
| `name` | `termo-sensor` | Hostname / ESPHome node name |
| `friendly_name` | `Termo Sensor` | Name shown in Home Assistant |
| `temperature_name` | `Temperatura` | Name of the temperature entity |
| `display_name` | `Pantalla` | Name of the display switch |
| `showers_text` | `duchas` | Text on the display, under the showers left. No accents |
| `bottom_text` | `fondo` | Text on the display, next to the probe temperature. No accents |
| `heater_switch_entity` | `switch.termo` | Optional: Home Assistant switch of the water heater, shown as ON or OFF |
| `power_entity` | `sensor.termo_potencia` | Optional: Home Assistant entity with the power of the water heater, in W |
| `hot_water_entity` | `sensor.temperatura_agua_caliente` | Optional: temperature of the water that comes out |
| `showers_entity` | `sensor.duchas_disponibles` | Optional: showers left |

The four optional entities are independent: the display leaves out the ones that don't exist. With none of them, it shows only the probe temperature. See [What the display shows](#what-the-display-shows).

### `contador-agua-caliente.yaml`

| Substitution | Default | Description |
| --- | --- | --- |
| `name` | `contador-agua-caliente` | Hostname / ESPHome node name |
| `friendly_name` | `Contador Agua Caliente` | Name shown in Home Assistant |
| `pulse_pin` | `GPIO14` | Pulse input (D5 on the D1 mini) |
| `liters_per_pulse` | `1` | Liters per pulse, the D value of the HRI module (whole number) |
| `initial_reading` | `0` | Liters the meter shows today. Only used the first time |
| `flow_name` | `Caudal` | Name of the flow entity |
| `today_name`, `week_name`, `month_name`, `year_name` | `Agua hoy`, `Agua esta semana`, `Agua este mes`, `Agua este año` | Names of the counters that are reset |
| `total_name` | `Agua total` | Name of the total counter |

### Secrets

| Secret | Description |
| --- | --- |
| `wifi_ssid` | Name of your WiFi network |
| `wifi_password` | Password of your WiFi network |
| `api_encryption_key` | Key that encrypts the connection with Home Assistant. ESPHome Builder generates one, or run `openssl rand -base64 32` |
| `ota_password` | Password for the updates over WiFi |
| `ap_password` | Password of the fallback access point, if WiFi fails (8 characters or more) |

## Entities in Home Assistant

These are the entity IDs with the default names. Home Assistant may add the area to them, so check yours in **Settings → Devices & services → ESPHome**.

| Entity | Default entity ID | English name | What it shows / does |
| --- | --- | --- | --- |
| Temperatura | `sensor.termo_sensor_temperatura` | Temperature | °C at the probe, every 30 s |
| Pantalla | `switch.termo_sensor_pantalla` | Display | Turns the display on for 30 s |
| Caudal | `sensor.contador_agua_caliente_caudal` | Flow | L/min |
| Agua hoy | `sensor.contador_agua_caliente_agua_hoy` | Water today | L, reset at midnight |
| Agua esta semana | `sensor.contador_agua_caliente_agua_esta_semana` | Water this week | L, reset on Monday |
| Agua este mes | `sensor.contador_agua_caliente_agua_este_mes` | Water this month | L, reset on day 1 |
| Agua este año | `sensor.contador_agua_caliente_agua_este_ano` | Water this year | L, reset on January 1 |
| Agua total | `sensor.contador_agua_caliente_agua_total` | Total water | L, never reset. The one to use in the Energy dashboard and in TankWise |

## What the display shows

| Position | What it shows | Where it comes from |
| --- | --- | --- |
| Top left | `ON` or `OFF`: the switch of the water heater. Nothing if its state is unknown or unavailable | `heater_switch_entity` |
| Top right | Power, in W | `power_entity` |
| Large, bottom left | Temperature of the water that comes out or, without that data, of the probe | `hot_water_entity`, or the probe |
| Right, middle | Showers left | `showers_entity` |
| Bottom right | Temperature of the probe, at the bottom of the tank (*fondo*) | The probe |

`ON` means that the switch is on, not that the water heater is heating: with the water hot, its thermostat cuts the power off.

The display turns on for 30 s at boot, when you press the **PRG** button, or with the *Pantalla* switch.

**If Home Assistant is down**, both boards keep working and don't restart (`reboot_timeout: 0s` in `api:`): the display still shows the probe temperature and the meter keeps counting. If a board restarts in the meantime, the meter doesn't know the time until Home Assistant is back, and a midnight reset can be missed.

## What the probe measures (and what it doesn't)

The probe is in the thermostat's sheath, so it measures **the bottom of the tank, not the water that comes out**. Hot water stays at the top: the bottom can be cold while there is still plenty of hot water above, so this temperature alone **does not tell you how much hot water is left**.

## TankWise (optional)

[TankWise](https://github.com/horizonteroot/ha-tankwise) is a Home Assistant integration that estimates the temperature of the water that comes out and the liters left. With it, and with the package below, the display also shows both. **Without TankWise, everything here still works**: the display shows only the probe temperature (and the switch and the power of the water heater, if you set `heater_switch_entity` and `power_entity`).

### Home Assistant package (optional)

1. Create the folder `/config/packages` and copy `home-assistant/termo-sensor-home-assistant.yaml` into it.
2. If you don't have it yet, add this to `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. In the automation, change the motion sensor to yours, or delete that block. Without TankWise, delete the `template` block.
4. Check the configuration and restart Home Assistant.

The package reads two TankWise entities. Their IDs are in English **whatever the language of Home Assistant**; only the visible name is translated:

| Entity ID | Name in English | Name in Spanish |
| --- | --- | --- |
| `sensor.tankwise_outlet_temperature` | Estimated outlet temperature | Temperatura de salida estimada |
| `sensor.tankwise_available_liters` | Hot water available | Agua caliente disponible |

Yours can be different if you renamed them, if you have more than one water heater in TankWise (the second one ends in `_2`), or if you first installed TankWise with a version older than 0.4.0. In that case, change them in the package.

## Tips

- **The temperature goes down when you heat the tip:** the two wires of the thermocouple are swapped.
- **Longer thermocouple:** extend it with thermocouple cable of the same type, not with copper wire.
- **Check the meter with a bucket:** fill a 10 L bucket and see whether *Agua total* goes up by 10.
- **The meter must be rated for hot water** if it goes on the outlet of the water heater.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| The meter counts too many liters, or none | The internal pull-up of the D1 mini may be too weak. Fit an external 10 kΩ resistor and set `pullup: false`, see [docs/wiring.md](docs/wiring.md#pull-up-resistor) |
| With another meter, some pulses are missed or counted twice | `internal_filter` is set to the 124 ms pulse of the HRI. Adjust it to the pulse of your meter |
| The meter lost some liters after a power cut | The totals are saved every hour, so as not to wear out the flash memory. At most the last hour is lost |
| The board restarts every 15 minutes | It has no WiFi. It is the ESPHome default, and it is kept so that the board recovers its connection by itself |
| The Heltec boots but never finds your WiFi | Some clones have a 26 MHz crystal, see the [derivador-esphome wiring guide](https://github.com/horizonteroot/derivador-esphome/blob/main/docs/wiring.md#esp32-module-crystal) |

## Credits

- [ESPHome](https://esphome.io) and [Home Assistant](https://www.home-assistant.io).

## License

MIT — see [LICENSE](LICENSE).

---

**Horizonte Root** · *From the root to the horizon* · [YouTube](https://youtube.com/@horizonteroot)
