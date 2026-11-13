# Function: useGames()

> **useGames**(): `object`

Defined in: [hooks/useGames.ts:29](https://github.com/Vorpalin/emulators-collection/blob/51c5b9dfac3aff23388ceb32a29a387668128b7b/web/src/hooks/useGames.ts#L29)

Manages the user's game metadata in Supabase and ROM binaries in local
browser storage. ROM files never leave the browser.

## Returns

`object`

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
