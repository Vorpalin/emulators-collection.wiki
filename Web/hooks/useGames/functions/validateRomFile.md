# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:20](https://github.com/Vorpalin/emulators-collection/blob/eaf0bff3e2f98d7af2fe2179ad923646c01bc14d/web/src/hooks/useGames.ts#L20)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`
