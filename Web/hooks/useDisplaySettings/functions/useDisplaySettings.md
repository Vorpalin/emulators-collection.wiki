# Function: useDisplaySettings()

> **useDisplaySettings**(`system`): `object`

Defined in: [hooks/useDisplaySettings.ts:27](https://github.com/Vorpalin/emulators-collection/blob/7b28141603ceb176761dea1a6388c16167f3742c/web/src/hooks/useDisplaySettings.ts#L27)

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
