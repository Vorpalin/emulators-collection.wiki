# Function: saveRom()

> **saveRom**(`gameId`, `file`): `Promise`\<`void`\>

Defined in: [lib/romStore.ts:25](https://github.com/Vorpalin/emulators-collection/blob/457529e28c8b2d52cdafeabe588c551270761041/web/src/lib/romStore.ts#L25)

Stores a ROM in this browser. The browser controls the available quota; there
is deliberately no application-level ROM size limit.

## Parameters

### gameId

`string`

### file

`File`

## Returns

`Promise`\<`void`\>
