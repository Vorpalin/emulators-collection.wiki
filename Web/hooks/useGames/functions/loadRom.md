# Function: loadRom()

> **loadRom**(`game`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [hooks/useGames.ts:126](https://github.com/Vorpalin/emulators-collection/blob/3fbb3dd43f3326415914b43628f710c310fbb273/web/src/hooks/useGames.ts#L126)

Loads the ROM data for a given game.

## Parameters

### game

[`Game`](../../../types/interfaces/Game.md)

The game object containing information about the ROM.

## Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

A promise that resolves to a Uint8Array containing the ROM data.
