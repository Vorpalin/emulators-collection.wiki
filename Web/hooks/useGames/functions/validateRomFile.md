# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:20](https://github.com/Vorpalin/emulators-collection/blob/b17cb3e19153f0a01ce8d6aec0d3da98ead164f4/web/src/hooks/useGames.ts#L20)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`
