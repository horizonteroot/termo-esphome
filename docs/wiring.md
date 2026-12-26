# Wiring

> ⚠️ **230 V and water.** Switch the power off at the breaker panel and check that there is no voltage before opening the water heater. Do not touch, move or bypass the thermostat, the safety limiter or the safety valve. Read [Safety first](../README.md#️-safety-first) before you start.

Only low-voltage parts are wired here: nothing in these tables connects to 230 V. Keep these wires away from the mains terminals and from the heating element, and power the boards over USB.

## Temperature sensor: MAX6675 to ESP32

For `termo-sensor.yaml`, on a Heltec WiFi Kit 32 (V1/V2).

| MAX6675 | ESP32 | Notes |
| --- | --- | --- |
| VCC | 3V3 | **Never 5V**: the SO output would reach 5 V, and the ESP32 pins are 3.3 V only |
| GND | GND | |
| SCK | GPIO18 | SPI clock |
| SO | GPIO19 | SPI data, from the MAX6675 to the ESP32 |
| CS | GPIO5 | Chip select |

The thermocouple goes to the two screw terminals of the MAX6675 board (+ and −).

- **The temperature goes down when you heat the tip?** The two wires are swapped.
- **Need a longer thermocouple?** Extend it with thermocouple cable of the same type (type K), not with copper wire: every joint with another metal adds an error.

The display, the PRG button and their pins are built into the board: there is nothing to wire.

| Built in | Pin |
| --- | --- |
| OLED SDA | GPIO4 |
| OLED SCL | GPIO15 |
| OLED reset | GPIO16 |
| PRG button | GPIO0 |

> ⚠️ **Heltec V3:** it has an ESP32-S3, which is another chip with other pins. This wiring and `termo-sensor.yaml` do not work on it as they are.

### Where the probe goes

The tip of the thermocouple goes into the sheath of the thermostat, next to the bulbs that are already there. **The bulbs must go back to their place, all the way to the bottom of the sheath.** If a bulb is left partly out, it reads less than the real temperature and the thermostat or the safety limiter cuts off too late.

If the thermocouple does not fit without moving the bulbs out of place, don't force it: leave it out.

## Hot water meter: HRI-A1 to D1 mini

For `contador-agua-caliente.yaml`, on a Wemos D1 mini (ESP8266).

| HRI-A1 | D1 mini | Notes |
| --- | --- | --- |
| White | D5 (GPIO14) | Pulses |
| Brown | G (GND) | Ground |

**The HRI has its own battery: do not connect it to 3.3 V or 5 V.**

On the outlet of the water heater, the meter must be rated for hot water.

### Pull-up resistor

The meter only closes the contact to ground. Something has to hold D5 at 3.3 V the rest of the time, and by default that is the internal pull-up of the ESP8266, which is weak. With a long cable or electrical noise it may not be enough: the meter counts too many liters, or none.

If that happens:

1. Fit a 10 kΩ resistor between D5 and 3V3 on the D1 mini. The white wire stays on D5; the HRI is still not powered from the board.
2. Turn the internal pull-up off in `contador-agua-caliente.yaml` and flash again:

```yaml
      mode:
        input: true
        pullup: false
```
