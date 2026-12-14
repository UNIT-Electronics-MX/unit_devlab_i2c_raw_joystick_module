# DevLab I2C/Raw Joystick Module Hardware

The **DevLab I2C/Raw Joystick Module** (UE0184) tracks movement on two axes and detects a press on the stick.

## Key Technical Specifications

| Item | UE0184 |
|---|---|
| Main component | JS16 (JOY2) |
| Controller | PY32F003L24D6TR |
| Interface | I2C (J1, J5) |
| Function | Two axes and a push switch |
| Signals | J3 · `VRX`, `VRY`, `SW` |
| Factory I2C Address | Pending firmware verification |
| DDP Device ID | Pending firmware verification |
| Documentation | Draft · Wiring, electrical limits and firmware commands require verification. |

## Hardware Architecture

The joystick produces two analog signals, `VRX` and `VRY`, and a switch signal, `SW`. A host can use the raw signals or the onboard I2C controller.

Confirm axis order, polarity, center, endpoints, resolution and any switch input.

### Power and Signal Levels

The schematic identifies VSYS in the power circuit. Verify the supply range, pull-up voltage and host logic levels against the assembled revision before connecting the board.

[UE0184 schematic (PDF)](unit_sch_v_1_0_0_ue0184_i2c_joystick_module.pdf)

## Pinout

| Connection | Function |
|---|---|
| J1, J5 | I2C data (`SDA`) and clock (`SCL`) |
| J3 · `VRX`, `VRY`, `SW` | Horizontal axis, vertical axis and push switch |

Check pin 1 and connector orientation against the schematic and board markings. English and Spanish pinout drawings are pending.

## Board Views and Topology

| Top | Bottom |
|---|---|
| ![UE0184 top view](resources/unit_top_v_1_1_0_ue0184_i2c_raw_joystick_module_3d.png) | ![UE0184 bottom view](resources/unit_btm_v_1_1_0_ue0184_i2c_raw_joystick_module_3d.png) |

Schematic file version 1.0.0. Board view version 1.1.0. Confirm that the views match the schematic before using them for assembly.

## Dimensions and CAD

The dimensioned drawing and CAD files are pending. Verify shaft height, panel opening and full travel envelope.

## References

- [Product Reference source](https://github.com/UNIT-Electronics-MX/unit_devlab_i2c_raw_joystick_module/blob/main/tools/product-reference/README.md)
- [Connectors and pinouts](https://github.com/UNIT-Electronics-MX/unit_devlab_i2c_raw_joystick_module/blob/main/tools/product-reference/chapters/04-connectors-pinouts.md)
- [Mounting and integration clearances](https://github.com/UNIT-Electronics-MX/unit_devlab_i2c_raw_joystick_module/blob/main/tools/product-reference/chapters/06-mechanical.md)
- [Software setup](https://github.com/UNIT-Electronics-MX/unit_devlab_i2c_raw_joystick_module/blob/main/software/README.md)
