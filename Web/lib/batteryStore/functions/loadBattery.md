# Function: loadBattery()

> **loadBattery**(`gameId`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\> \| `null`\>

Defined in: [lib/batteryStore.ts:49](https://github.com/Vorpalin/emulators-collection/blob/457529e28c8b2d52cdafeabe588c551270761041/web/src/lib/batteryStore.ts#L49)

Reads the stored in-game save of a game.

## Parameters

### gameId

`string`

The game id.

## Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\> \| `null`\>

The saved bytes, or null if the game has no stored save.
