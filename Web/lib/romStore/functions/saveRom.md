# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:18](https://github.com/Vorpalin/emulators-collection/blob/03dd7dfcde6b9c92d01ded7cdb946ce1ab3d9cc2/web/src/lib/romStore.ts#L18)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
