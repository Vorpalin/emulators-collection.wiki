# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:25](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/lib/romStore.ts#L25)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
