# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:23](https://github.com/Vorpalin/emulators-collection/blob/2b2c1bc7880ffe215a4d0c3f848e4b414d0581e4/web/src/hooks/useGames.ts#L23)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`

A message in the current interface language if the file is invalid, otherwise null.
