# Plastic Dispenser Firmware Fork

This fork targets an Einsy RAMBo with its original TMC2130 extruder driver, one extruder heater, one hotend thermistor, and the stock LCD/encoder.

## Hardware intentionally absent

- X, Y, and Z motors
- Heated bed and bed thermistor
- Hotend and print fans, including tachometer inputs
- Filament sensor
- SD-card workflow in the LCD interface
- Power-panic workflow

## Operator workflow

1. Open the main menu.
2. Select **Start extrusion**.
3. The hotend heats to `DISPENSER_TARGET_TEMP` (default 220 C).
4. Once the hotend is safely above the cold-extrusion threshold and near target, the extruder runs continuously.
5. Press the encoder to stop. Stopping disables the extruder and turns the heater target off.

The running screen displays actual/target temperature, configured extrusion speed, and the stop instruction.

## Configuration

Edit these values in `Firmware/variants/MK3.h`:

```cpp
#define DISPENSER_TARGET_TEMP 220
#define DISPENSER_FEEDRATE_MM_S 2.0f
#define DISPENSER_QUEUE_CHUNK_MM 4.0f
```

`DISPENSER_QUEUE_CHUNK_MM` is deliberately small so the stop command does not leave a large queued extrusion move.

## Safety retained

- Hotend PID control
- Hotend thermistor monitoring
- Minimum and maximum temperature faults
- Cold-extrusion prevention
- Existing Prusa thermal safety/error handling

## Important limitations of this first working fork

The legacy X/Y/Z planner structures and TMC initialization remain compiled, but the dedicated LCD interface never commands those axes. This minimizes risk for the first hardware test. A later cleanup can physically remove those modules after functional validation.

SD support remains compiled internally because this firmware version has source dependencies on it, but no SD-print option is exposed by the dedicated main menu.

## Build target

Build the `MK3` variant using the repository's CMake process. This source package has not been hardware-validated. Bench-test with the heater disconnected first, then verify the thermistor reading and emergency stop behavior before energizing the heater.

## Timed extrusion workflow

The main menu now offers both `Continuous extrude` and `Timed extrude`.

Timed extrusion workflow:

1. Rotate the encoder to select 1–120 seconds.
2. Click the encoder to continue.
3. On `READY TO EXTRUDE?`, rotate between `No` and `Yes`.
4. Click `Yes` to heat and run.
5. Timing begins only after the nozzle reaches the safe extrusion temperature.
6. Click at any point to stop immediately.

The maximum duration is controlled by `DISPENSER_MAX_TIME_SECONDS` in
`Firmware/variants/MK3.h`. The extrusion queue chunk was reduced to 0.5 mm and
only one motion block is queued at a time, improving stop responsiveness and
timed-dose accuracy.
