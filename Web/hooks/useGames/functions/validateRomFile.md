# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:22](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/hooks/useGames.ts#L22)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`

A message in the current interface language if the file is invalid, otherwise null.
