# Function: loadEmulatorModule()

> **loadEmulatorModule**(): `Promise`\<[`EmulatorModule`](../interfaces/EmulatorModule.md)\>

Defined in: [emulator/wasm.ts:167](https://github.com/Vorpalin/emulators-collection/blob/3fbf22b9da06d947051a296ca9d9469b5276ee3e/web/src/emulator/wasm.ts#L167)

Loads the WebAssembly module for the emulator, returning a promise that resolves to the EmulatorModule interface.
If the module has already been loaded, the existing promise is returned; otherwise, a new import is initiated.
This function ensures that the WebAssembly module is loaded and ready for use, providing access to the Emulator class and memory buffers for audio and video data.

## Returns

`Promise`\<[`EmulatorModule`](../interfaces/EmulatorModule.md)\>

A promise that resolves to the EmulatorModule interface, allowing for the creation of emulator instances and access to memory buffers.
