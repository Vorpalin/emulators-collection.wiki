# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:23](https://github.com/Vorpalin/emulators-collection/blob/a2f425d87277f2b1cdd44fd68d67789ac08dd899/web/src/hooks/useGames.ts#L23)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`

A message in the current interface language if the file is invalid, otherwise null.
