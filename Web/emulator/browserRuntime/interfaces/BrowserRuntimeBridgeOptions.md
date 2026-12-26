# Interface: BrowserRuntimeBridgeOptions

Defined in: [emulator/browserRuntime.ts:8](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntime.ts#L8)

## Properties

### actions

> **actions**: `ReadonlySet`\<`string`\>

Defined in: [emulator/browserRuntime.ts:21](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntime.ts#L21)

***

### emit

> **emit**: (`event`) => `void`

Defined in: [emulator/browserRuntime.ts:23](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntime.ts#L23)

#### Parameters

##### event

[`EventEnvelope`](../../protocol/interfaces/EventEnvelope.md)

#### Returns

`void`

***

### getControlLease

> **getControlLease**: () => [`ControlLease`](../../protocol/interfaces/ControlLease.md) \| `null`

Defined in: [emulator/browserRuntime.ts:22](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntime.ts#L22)

#### Returns

[`ControlLease`](../../protocol/interfaces/ControlLease.md) \| `null`

***

### initialEventSequence?

> `optional` **initialEventSequence?**: `number`

Defined in: [emulator/browserRuntime.ts:27](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntime.ts#L27)

Sequence already used by runtime.ready or other bootstrap events.

***

### onScreenshot

> **onScreenshot**: (`requestId`, `image`) => `void` \| `Promise`\<`void`\>

Defined in: [emulator/browserRuntime.ts:25](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntime.ts#L25)

Screenshot bytes travel out-of-band; only metadata is sent in the event envelope.

#### Parameters

##### requestId

`string`

##### image

`Blob`

#### Returns

`void` \| `Promise`\<`void`\>

***

### session

> **session**: `Pick`\<[`EmulatorSession`](../../session/classes/EmulatorSession.md), `"isDestroyed"` \| `"isPaused"` \| `"currentFrameNumber"` \| `"pause"` \| `"resume"` \| `"setActionPressed"` \| `"advanceFrames"` \| `"captureScreenshot"`\>

Defined in: [emulator/browserRuntime.ts:10](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntime.ts#L10)

***

### sessionId

> **sessionId**: `string`

Defined in: [emulator/browserRuntime.ts:9](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntime.ts#L9)
