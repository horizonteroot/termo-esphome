# Changelog

## Unreleased

First public version. It compiles with ESPHome 2026.12.2, but it is **not tested on a real board yet**.

- `termo-sensor.yaml`: water heater temperature with a type K thermocouple and a MAX6675, on a Heltec WiFi Kit 32 (V1/V2) with its OLED display.
- `contador-agua-caliente.yaml`: hot water meter with a pulse output, on a Wemos D1 mini.
- `home-assistant/termo-sensor-home-assistant.yaml`: optional Home Assistant package with the hot water temperature and the showers left (from TankWise), and an automation that turns the display on when motion is detected.
- The display shows ON or OFF at the top left, the state of the water heater's switch in Home Assistant (new optional substitution `heater_switch_entity`).
- The display uses the Google Sans font instead of Roboto, as in the video.
- Neither board restarts when Home Assistant is down (`reboot_timeout: 0s` in `api:`), so the meter doesn't lose pulses and the display keeps working.
- Entity names and display texts in Spanish by default, with the English ones next to them.
- Workflow that validates and compiles both ESPHome files.
