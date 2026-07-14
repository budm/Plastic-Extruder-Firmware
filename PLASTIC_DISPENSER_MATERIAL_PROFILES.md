# Plastic Dispenser Material Profiles

The dedicated dispenser main menu now includes **Material profile**.

Default profiles:

- PLA: 215 C
- PETG: 240 C
- ABS: 250 C
- ASA: 255 C

Selecting a profile sets the hotend target immediately. Continuous and timed extrusion both wait for, and operate at, the selected profile temperature. The timed readiness screen displays the selected material and temperature.

Profile temperatures are defined in `Firmware/variants/MK3.h`:

```cpp
#define DISPENSER_PLA_TEMP 215
#define DISPENSER_PETG_TEMP 240
#define DISPENSER_ABS_TEMP 250
#define DISPENSER_ASA_TEMP 255
```

These are starting points only. Confirm suitable values for the exact polymer grade, nozzle, heater, thermistor, flow rate, and machine construction. Thermal runaway, minimum-temperature, and maximum-temperature protections remain enabled.
