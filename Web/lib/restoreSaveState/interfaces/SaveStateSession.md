# Interface: SaveStateSession

Defined in: [lib/restoreSaveState.ts:2](https://github.com/Vorpalin/emulators-collection/blob/2c221249183c7cbe3cb4d5b13e57b267efe6c988/web/src/lib/restoreSaveState.ts#L2)

Minimal session contract needed to restore a serialized save state.

## Properties

### isPaused

> `readonly` **isPaused**: `boolean`

Defined in: [lib/restoreSaveState.ts:3](https://github.com/Vorpalin/emulators-collection/blob/2c221249183c7cbe3cb4d5b13e57b267efe6c988/web/src/lib/restoreSaveState.ts#L3)

## Methods

### loadState()

> **loadState**(`data`): `boolean`

Defined in: [lib/restoreSaveState.ts:6](https://github.com/Vorpalin/emulators-collection/blob/2c221249183c7cbe3cb4d5b13e57b267efe6c988/web/src/lib/restoreSaveState.ts#L6)

#### Parameters

##### data

`string`

#### Returns

`boolean`

***

### pause()

> **pause**(): `void`

Defined in: [lib/restoreSaveState.ts:4](https://github.com/Vorpalin/emulators-collection/blob/2c221249183c7cbe3cb4d5b13e57b267efe6c988/web/src/lib/restoreSaveState.ts#L4)

#### Returns

`void`

***

### resume()

> **resume**(): `void`

Defined in: [lib/restoreSaveState.ts:5](https://github.com/Vorpalin/emulators-collection/blob/2c221249183c7cbe3cb4d5b13e57b267efe6c988/web/src/lib/restoreSaveState.ts#L5)

#### Returns

`void`
