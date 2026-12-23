# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:25](https://github.com/Vorpalin/emulators-collection/blob/80795090903dcf1bdcc6ff3110d0ac4979455b44/web/src/lib/romStore.ts#L25)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
