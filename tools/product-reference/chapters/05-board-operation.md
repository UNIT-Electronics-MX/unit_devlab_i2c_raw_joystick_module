## **5 Board Operation**

### **5.1 Axis Position and Switch State**

| Condition | Response |
| --- | --- |
| Stick at rest | The two center values establish independent zero points. |
| Horizontal and vertical travel | The larger voltage change identifies the moving axis and its direction. |
| Push and release | SW changes state independently of the axis voltages. |

### **5.2 Application Behavior**

The host applies the dead zone before scaling motion. A failed acquisition leaves the last valid position marked as stale.
