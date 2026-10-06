# Function: loadRom()

> **loadRom**(`game`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [hooks/useGames.ts:126](https://github.com/Vorpalin/emulators-collection/blob/782f7eba27114d6d21daf3dfebb6ba0fa539a869/web/src/hooks/useGames.ts#L126)

Loads the ROM data for a given game.

## Parameters

### game

[`Game`](../../../types/interfaces/Game.md)

The game object containing information about the ROM.

## Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

A promise that resolves to a Uint8Array containing the ROM data.
