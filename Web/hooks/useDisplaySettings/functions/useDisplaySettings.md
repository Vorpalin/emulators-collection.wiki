# Function: useDisplaySettings()

> **useDisplaySettings**(`system`): `object`

Defined in: [hooks/useDisplaySettings.ts:27](https://github.com/Vorpalin/emulators-collection/blob/9be33c06d8a08fa7e5a62a2c0fea1fa3dc3ce919/web/src/hooks/useDisplaySettings.ts#L27)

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
