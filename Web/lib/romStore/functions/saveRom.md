# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:25](https://github.com/Vorpalin/emulators-collection/blob/0b52ff717dd9fc563c30d889a6f35d36e93ec372/web/src/lib/romStore.ts#L25)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
