# Function: detectSystem()

> **detectSystem**(`filename`): [`SystemId`](../type-aliases/SystemId.md) \| `null`

Defined in: [emulator/systems.ts:213](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/systems.ts#L213)

Detects the system type based on the provided filename by checking its extension against the known extensions for each system.
If a matching system is found, its SystemId is returned; otherwise, null is returned.

## Parameters

### filename

`string`

The name of the file (including its extension) to be checked against the known system extensions.

## Returns

[`SystemId`](../type-aliases/SystemId.md) \| `null`

The SystemId of the detected system if a match is found; otherwise, null.
