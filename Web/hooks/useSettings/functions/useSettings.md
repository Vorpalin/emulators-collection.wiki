# Function: useSettings()

> **useSettings**(): `object`

Defined in: [hooks/useSettings.ts:14](https://github.com/Vorpalin/emulators-collection/blob/10f3b07587524c4fff69dd6a95a0bfe769fac685/web/src/hooks/useSettings.ts#L14)

A custom React hook for managing the user's settings.

## Returns

`object`

An object containing the user's settings, a loading state, an update function, and functions to get default and current key bindings for a given system.

### bindingsFor

> **bindingsFor**: (`system`) => `Record`\<`string`, `string`\>

#### Parameters

##### system

[`SystemId`](../../../emulator/systems/type-aliases/SystemId.md)

#### Returns

`Record`\<`string`, `string`\>

### defaultsFor

> **defaultsFor**: (`system`) => `Record`\<`string`, `string`\>

#### Parameters

##### system

[`SystemId`](../../../emulator/systems/type-aliases/SystemId.md)

#### Returns

`Record`\<`string`, `string`\>

### loading

> **loading**: `boolean`

### settings

> **settings**: [`Settings`](../../../types/interfaces/Settings.md)

### update

> **update**: (`patch`) => `Promise`\<`void`\>

#### Parameters

##### patch

`Partial`\<[`Settings`](../../../types/interfaces/Settings.md)\>

#### Returns

`Promise`\<`void`\>
