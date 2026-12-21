# Function: useSettings()

> **useSettings**(): `object`

Defined in: [hooks/useSettings.ts:21](https://github.com/Vorpalin/emulators-collection/blob/03cbf9288f024c25240671373bffea1565b9228f/web/src/hooks/useSettings.ts#L21)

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
