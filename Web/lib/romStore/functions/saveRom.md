# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:25](https://github.com/Vorpalin/emulators-collection/blob/03cbf9288f024c25240671373bffea1565b9228f/web/src/lib/romStore.ts#L25)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
