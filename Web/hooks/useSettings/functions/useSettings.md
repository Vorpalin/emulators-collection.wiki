# Function: useSettings()

> **useSettings**(): `object`

Defined in: [hooks/useSettings.ts:29](https://github.com/Vorpalin/emulators-collection/blob/28c483811cce7e20c9942ee65383d9105e678df5/web/src/hooks/useSettings.ts#L29)

A custom React hook for managing the user's settings.
Settings are stored in Supabase, or in localStorage when the site runs in guest mode.

## Returns

`object`

An object containing the user's settings, a loading state, an update function, and functions to get default and current key bindings for a given system.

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
