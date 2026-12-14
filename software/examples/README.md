# DevLab I2C/Raw Joystick Module Examples

## Available Examples

| Example | Host | Output |
|---|---|---|
| [I2C scanner](i2c/cpp_examples/i2c_scanner/i2c_scanner.ino) | Arduino with `DevLab_I2C_Orchestrator` | Acknowledged 7-bit addresses |

## Running the Examples

Check SDA, SCL and the bus rate in the sketch. Open Serial Monitor at 115200 baud. An acknowledgement alone cannot identify the module.

A module-specific example is pending. Once the firmware is verified, use this test with UE0184.

Record center, each extreme and return to center on both interfaces. Compare direction and normalized travel for each axis.
