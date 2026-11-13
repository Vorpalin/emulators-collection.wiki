# Function: detectSystem()

> **detectSystem**(`filename`): [`SystemId`](../type-aliases/SystemId.md) \| `null`

Defined in: [emulator/systems.ts:162](https://github.com/Vorpalin/emulators-collection/blob/51c5b9dfac3aff23388ceb32a29a387668128b7b/web/src/emulator/systems.ts#L162)

Detects the system type based on the provided filename by checking its extension against the known extensions for each system.
If a matching system is found, its SystemId is returned; otherwise, null is returned.

## Parameters

### filename

`string`

The name of the file (including its extension) to be checked against the known system extensions.

## Returns

[`SystemId`](../type-aliases/SystemId.md) \| `null`

The SystemId of the detected system if a match is found; otherwise, null.
