# Function: useSettings()

> **useSettings**(): `object`

Defined in: [hooks/useSettings.ts:23](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/hooks/useSettings.ts#L23)

## Returns

`object`

### bindingsFor

> **bindingsFor**: (`system`) => `Record`\<`string`, `string`[]\>

#### Parameters

##### system

[`SystemId`](../../../emulator/systems/type-aliases/SystemId.md)

#### Returns

`Record`\<`string`, `string`[]\>

### defaultsFor

> **defaultsFor**: (`system`) => `Record`\<`string`, `string`[]\>

#### Parameters

##### system

[`SystemId`](../../../emulator/systems/type-aliases/SystemId.md)

#### Returns

`Record`\<`string`, `string`[]\>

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
