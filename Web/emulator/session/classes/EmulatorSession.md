# Class: EmulatorSession

Defined in: [emulator/session.ts:86](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L86)

Represents an emulator session that manages the state and behavior of an emulator instance.
It handles audio, video rendering, input controls, and save states.

## Constructors

### Constructor

> **new EmulatorSession**(`opts`): `EmulatorSession`

Defined in: [emulator/session.ts:142](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L142)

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

Defined in: [emulator/session.ts:531](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L531)

Returns whether the loaded cartridge keeps an in-game save (battery RAM).

##### Returns

`boolean`

True if in-game saves are persisted for this game.

***

### isPaused

#### Get Signature

> **get** **isPaused**(): `boolean`

Defined in: [emulator/session.ts:282](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L282)

Returns whether the emulator session is currently paused.

##### Returns

`boolean`

True if the emulator session is paused, false otherwise.

## Methods

### destroy()

> **destroy**(): `void`

Defined in: [emulator/session.ts:387](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L387)

Destroys the emulator session, releasing all resources and stopping the main loop.
After calling this method, the emulator session cannot be used again.
It is recommended to call this method when the emulator session is no longer needed to free up resources.
Calling it more than once is safe.

#### Returns

`void`

***

### loadState()

> **loadState**(`data`): `boolean`

Defined in: [emulator/session.ts:357](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L357)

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

Defined in: [emulator/session.ts:256](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L256)

Pauses the emulator session, suspending audio playback and releasing all input controls.

#### Returns

`void`

***

### reset()

> **reset**(): `void`

Defined in: [emulator/session.ts:289](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L289)

Resets the emulator session, clearing the current state and returning to the initial state of the loaded ROM.

#### Returns

`void`

***

### resume()

> **resume**(): `void`

Defined in: [emulator/session.ts:271](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L271)

Resumes the emulator session, resuming audio playback and allowing input controls to be processed again.

#### Returns

`void`

***

### saveState()

> **saveState**(): `string`

Defined in: [emulator/session.ts:343](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L343)

Saves the current state of the emulator session as a string.

#### Returns

`string`

A string representing the current state of the emulator session.

#### Throws

Will throw an error if the emulator session is not running or has been destroyed.

***

### setActionPressed()

> **setActionPressed**(`actionId`, `pressed`): `void`

Defined in: [emulator/session.ts:328](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L328)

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

### setMuted()

> **setMuted**(`muted`): `void`

Defined in: [emulator/session.ts:310](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L310)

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

Defined in: [emulator/session.ts:301](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L301)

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

Defined in: [emulator/session.ts:167](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L167)

Starts the emulator session by loading the specified ROM and initializing audio and video rendering.

If startup fails, everything created so far (audio context, worklet node, emulator
instance) is released before the error is rethrown. If [destroy](#destroy) is called while
startup is still in progress, startup stops quietly and releases what it created.

#### Parameters

##### rom

`Uint8Array`

The ROM data to load into the emulator.

##### battery?

`Uint8Array`\<`ArrayBufferLike`\> \| `null`

The previously stored in-game save (battery RAM) of this game, if any.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the emulator session has started successfully.

#### Throws

Will throw an error if the ROM is invalid or not supported by the emulator.

***

### updateBindings()

> **updateBindings**(`bindings`): `void`

Defined in: [emulator/session.ts:319](https://github.com/Vorpalin/emulators-collection/blob/32fc6036ff115bd1c1da7c58f83b29905d9e610e/web/src/emulator/session.ts#L319)

Updates the key bindings for the emulator session.

#### Parameters

##### bindings

`Record`\<`string`, `string`\>

A record of key bindings to update.

#### Returns

`void`
