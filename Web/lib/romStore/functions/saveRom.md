# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:18](https://github.com/Vorpalin/emulators-collection/blob/081a4df9d0be6dcc0a8d6532416a53b088be2b30/web/src/lib/romStore.ts#L18)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
