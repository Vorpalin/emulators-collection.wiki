# Function: filterAndSortGames()

> **filterAndSortGames**\<`T`\>(`games`, `filter`, `query`, `sort`): `T`[]

Defined in: [lib/gameLibrary.ts:7](https://github.com/Vorpalin/emulators-collection/blob/80795090903dcf1bdcc6ff3110d0ac4979455b44/web/src/lib/gameLibrary.ts#L7)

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
