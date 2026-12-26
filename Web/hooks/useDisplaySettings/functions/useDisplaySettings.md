# Function: useDisplaySettings()

> **useDisplaySettings**(`system`): `object`

Defined in: [hooks/useDisplaySettings.ts:27](https://github.com/Vorpalin/emulators-collection/blob/457529e28c8b2d52cdafeabe588c551270761041/web/src/hooks/useDisplaySettings.ts#L27)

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
