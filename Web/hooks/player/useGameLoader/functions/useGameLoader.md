# Function: useGameLoader()

> **useGameLoader**(`gameId`): `object`

Defined in: [hooks/player/useGameLoader.ts:8](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/hooks/player/useGameLoader.ts#L8)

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
