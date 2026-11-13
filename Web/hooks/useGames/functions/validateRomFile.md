# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:20](https://github.com/Vorpalin/emulators-collection/blob/51c5b9dfac3aff23388ceb32a29a387668128b7b/web/src/hooks/useGames.ts#L20)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`
