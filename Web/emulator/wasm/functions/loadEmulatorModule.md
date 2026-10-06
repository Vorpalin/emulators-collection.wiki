# Function: loadEmulatorModule()

> **loadEmulatorModule**(): `Promise`\<[`EmulatorModule`](../interfaces/EmulatorModule.md)\>

Defined in: [emulator/wasm.ts:143](https://github.com/Vorpalin/emulators-collection/blob/32b0b8b29df28c4a92872c79fa1e68df2c6eb655/web/src/emulator/wasm.ts#L143)

Loads the WebAssembly module for the emulator, returning a promise that resolves to the EmulatorModule interface.
If the module has already been loaded, the existing promise is returned; otherwise, a new import is initiated.
This function ensures that the WebAssembly module is loaded and ready for use, providing access to the Emulator class and memory buffers for audio and video data.

## Returns

`Promise`\<[`EmulatorModule`](../interfaces/EmulatorModule.md)\>

A promise that resolves to the EmulatorModule interface, allowing for the creation of emulator instances and access to memory buffers.
