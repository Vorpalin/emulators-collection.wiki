# Interface: EmulatorModule

Defined in: [emulator/wasm.ts:140](https://github.com/Vorpalin/emulators-collection/blob/10ebdf3b32f2aab04642a30d5215eea42e050b16/web/src/emulator/wasm.ts#L140)

Interface representing the WebAssembly module for the emulator, providing access to the Emulator class and memory buffers for audio and video data.
This interface defines the structure of the WebAssembly module, allowing for the creation of emulator instances and access to the underlying memory used for audio and video processing.
 EmulatorModule

## Properties

### Emulator

> **Emulator**: new () => [`EmulatorInstance`](EmulatorInstance.md)

Defined in: [emulator/wasm.ts:146](https://github.com/Vorpalin/emulators-collection/blob/10ebdf3b32f2aab04642a30d5215eea42e050b16/web/src/emulator/wasm.ts#L146)

The constructor for creating new instances of the emulator.

#### Returns

[`EmulatorInstance`](EmulatorInstance.md)

***

### HEAPF32

> **HEAPF32**: `Float32Array`

Defined in: [emulator/wasm.ts:158](https://github.com/Vorpalin/emulators-collection/blob/10ebdf3b32f2aab04642a30d5215eea42e050b16/web/src/emulator/wasm.ts#L158)

A Float32Array representing the WebAssembly memory buffer for 32-bit floating-point data, used for audio and other data.

***

### HEAPU8

> **HEAPU8**: `Uint8Array`

Defined in: [emulator/wasm.ts:152](https://github.com/Vorpalin/emulators-collection/blob/10ebdf3b32f2aab04642a30d5215eea42e050b16/web/src/emulator/wasm.ts#L152)

A Uint8Array representing the WebAssembly memory buffer for unsigned 8-bit integer data, used for video and other data.
