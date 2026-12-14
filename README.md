# DevLab I2C/Raw Joystick Module

The **DevLab I2C/Raw Joystick Module** (UE0184) tracks movement on two axes and detects a press on the stick.

<div align="center">
  <img src="hardware/resources/unit_top_v_1_1_0_ue0184_i2c_raw_joystick_module_3d.png" width="450px" alt="DevLab I2C/Raw Joystick Module top view">
  <p><em>DevLab I2C/Raw Joystick Module</em></p>
</div>

<div align="center">

### Quick Setup

[<img src="https://img.shields.io/badge/Product%20Wiki-blue?style=for-the-badge" alt="Product Wiki">](hardware/README.md)
[<img src="https://img.shields.io/badge/Datasheet-green?style=for-the-badge" alt="Datasheet">](docs/hardware/unit_product_reference_draft_ue0184_i2c_raw_joystick_module.pdf)
[<img src="https://img.shields.io/badge/Buy%20Now-orange?style=for-the-badge" alt="Buy Now">](https://uelectronics.com/)
[<img src="https://img.shields.io/badge/Getting%20Started-purple?style=for-the-badge" alt="Getting Started">](software/)

</div>

## Overview

| Feature | Description |
|---|---|
| Product | DevLab I2C/Raw Joystick Module |
| MPN | UE0184 |
| Main component | JS16 (JOY2) |
| Controller | PY32F003L24D6TR |
| Interface | I2C (J1, J5) |
| Function | Two axes and a push switch |
| Signals | J3 · `VRX`, `VRY`, `SW` |
| Factory I2C Address | Pending firmware verification |
| DDP Device ID | Pending firmware verification |
| Documentation | Draft · Wiring, electrical limits and firmware commands require verification. |

The joystick produces two analog signals, `VRX` and `VRY`, and a switch signal, `SW`. A host can use the raw signals or the onboard I2C controller.

See the [functional overview](tools/product-reference/chapters/03-functional-overview.md) and [Product Reference source](tools/product-reference/README.md).

## Applications

- Two-axis cursor movement.
- Menu navigation with push selection.
- Joystick calibration and dead-zone testing.

## 📝 License

All hardware and documentation in this project are licensed under the **MIT License**.
See the [repository license](LICENSE) for details.
