# Function: useFullscreen()

> **useFullscreen**(`frameRef`, `setError`): `object`

Defined in: [hooks/player/useFullscreen.ts:5](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/hooks/player/useFullscreen.ts#L5)

Tracks and toggles fullscreen mode for one element.

## Parameters

### frameRef

`RefObject`\<`HTMLElement` \| `null`\>

### setError

(`error`) => `void`

## Returns

`object`

### fullscreen

> **fullscreen**: `boolean`

### toggleFullscreen

> **toggleFullscreen**: () => `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>
