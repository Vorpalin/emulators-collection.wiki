# Interface: EmulatorModule

Defined in: [emulator/wasm.ts:114](https://github.com/Vorpalin/emulators-collection/blob/5f270d9d66ee510d7d388fd6a355fc8c6fbee073/web/src/emulator/wasm.ts#L114)

Interface representing the WebAssembly module for the emulator, providing access to the Emulator class and memory buffers for audio and video data.
This interface defines the structure of the WebAssembly module, allowing for the creation of emulator instances and access to the underlying memory used for audio and video processing.
 EmulatorModule

## Properties

### Emulator

> **Emulator**: () => [`EmulatorInstance`](EmulatorInstance.md)

Defined in: [emulator/wasm.ts:120](https://github.com/Vorpalin/emulators-collection/blob/5f270d9d66ee510d7d388fd6a355fc8c6fbee073/web/src/emulator/wasm.ts#L120)

The constructor for creating new instances of the emulator.

#### Returns

[`EmulatorInstance`](EmulatorInstance.md)

***

### HEAPF32

> **HEAPF32**: `Float32Array`

Defined in: [emulator/wasm.ts:132](https://github.com/Vorpalin/emulators-collection/blob/5f270d9d66ee510d7d388fd6a355fc8c6fbee073/web/src/emulator/wasm.ts#L132)

A Float32Array representing the WebAssembly memory buffer for 32-bit floating-point data, used for audio and other data.

***

### HEAPU8

> **HEAPU8**: `Uint8Array`

Defined in: [emulator/wasm.ts:126](https://github.com/Vorpalin/emulators-collection/blob/5f270d9d66ee510d7d388fd6a355fc8c6fbee073/web/src/emulator/wasm.ts#L126)

A Uint8Array representing the WebAssembly memory buffer for unsigned 8-bit integer data, used for video and other data.
