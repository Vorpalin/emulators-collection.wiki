# Function: validateRomFile()

> **validateRomFile**(`file`): `string` \| `null`

Defined in: [hooks/useGames.ts:20](https://github.com/Vorpalin/emulators-collection/blob/7737e5989aa3e97d09bf36321441e734568b040e/web/src/hooks/useGames.ts#L20)

Validates that an imported ROM contains data. Its maximum size is determined
by the browser's available IndexedDB quota rather than a fixed app limit.

## Parameters

### file

`File`

## Returns

`string` \| `null`
