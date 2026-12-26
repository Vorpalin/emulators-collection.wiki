# Function: useGameLoader()

> **useGameLoader**(`gameId`): `object`

Defined in: [hooks/player/useGameLoader.ts:8](https://github.com/Vorpalin/emulators-collection/blob/457529e28c8b2d52cdafeabe588c551270761041/web/src/hooks/player/useGameLoader.ts#L8)

Loads a game and its ROM from the browser library.

## Parameters

### gameId

`string` \| `undefined`

## Returns

`object`

### error

> **error**: `string` \| `null`

### game

> **game**: [`Game`](../../../../types/interfaces/Game.md) \| `null`

### rom

> **rom**: `Uint8Array`\<`ArrayBufferLike`\> \| `null`

### setError

> **setError**: `Dispatch`\<`SetStateAction`\<`string` \| `null`\>\>

### setStatus

> **setStatus**: `Dispatch`\<`SetStateAction`\<[`PlayerStatus`](../type-aliases/PlayerStatus.md)\>\>

### status

> **status**: [`PlayerStatus`](../type-aliases/PlayerStatus.md)
