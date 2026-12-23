# Function: useDesktopController()

> **useDesktopController**(`__namedParameters`): `object`

Defined in: [hooks/player/useDesktopController.ts:17](https://github.com/Vorpalin/emulators-collection/blob/9ab339e9358783422f5e2a20639025ad19e181b6/web/src/hooks/player/useDesktopController.ts#L17)

State of the on-screen desktop controller, mirroring physical keyboard input.

## Parameters

### \_\_namedParameters

`Options`

## Returns

`object`

### activeActions

> **activeActions**: `string`[]

### open

> **open**: `boolean` = `desktopControllerOpen`

### press

> **press**: (`actionId`) => `void`

#### Parameters

##### actionId

`string`

#### Returns

`void`

### release

> **release**: (`actionId`) => `void`

#### Parameters

##### actionId

`string`

#### Returns

`void`

### toggle

> **toggle**: () => `void`

#### Returns

`void`
