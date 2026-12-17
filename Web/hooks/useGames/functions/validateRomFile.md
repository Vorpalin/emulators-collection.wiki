# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:23](https://github.com/Vorpalin/emulators-collection/blob/231b24f84ddfcf89e2fb84e859481f8ac896284d/web/src/hooks/useGames.ts#L23)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`

A message in the current interface language if the file is invalid, otherwise null.
