# Function: useDisplaySettings()

> **useDisplaySettings**(`system`): `object`

Defined in: [hooks/useDisplaySettings.ts:27](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/hooks/useDisplaySettings.ts#L27)

Keeps per-system display preferences in local storage.

## Parameters

### system

[`SystemId`](../../../emulator/systems/type-aliases/SystemId.md) \| `undefined`

## Returns

`object`

### display

> **display**: [`DisplaySettings`](../interfaces/DisplaySettings.md)

### setDisplay

> **setDisplay**: `Dispatch`\<`SetStateAction`\<[`DisplaySettings`](../interfaces/DisplaySettings.md)\>\>
