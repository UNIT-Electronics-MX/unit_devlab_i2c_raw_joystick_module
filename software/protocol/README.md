# UE0184 I2C Protocol Checklist

No firmware profile has been verified for this draft.

1. Record the firmware version, factory 7-bit address, bus rate and transaction timing.
2. Check DDP support, device ID and capability flags against the firmware.
3. Document each supported command with its selector, payload, byte order, response length and error cases.
4. Confirm axis order, polarity, center, endpoints, resolution and any switch input.
5. Include a successful transaction and a failure trace from the same board revision.
