# Function: useSettings()

> **useSettings**(): `object`

Defined in: [hooks/useSettings.ts:28](https://github.com/Vorpalin/emulators-collection/blob/e2256c113d9b896a68e9b72164f692076c0937b3/web/src/hooks/useSettings.ts#L28)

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
