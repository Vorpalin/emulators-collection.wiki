# Function: filterAndSortGames()

> **filterAndSortGames**\<`T`\>(`games`, `filter`, `query`, `sort`): `T`[]

Defined in: [lib/gameLibrary.ts:7](https://github.com/Vorpalin/emulators-collection/blob/2c221249183c7cbe3cb4d5b13e57b267efe6c988/web/src/lib/gameLibrary.ts#L7)

Filters and sorts a library without mutating the caller's game array.

## Type Parameters

### T

`T` *extends* `Pick`\<[`Game`](../../../types/interfaces/Game.md), `"system"` \| `"title"` \| `"created_at"`\>

## Parameters

### games

readonly `T`[]

### filter

[`SystemId`](../../../emulator/systems/type-aliases/SystemId.md) \| `"all"`

### query

`string`

### sort

[`LibrarySortMode`](../type-aliases/LibrarySortMode.md)

## Returns

`T`[]
