# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:18](https://github.com/Vorpalin/emulators-collection/blob/28c483811cce7e20c9942ee65383d9105e678df5/web/src/lib/romStore.ts#L18)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
