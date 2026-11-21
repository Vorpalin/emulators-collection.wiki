# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:22](https://github.com/Vorpalin/emulators-collection/blob/38a4cf1c24db3bab32f83be09c135941c3a1b175/web/src/hooks/useGames.ts#L22)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`

A message in the current interface language if the file is invalid, otherwise null.
