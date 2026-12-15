# Function: detectSystem()

> **detectSystem**(`filename`): [`SystemId`](../type-aliases/SystemId.md) \| `null`

Defined in: [emulator/systems.ts:249](https://github.com/Vorpalin/emulators-collection/blob/a2f425d87277f2b1cdd44fd68d67789ac08dd899/web/src/emulator/systems.ts#L249)

Detects the system type based on the provided filename by checking its extension against the known extensions for each system.
If a matching system is found, its SystemId is returned; otherwise, null is returned.

## Parameters

### filename

`string`

The name of the file (including its extension) to be checked against the known system extensions.

## Returns

[`SystemId`](../type-aliases/SystemId.md) \| `null`

The SystemId of the detected system if a match is found; otherwise, null.
