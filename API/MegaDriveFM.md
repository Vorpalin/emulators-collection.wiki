# `MegaDriveFM`

**Type:** class

FM sound chip ([YM2612](#ym2612)) as seen by the buses.

## Functions

### `~MegaDriveFM()=default`

**Source:** `src/emulators/bus/megadrive_bus/MegaDriveBus.hh`

### `write(int port, uint8_t value)=0`

**Return type:** `void`

Write to port 0-3 (address/data of the two register banks).

**Source:** `src/emulators/bus/megadrive_bus/MegaDriveBus.hh`

### `read(int port)=0`

**Return type:** `uint8_t`

Read of port 0-3 (the status register on every port).

**Source:** `src/emulators/bus/megadrive_bus/MegaDriveBus.hh`

---

*Automatically generated from Doxygen XML.*
