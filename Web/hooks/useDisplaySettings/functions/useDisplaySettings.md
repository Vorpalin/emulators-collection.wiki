# Function: useDisplaySettings()

> **useDisplaySettings**(`system`): `object`

Defined in: [hooks/useDisplaySettings.ts:27](https://github.com/Vorpalin/emulators-collection/blob/9ab339e9358783422f5e2a20639025ad19e181b6/web/src/hooks/useDisplaySettings.ts#L27)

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
