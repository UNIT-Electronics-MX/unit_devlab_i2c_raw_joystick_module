## **3 Functional Overview**

### **3.1 Functional Block Diagram**

`JS16 → VRX, VRY, SW → J3 and IC1`

| Block | Reference | Function |
| --- | --- | --- |
| Joystick | JOY2 | The JS16 produces VRX, VRY and SW. |
| Axes | J3 pins 2 and 3 | VRX reaches PA1 and VRY reaches PA2. |
| Switch | R3, C4 | The pull-up and capacitor condition SW at PA0. |
| Controller | IC1 | The PY32F003 receives both axes and the switch. |

### **3.2 Axis Position and Switch State**

Each axis has its own center voltage and travel limits. The host measures the resting spread on each axis and applies a dead zone around that center. Separate scaling above and below center compensates for unequal travel.

### **3.3 I2C Interface**

J1 and J5 provide parallel access to the same controller. The installed firmware determines the device address, command set and timing.

### **3.4 Indicators**

Red D1 indicates VSYS. PB5 drives the orange status LED through R2.
