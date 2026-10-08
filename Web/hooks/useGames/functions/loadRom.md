# Function: loadRom()

> **loadRom**(`game`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [hooks/useGames.ts:126](https://github.com/Vorpalin/emulators-collection/blob/c08388a55cab0468ded035797e30787285f24d1a/web/src/hooks/useGames.ts#L126)

Loads the ROM data for a given game.

## Parameters

### game

[`Game`](../../../types/interfaces/Game.md)

The game object containing information about the ROM.

## Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

A promise that resolves to a Uint8Array containing the ROM data.
