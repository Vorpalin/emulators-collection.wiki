# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:18](https://github.com/Vorpalin/emulators-collection/blob/61b7f1aff7cc0b903e9d587693d8b5692bfe52ab/web/src/lib/romStore.ts#L18)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
