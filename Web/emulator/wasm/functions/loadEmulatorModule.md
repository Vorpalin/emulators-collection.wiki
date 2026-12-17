# Function: loadEmulatorModule()

> **loadEmulatorModule**(): `Promise`\<[`EmulatorModule`](../interfaces/EmulatorModule.md)\>

Defined in: [emulator/wasm.ts:169](https://github.com/Vorpalin/emulators-collection/blob/f9815e6866c4086f38ebbd10442aeac2762eb0be/web/src/emulator/wasm.ts#L169)

Loads the WebAssembly module for the emulator, returning a promise that resolves to the EmulatorModule interface.
If the module has already been loaded, the existing promise is returned; otherwise, a new import is initiated.
This function ensures that the WebAssembly module is loaded and ready for use, providing access to the Emulator class and memory buffers for audio and video data.

## Returns

`Promise`\<[`EmulatorModule`](../interfaces/EmulatorModule.md)\>

A promise that resolves to the EmulatorModule interface, allowing for the creation of emulator instances and access to memory buffers.
