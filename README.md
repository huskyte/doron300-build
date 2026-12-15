# Doron300 build log

This is the build log for my Doron300 delta printer. The electronics bring together a Spider H7 mainboard, an EBB42 toolboard and a 7-inch KlipperScreen unit with its own Linux host and onboard eMMC. The build also has a CPAP part-cooling setup, two chamber heaters and a separate ESPHome controller for the lower compartment.

[Read the illustrated build diary](docs/BUILD-DIARY.md).

[Browse the printable STL files](stl/README.md).

- [Fusion v3 STEP assembly](https://github.com/huskyte/doron300-build/releases/download/cad-v424/Doron300-v424-Fusion-v3.step) — repaired assembly with all three Upper CA Skirts V02.
- [Original v424 STEP assembly (ZIP)](https://github.com/huskyte/doron300-build/releases/download/cad-v424/Doron300-v424-STEP.zip) — original reference.

## Hardware overview

| Subsystem | Hardware in this build |
| --- | --- |
| Motion | Doron300 delta printer |
| Mainboard | FYSETC Spider v3.0 H7 with STM32H723, connected to the host over USB. [Spider v3.0 H7 pinout diagram](docs/electronics/spider-v3-h7--gpio-and-pin-assignments.png) |
| Toolboard | EBB42 with STM32G0B1, connected to the host over USB. [EBB42 pinout diagram](docs/electronics/ebb42-pinout.png) |
| Host and display | 7-inch KlipperScreen unit with integrated Allwinner R818 ARM64 Linux host, a board marked `TFT_V0.4` and 14.6 GiB of onboard Samsung eMMC. [480 × 800 portrait configuration](docs/electronics/klipperscreen-portrait.md). The exact retail model remains unconfirmed. |
| Part cooling | CPAP blower setup |
| Chamber heating | Two PTC heaters with dedicated fans |
| Lower compartment | Separate ESPHome controller for temperature monitoring and fan control |
| A–B lighting | EBB42 PD3 configured for a 50-pixel, 5 V strip named `ab_saeule` in Kalico. |
| C-column lighting | Spider H7 PD3 configured for a 50-pixel GRB NeoPixel strip named `c_saeule` in Kalico. |

## September 2026 · Updating the host

Before changing the software, I saved a full image of the eMMC user area, both eMMC boot areas and a separate copy of the printer configuration. The images passed integrity and size checks. A physical restore to this display board is still untested.

The Moonraker update exposed two constraints of the integrated host. Compiling a Python dependency exhausted the available memory of roughly 465 MiB. The installed version already met Moonraker's requirement, so the update could proceed once the missing dependencies were installed from wheels. The older KlipperScreen build then failed to authenticate with Moonraker. Updating KlipperScreen restored its connection and file-list access, and the display was checked at the printer.

On September 18, the Kalico host moved to `v2026.09.00-5-g84a41057`. Both USB-connected MCUs stayed on `v0.12.0-752-g3b98cf51`, with the Spider H7 running at 400 MHz and the EBB42 at 64 MHz. After a controlled restart, the host reached `ready` with both boards connected. That check covered startup and MCU communication with the printer idle. A candidate Spider H7 image built from the newer source used 520 MHz and remained unflashed.

## December 2026 · Lower-compartment cooling and C-column lighting

The [Doron300 Lower ESPHome sidekick](esphome/README.md) monitors the lower electronics compartment and controls the UHP-350 fan. Its configuration and a secrets template are included.

The lower ESPHome controller now ramps the fan during normal operation. It can rise by up to seven of its 20 steps per second and fall by up to four. The controller still calls for full cooling immediately if the temperature is high or sensor readings are missing. The OTA update succeeded and Home Assistant showed fresh measurements and active automatic control. The effect on noise remains untested.

The ESPHome API also experienced intermittent disconnects. It was reachable again during later checks, and the cause remains open.

Kalico loads two 50-pixel NeoPixel strips with the LEDs initially off. The C-column strip (`c_saeule`) uses PD3 on the Spider H7. The 5 V A–B strip (`ab_saeule`) uses PD3 on the EBB42. Both strip configurations loaded after a host reboot. The RGB channel order still needs a physical test on each strip.
