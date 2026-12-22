# Function: filterAndSortGames()

> **filterAndSortGames**\<`T`\>(`games`, `filter`, `query`, `sort`): `T`[]

Defined in: [lib/gameLibrary.ts:7](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/lib/gameLibrary.ts#L7)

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
