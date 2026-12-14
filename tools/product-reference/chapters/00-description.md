## **Description**

The DevLab I2C/Raw Joystick Module (MPN **UE0184**) combines a JS16 joystick with a push switch. The two axis voltages indicate displacement from center. A separate digital line reports the switch state.

### **Applications**

- Two-axis cursor control
- Menu navigation with push selection
- Manual position input

### **DevLab Format Compatibility**

Both Qwiic connectors share one I2C bus. J3 carries the two analog channels and the switch signal. J2 provides their ground reference and access to the bus.

### **Hardware Features**

- PY32F003L24D6TR interface controller
- Independent VRX and VRY outputs
- Switch input with a 10 kΩ pull-up and 100 nF capacitor
- Two 2.54 mm headers for direct access
