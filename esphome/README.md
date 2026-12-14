# Doron300 Lower · ESPHome sidekick

A QT Py ESP32-S3 in the Doron300 lower electronics compartment monitors the power supply and SSR area and runs the UHP-350 fan. It handles the fan control loop on the ESP32. Home Assistant supplies the printer's total power reading through the encrypted native API so the sidekick can detect when the printer is active. Kalico runs the printer.

| Hardware | Role | Connection in this build |
| --- | --- | --- |
| AHT20 | Air temperature near the SSR and humidity | I²C, SDA GPIO41 and SCL GPIO40 |
| INA226 with a 2 mΩ shunt | 24 V bus voltage, current and power | Same I²C bus, address `0x40` |
| DS18B20 | UHP-350 temperature | 1-Wire on GPIO17 |
| UHP-350 fan control | 20-step PWM output | GPIO18, 10 kHz |
| Onboard NeoPixel | Status light exposed to Home Assistant | GPIO39 data, GPIO38 power |

The automatic loop runs once per second. It uses the higher of the two local temperatures when both readings are available and uses the available sensor if one reading is missing. The fan starts at up to step 5, rises by up to 7 steps per second and falls by up to 4 steps per second during normal changes. In automatic mode, a missing control temperature or printer power value commands full speed immediately, as does reaching the top of the temperature control range. The dashboard's fan target shows the requested curve value. The PWM output uses the resulting step, capped at 20.

The sidekick publishes retained JSON to `doron300/lower/telemetry` every five seconds when the required readings are available. The `hv_power` field is an estimate calculated by subtracting measured 24 V power from the printer's total power reading.

## Configuration

Copy [doron300-lower.yaml](doron300-lower.yaml) into ESPHome Device Builder. Use [secrets.example.yaml](secrets.example.yaml) as a checklist for your local `secrets.yaml`. Set the Home Assistant power sensor entity, the DS18B20 address and the MQTT broker for your installation, along with your Wi-Fi, API and OTA settings. Enter the DS18B20 address as an unquoted hexadecimal YAML number. The `esp32-s3-devkitc-1` board ID and ESP-IDF framework preserve the settings used for the QT Py in this build.

This source snapshot was read from Device Builder on December 14, 2026. The public copy uses local secrets for installation-specific values.
