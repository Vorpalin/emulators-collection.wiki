# Function: useGames()

> **useGames**(): `object`

Defined in: [hooks/useGames.ts:19](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/hooks/useGames.ts#L19)

Manages game metadata, ROM binaries and battery saves locally in this browser.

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
