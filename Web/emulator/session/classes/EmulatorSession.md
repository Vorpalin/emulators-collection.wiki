# Class: EmulatorSession

Defined in: [emulator/session.ts:67](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L67)

Represents an emulator session that manages the state and behavior of an emulator instance.
It handles audio, video rendering, input controls, and save states.

## Constructors

### Constructor

> **new EmulatorSession**(`opts`): `EmulatorSession`

Defined in: [emulator/session.ts:116](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L116)

Creates a new emulator session with the specified options.

#### Parameters

##### opts

[`SessionOptions`](../interfaces/SessionOptions.md)

The options for configuring the emulator session.

#### Returns

`EmulatorSession`

## Accessors

### hasBatterySave

#### Get Signature

> **get** **hasBatterySave**(): `boolean`

Defined in: [emulator/session.ts:378](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L378)

Returns whether the loaded cartridge keeps an in-game save (battery RAM).

##### Returns

`boolean`

True if in-game saves are persisted for this game.

***

### isPaused

#### Get Signature

> **get** **isPaused**(): `boolean`

Defined in: [emulator/session.ts:214](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L214)

Returns whether the emulator session is currently paused.

##### Returns

`boolean`

True if the emulator session is paused, false otherwise.

## Methods

### destroy()

> **destroy**(): `void`

Defined in: [emulator/session.ts:318](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L318)

Destroys the emulator session, releasing all resources and stopping the main loop.
After calling this method, the emulator session cannot be used again.
It is recommended to call this method when the emulator session is no longer needed to free up resources.

#### Returns

`void`

***

### loadState()

> **loadState**(`data`): `boolean`

Defined in: [emulator/session.ts:289](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L289)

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

Defined in: [emulator/session.ts:190](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L190)

Pauses the emulator session, suspending audio playback and releasing all input controls.

#### Returns

`void`

***

### reset()

> **reset**(): `void`

Defined in: [emulator/session.ts:221](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L221)

Resets the emulator session, clearing the current state and returning to the initial state of the loaded ROM.

#### Returns

`void`

***

### resume()

> **resume**(): `void`

Defined in: [emulator/session.ts:203](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L203)

Resumes the emulator session, resuming audio playback and allowing input controls to be processed again.

#### Returns

`void`

***

### saveState()

> **saveState**(): `string`

Defined in: [emulator/session.ts:275](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L275)

Saves the current state of the emulator session as a string.

#### Returns

`string`

A string representing the current state of the emulator session.

#### Throws

Will throw an error if the emulator session is not running or has been destroyed.

***

### setActionPressed()

> **setActionPressed**(`actionId`, `pressed`): `void`

Defined in: [emulator/session.ts:260](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L260)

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

Defined in: [emulator/session.ts:242](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L242)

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

Defined in: [emulator/session.ts:233](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L233)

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

Defined in: [emulator/session.ts:132](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L132)

Starts the emulator session by loading the specified ROM and initializing audio and video rendering.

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

Defined in: [emulator/session.ts:251](https://github.com/Vorpalin/emulators-collection/blob/30fd9b10ac22367d6c2aa8ce95ae65662588e630/web/src/emulator/session.ts#L251)

Updates the key bindings for the emulator session.

#### Parameters

##### bindings

`Record`\<`string`, `string`\>

A record of key bindings to update.

#### Returns

`void`
