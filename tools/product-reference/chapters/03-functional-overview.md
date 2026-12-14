## **3 Functional Overview**

### **3.1 Functional Block Diagram**

Conceptual path for review

`Host ↔ I2C ↔ Joystick Module`

| Block | Reference | Function |
|---|---|---|
| Host | External | Exchange I2C messages |
| Module | UE0184 | Read joystick movement through I2C or the raw interface. |

### **3.2 Operating Modes**

Compare raw signals with I2C data for the same stick position. Verify whether both paths can operate simultaneously.

### **3.3 Joystick Module Behavior**

Verify axis order, polarity, center, endpoints, resolution and any switch input.

### **3.4 I2C Communication Model and DDP Identity**

Record the default address, clock rate and timing. Check whether the installed firmware reports a DDP identity.

### **3.5 DDP Functions**

Command selectors and response formats are pending firmware review.

### **3.6 Indicators**

Check the BOM for indicators and document their control signals separately from the module function.

### **3.7 Signal Integration**

Trace the signal path on the matching board revision.

| Evidence | Check |
|---|---|
| Schematic | Identify signal direction and any solder links. |
| Assembly | Compare physical behavior with the I2C transaction log. |

If the observations disagree, verify routing and firmware revision.

### **3.8 Host Application Behavior**

Measure center variation before choosing a dead zone. Treat missing data separately from a centered stick.

| Condition | Host response |
|---|---|
| Valid transfer | Record the timestamp and decoded result. |
| Timeout or malformed reply | Flag the result as unknown and preserve the failed transaction. |

For intermittent errors, compare bus timing with the firmware requirements.

### **3.9 Bench Verification**

This proposed test requires verified electrical limits, wiring and firmware.

| Step | Evidence |
|---|---|
| 1 | Record the assembly revision, host configuration and firmware identity. |
| 2 | Record center, each extreme and return to center on both interfaces. Compare direction and normalized travel for each axis. |
| 3 | Repeat the sequence and log any difference from the expected behavior. |

If results differ, isolate the first unexpected transition and inspect the corresponding transaction.

#### **3.9.1 Support Capture and Handoff**

Attach the setup photo, firmware version, bus trace and expected and observed results for each step.
