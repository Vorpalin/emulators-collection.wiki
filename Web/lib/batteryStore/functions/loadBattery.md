# Function: loadBattery()

> **loadBattery**(`gameId`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\> \| `null`\>

Defined in: [lib/batteryStore.ts:49](https://github.com/Vorpalin/emulators-collection/blob/b17cb3e19153f0a01ce8d6aec0d3da98ead164f4/web/src/lib/batteryStore.ts#L49)

Reads the stored in-game save of a game.

## Parameters

### gameId

`string`

The game id.

## Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\> \| `null`\>

The saved bytes, or null if the game has no stored save.
