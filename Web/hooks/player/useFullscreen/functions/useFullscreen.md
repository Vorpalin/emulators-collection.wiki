# Function: useFullscreen()

> **useFullscreen**(`frameRef`, `setError`): `object`

Defined in: [hooks/player/useFullscreen.ts:5](https://github.com/Vorpalin/emulators-collection/blob/457529e28c8b2d52cdafeabe588c551270761041/web/src/hooks/player/useFullscreen.ts#L5)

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
