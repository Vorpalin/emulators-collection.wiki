# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:57](https://github.com/Vorpalin/emulators-collection/blob/eaf0bff3e2f98d7af2fe2179ad923646c01bc14d/web/src/lib/romStore.ts#L57)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
