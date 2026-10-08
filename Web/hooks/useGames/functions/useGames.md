# Function: useGames()

> **useGames**(): `object`

Defined in: [hooks/useGames.ts:51](https://github.com/Vorpalin/emulators-collection/blob/1df0660d06e2e9b32a34a253101f7c24808abd50/web/src/hooks/useGames.ts#L51)

A custom React hook for managing games in the application.
It provides functionalities to fetch, add, and remove games from the Supabase database.
It also handles loading and error states.

## Returns

`object`

An object containing the list of games, loading state, error state, and functions to add, remove, and refresh games.

### add

> **add**: (`__namedParameters`) => `Promise`\<`void`\>

#### Parameters

##### \_\_namedParameters

[`NewGame`](../interfaces/NewGame.md)

#### Returns

`Promise`\<`void`\>

### error

> **error**: `string` \| `null`

### games

> **games**: [`Game`](../../../types/interfaces/Game.md)[]

### loading

> **loading**: `boolean`

### refresh

> **refresh**: () => `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

### remove

> **remove**: (`game`) => `Promise`\<`void`\>

#### Parameters

##### game

[`Game`](../../../types/interfaces/Game.md)

#### Returns

`Promise`\<`void`\>
