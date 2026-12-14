# DevLab I2C/Raw Joystick Module Software

## I2C Bring-Up

1. Check the [pinout](../hardware/README.md#pinout), supply and logic levels for the assembled revision.
2. Set the host bus and pins in the [Arduino scanner](examples/i2c/cpp_examples/i2c_scanner/i2c_scanner.ino). The sketch uses `DevLab_I2C_Orchestrator` and defaults to 100 kHz.
3. Scan with only UE0184 connected. Record the responding address and firmware build in the [protocol notes](protocol/README.md).

## Module Operation

Measure center variation before choosing a dead zone. Treat missing data separately from a centered stick.

Record center, each extreme and return to center on both interfaces. Compare direction and normalized travel for each axis.

## Troubleshooting

| Symptom | Check |
|---|---|
| No response | Confirm the bus, host pin assignment, common ground and board revision. |
| Address responds but commands fail | Verify the firmware profile and transaction format before sending module commands. |
