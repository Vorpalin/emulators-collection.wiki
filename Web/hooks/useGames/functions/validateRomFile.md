# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:23](https://github.com/Vorpalin/emulators-collection/blob/081a4df9d0be6dcc0a8d6532416a53b088be2b30/web/src/hooks/useGames.ts#L23)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`

A message in the current interface language if the file is invalid, otherwise null.
