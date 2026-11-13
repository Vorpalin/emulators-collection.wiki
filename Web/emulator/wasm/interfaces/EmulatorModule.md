# Interface: EmulatorModule

Defined in: [emulator/wasm.ts:138](https://github.com/Vorpalin/emulators-collection/blob/51c5b9dfac3aff23388ceb32a29a387668128b7b/web/src/emulator/wasm.ts#L138)

Interface representing the WebAssembly module for the emulator, providing access to the Emulator class and memory buffers for audio and video data.
This interface defines the structure of the WebAssembly module, allowing for the creation of emulator instances and access to the underlying memory used for audio and video processing.
 EmulatorModule

## Properties

### Emulator

> **Emulator**: () => [`EmulatorInstance`](EmulatorInstance.md)

Defined in: [emulator/wasm.ts:144](https://github.com/Vorpalin/emulators-collection/blob/51c5b9dfac3aff23388ceb32a29a387668128b7b/web/src/emulator/wasm.ts#L144)

The constructor for creating new instances of the emulator.

#### Returns

[`EmulatorInstance`](EmulatorInstance.md)

***

### HEAPF32

> **HEAPF32**: `Float32Array`

Defined in: [emulator/wasm.ts:156](https://github.com/Vorpalin/emulators-collection/blob/51c5b9dfac3aff23388ceb32a29a387668128b7b/web/src/emulator/wasm.ts#L156)

A Float32Array representing the WebAssembly memory buffer for 32-bit floating-point data, used for audio and other data.

***

### HEAPU8

> **HEAPU8**: `Uint8Array`

Defined in: [emulator/wasm.ts:150](https://github.com/Vorpalin/emulators-collection/blob/51c5b9dfac3aff23388ceb32a29a387668128b7b/web/src/emulator/wasm.ts#L150)

A Uint8Array representing the WebAssembly memory buffer for unsigned 8-bit integer data, used for video and other data.
