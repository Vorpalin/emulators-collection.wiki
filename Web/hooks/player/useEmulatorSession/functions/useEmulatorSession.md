# Function: useEmulatorSession()

> **useEmulatorSession**(`__namedParameters`): `object`

Defined in: [hooks/player/useEmulatorSession.ts:20](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/hooks/player/useEmulatorSession.ts#L20)

Owns the emulator session: startup, teardown and playback controls.

## Parameters

### \_\_namedParameters

`Options`

## Returns

`object`

### effectiveVolume

> **effectiveVolume**: `number`

### fastForward

> **fastForward**: `boolean`

### muted

> **muted**: `boolean`

### onVolume

> **onVolume**: (`v`) => `void`

#### Parameters

##### v

`number`

#### Returns

`void`

### paused

> **paused**: `boolean`

### pressAction

> **pressAction**: (`actionId`, `pressed`) => `void` \| `undefined`

#### Parameters

##### actionId

`string`

##### pressed

`boolean`

#### Returns

`void` \| `undefined`

### reset

> **reset**: () => `void` \| `undefined`

#### Returns

`void` \| `undefined`

### sessionRef

> **sessionRef**: `RefObject`\<[`EmulatorSession`](../../../../emulator/session/classes/EmulatorSession.md) \| `null`\>

### setPaused

> **setPaused**: `Dispatch`\<`SetStateAction`\<`boolean`\>\>

### start

> **start**: () => `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

### toggleFastForward

> **toggleFastForward**: () => `void`

#### Returns

`void`

### toggleMute

> **toggleMute**: () => `void`

#### Returns

`void`

### togglePause

> **togglePause**: () => `void`

#### Returns

`void`
