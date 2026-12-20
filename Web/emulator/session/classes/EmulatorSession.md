# Class: EmulatorSession

Defined in: [emulator/session.ts:85](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L85)

Represents an emulator session that manages the state and behavior of an emulator instance.
It handles audio, video rendering, input controls, and save states.

## Constructors

### Constructor

> **new EmulatorSession**(`opts`): `EmulatorSession`

Defined in: [emulator/session.ts:146](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L146)

Creates a new emulator session with the specified options.

#### Parameters

##### opts

[`SessionOptions`](../interfaces/SessionOptions.md)

The options for configuring the emulator session.

#### Returns

`EmulatorSession`

#### Throws

If the canvas cannot provide a 2D rendering context.

## Accessors

### hasBatterySave

#### Get Signature

> **get** **hasBatterySave**(): `boolean`

Defined in: [emulator/session.ts:574](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L574)

Returns whether the loaded cartridge keeps an in-game save (battery RAM).

##### Returns

`boolean`

True if in-game saves are persisted for this game.

***

### isDestroyed

#### Get Signature

> **get** **isDestroyed**(): `boolean`

Defined in: [emulator/session.ts:294](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L294)

True after destroy() has begun, including while asynchronous startup is pending.

##### Returns

`boolean`

***

### isPaused

#### Get Signature

> **get** **isPaused**(): `boolean`

Defined in: [emulator/session.ts:289](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L289)

Returns whether the emulator session is currently paused.

##### Returns

`boolean`

True if the emulator session is paused, false otherwise.

## Methods

### destroy()

> **destroy**(): `void`

Defined in: [emulator/session.ts:413](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L413)

Destroys the emulator session, releasing all resources and stopping the main loop.
After calling this method, the emulator session cannot be used again.
It is recommended to call this method when the emulator session is no longer needed to free up resources.
Calling it more than once is safe.

#### Returns

`void`

***

### loadState()

> **loadState**(`data`): `boolean`

Defined in: [emulator/session.ts:383](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L383)

Loads a previously saved state into the emulator session.

#### Parameters

##### data

`string`

The string representing the saved state to load into the emulator session.

#### Returns

`boolean`

True if the save state was loaded successfully, false otherwise.

#### Throws

Will throw an error if the emulator session is not running, has been destroyed, or if the save state is empty.

***

### pause()

> **pause**(): `void`

Defined in: [emulator/session.ts:260](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L260)

Pauses the emulator session, suspending audio playback and releasing all input controls.

#### Returns

`void`

***

### reset()

> **reset**(): `void`

Defined in: [emulator/session.ts:301](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L301)

Resets the emulator session, clearing the current state and returning to the initial state of the loaded ROM.

#### Returns

`void`

***

### resume()

> **resume**(): `void`

Defined in: [emulator/session.ts:276](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L276)

Resumes the emulator session, resuming audio playback and allowing input controls to be processed again.

#### Returns

`void`

***

### saveState()

> **saveState**(): `string`

Defined in: [emulator/session.ts:369](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L369)

Saves the current state of the emulator session as a string.

#### Returns

`string`

A string representing the current state of the emulator session.

#### Throws

Will throw an error if the emulator session is not running or has been destroyed.

***

### setActionPressed()

> **setActionPressed**(`actionId`, `pressed`): `void`

Defined in: [emulator/session.ts:354](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L354)

Sets the pressed state of a specific action in the emulator session.

#### Parameters

##### actionId

`string`

The ID of the action to set the pressed state for.

##### pressed

`boolean`

True if the action is pressed, false if it is released.

#### Returns

`void`

***

### setFastForward()

> **setFastForward**(`enabled`): `void`

Defined in: [emulator/session.ts:312](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L312)

Enables or disables fast-forward. Audio is temporarily muted while enabled so
accelerated samples do not accumulate in the real-time audio worklet queue.

#### Parameters

##### enabled

`boolean`

#### Returns

`void`

***

### setMuted()

> **setMuted**(`muted`): `void`

Defined in: [emulator/session.ts:336](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L336)

Sets whether the emulator session's audio is muted.

#### Parameters

##### muted

`boolean`

True to mute the audio, false to unmute.

#### Returns

`void`

***

### setVolume()

> **setVolume**(`volume`): `void`

Defined in: [emulator/session.ts:327](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L327)

Sets the volume level for the emulator session.
The volume level is clamped between 0 (muted) and 100 (maximum volume).

#### Parameters

##### volume

`number`

The desired volume level (0 to 100).

#### Returns

`void`

***

### start()

> **start**(`rom`, `battery?`): `Promise`\<`void`\>

Defined in: [emulator/session.ts:171](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L171)

Starts the emulator session by loading the specified ROM and initializing audio and video rendering.

If startup fails, everything created so far (audio context, worklet node, emulator
instance) is released before the error is rethrown. If [destroy](#destroy) is called while
startup is still in progress, startup stops quietly and releases what it created.

#### Parameters

##### rom

`Uint8Array`

The ROM data to load into the emulator.

##### battery?

`Uint8Array`\<`ArrayBufferLike`\> \| `null` = `null`

The previously stored in-game save (battery RAM) of this game, if any.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the emulator session has started successfully.

#### Throws

Will throw an error if the ROM is invalid or not supported by the emulator.

***

### updateBindings()

> **updateBindings**(`bindings`): `void`

Defined in: [emulator/session.ts:345](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/session.ts#L345)

Updates the key bindings for the emulator session.

#### Parameters

##### bindings

`Record`\<`string`, [`KeyBinding`](../../../types/type-aliases/KeyBinding.md)\>

A record of key bindings to update.

#### Returns

`void`
