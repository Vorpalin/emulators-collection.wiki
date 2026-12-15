# Function: loadBattery()

> **loadBattery**(`gameId`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\> \| `null`\>

Defined in: [lib/batteryStore.ts:49](https://github.com/Vorpalin/emulators-collection/blob/61b7f1aff7cc0b903e9d587693d8b5692bfe52ab/web/src/lib/batteryStore.ts#L49)

Reads the stored in-game save of a game.

## Parameters

### gameId

`string`

The game id.

## Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\> \| `null`\>

The saved bytes, or null if the game has no stored save.
