# Class: EmulatorSession

Defined in: [emulator/session.ts:38](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L38)

Represents an emulator session that manages the state and behavior of an emulator instance.
It handles audio, video rendering, input controls, and save states.

## Constructors

### Constructor

> **new EmulatorSession**(`opts`): `EmulatorSession`

Defined in: [emulator/session.ts:78](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L78)

Creates a new emulator session with the specified options.

#### Parameters

##### opts

[`SessionOptions`](../interfaces/SessionOptions.md)

The options for configuring the emulator session.

#### Returns

`EmulatorSession`

## Accessors

### isPaused

#### Get Signature

> **get** **isPaused**(): `boolean`

Defined in: [emulator/session.ts:163](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L163)

Returns whether the emulator session is currently paused.

##### Returns

`boolean`

True if the emulator session is paused, false otherwise.

## Methods

### destroy()

> **destroy**(): `void`

Defined in: [emulator/session.ts:267](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L267)

Destroys the emulator session, releasing all resources and stopping the main loop.
After calling this method, the emulator session cannot be used again.
It is recommended to call this method when the emulator session is no longer needed to free up resources.

#### Returns

`void`

***

### loadState()

> **loadState**(`data`): `boolean`

Defined in: [emulator/session.ts:238](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L238)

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

Defined in: [emulator/session.ts:140](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L140)

Pauses the emulator session, suspending audio playback and releasing all input controls.

#### Returns

`void`

***

### reset()

> **reset**(): `void`

Defined in: [emulator/session.ts:170](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L170)

Resets the emulator session, clearing the current state and returning to the initial state of the loaded ROM.

#### Returns

`void`

***

### resume()

> **resume**(): `void`

Defined in: [emulator/session.ts:152](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L152)

Resumes the emulator session, resuming audio playback and allowing input controls to be processed again.

#### Returns

`void`

***

### saveState()

> **saveState**(): `string`

Defined in: [emulator/session.ts:224](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L224)

Saves the current state of the emulator session as a string.

#### Returns

`string`

A string representing the current state of the emulator session.

#### Throws

Will throw an error if the emulator session is not running or has been destroyed.

***

### setActionPressed()

> **setActionPressed**(`actionId`, `pressed`): `void`

Defined in: [emulator/session.ts:209](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L209)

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

Defined in: [emulator/session.ts:191](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L191)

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

Defined in: [emulator/session.ts:182](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L182)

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

> **start**(`rom`): `Promise`\<`void`\>

Defined in: [emulator/session.ts:93](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L93)

Starts the emulator session by loading the specified ROM and initializing audio and video rendering.

#### Parameters

##### rom

`Uint8Array`

The ROM data to load into the emulator.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the emulator session has started successfully.

#### Throws

Will throw an error if the ROM is invalid or not supported by the emulator.

***

### updateBindings()

> **updateBindings**(`bindings`): `void`

Defined in: [emulator/session.ts:200](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L200)

Updates the key bindings for the emulator session.

#### Parameters

##### bindings

`Record`\<`string`, `string`\>

A record of key bindings to update.

#### Returns

`void`
