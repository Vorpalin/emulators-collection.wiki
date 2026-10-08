# Function: useGames()

> **useGames**(): `object`

Defined in: [hooks/useGames.ts:51](https://github.com/Vorpalin/emulators-collection/blob/c08388a55cab0468ded035797e30787285f24d1a/web/src/hooks/useGames.ts#L51)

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
