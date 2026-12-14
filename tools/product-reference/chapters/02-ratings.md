## **2 Ratings**

### **2.1 Electrical Interface**

The I2C connectors share a supply line (VSYS) and a common ground. The controller uses SDA for bidirectional data and SCL for the bus clock. Host input limits must accommodate the bus pull-up voltage.

### **2.2 Component Values**

| Reference | Value | Function |
| --- | --- | --- |
| R3, C4 | 10 kΩ and 100 nF | Nominal switch RC time constant of 1 ms |
| R4, R5 | 10 kΩ each | Bus pull-ups to VSYS |
| R6 | 10 kΩ | Reset pull-up |

These values describe individual circuit elements. The operating limits of the assembled board govern supply and interface selection.
