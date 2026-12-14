# Doron300 Kalico configuration

These files document the configuration used on this build. The snapshot follows the active includes in `printer.cfg` and covers the motion system, EBB42 toolboard and CPAP blower.

- `printer.cfg` contains the main printer configuration and macros.
- `stepper.cfg` contains the motion and driver settings.
- `ebb42.cfg` contains the EBB42 configuration.
- `cpap.cfg` contains the CPAP blower configuration.

The source is the [December 9, 2026 Klipper Backup revision](https://github.com/huskyte/Doron300/tree/a309e0a59c839ec25038420e9e457fa2f8cb2da1/printer_data/config). MCU identifiers are placeholders. The macros reference this printer's saved calibration and offsets through `~/savedVariables.cfg`. Treat these files as build references and verify the hardware mapping and calibration on your own machine before use.
