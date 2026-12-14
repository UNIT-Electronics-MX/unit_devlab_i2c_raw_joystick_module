## **4 Connectors and Pinouts**

### **4.1 Connector Assignments**

| Connector | Pin assignment | Function |
| --- | --- | --- |
| J1 and J5 | 1 GND, 2 VSYS, 3 SDA, 4 SCL | Shared I2C bus |
| J2 | 1 GND, 2 RST, 3 SDA, 4 SCL | Ground, reset and bus access |
| J3 | 1 VSYS, 2 VRX, 3 VRY, 4 SW | Supply, axes and switch |

Pin numbers correspond to circuit revision 1.0.0. The connector orientation on the assembly determines the physical position of pin 1.

### **4.2 Signal Compatibility**

Two high-impedance ADC inputs sample VRX and VRY relative to GND. A digital input monitors SW. Both axes share the joystick supply reference.
