# Interface: SaveStateSession

Defined in: [lib/restoreSaveState.ts:2](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/lib/restoreSaveState.ts#L2)

Minimal session contract needed to restore a serialized save state.

## Properties

### isPaused

> `readonly` **isPaused**: `boolean`

Defined in: [lib/restoreSaveState.ts:3](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/lib/restoreSaveState.ts#L3)

## Methods

### loadState()

> **loadState**(`data`): `boolean`

Defined in: [lib/restoreSaveState.ts:6](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/lib/restoreSaveState.ts#L6)

#### Parameters

##### data

`string`

#### Returns

`boolean`

***

### pause()

> **pause**(): `void`

Defined in: [lib/restoreSaveState.ts:4](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/lib/restoreSaveState.ts#L4)

#### Returns

`void`

***

### resume()

> **resume**(): `void`

Defined in: [lib/restoreSaveState.ts:5](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/lib/restoreSaveState.ts#L5)

#### Returns

`void`
