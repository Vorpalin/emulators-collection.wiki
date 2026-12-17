# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:18](https://github.com/Vorpalin/emulators-collection/blob/de16a24d34dc115d4164f6d99926c67f40a9fd1b/web/src/lib/romStore.ts#L18)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
