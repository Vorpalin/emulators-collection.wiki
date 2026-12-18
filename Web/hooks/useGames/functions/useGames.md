# Function: useGames()

> **useGames**(): `object`

Defined in: [hooks/useGames.ts:63](https://github.com/Vorpalin/emulators-collection/blob/a4aa1c0b786c08e269471537c7828b0be28f40be/web/src/hooks/useGames.ts#L63)

Manages game metadata, ROM binaries and battery saves locally in this
browser. Supabase is only used once to migrate metadata for legacy local ROMs.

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

### rename

> **rename**: (`game`, `title`) => `Promise`\<`void`\>

#### Parameters

##### game

[`Game`](../../../types/interfaces/Game.md)

##### title

`string`

#### Returns

`Promise`\<`void`\>
