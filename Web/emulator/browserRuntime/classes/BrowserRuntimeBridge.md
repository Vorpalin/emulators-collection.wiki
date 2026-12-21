# Class: BrowserRuntimeBridge

Defined in: [emulator/browserRuntime.ts:36](https://github.com/Vorpalin/emulators-collection/blob/03cbf9288f024c25240671373bffea1565b9228f/web/src/emulator/browserRuntime.ts#L36)

Executes protocol v1 commands against the already-running browser EmulatorSession.

Authentication and lease issuance remain server responsibilities. The bridge only
accepts commands while the caller supplies a current, unexpired agent lease.

## Constructors

### Constructor

> **new BrowserRuntimeBridge**(`options`): `BrowserRuntimeBridge`

Defined in: [emulator/browserRuntime.ts:44](https://github.com/Vorpalin/emulators-collection/blob/03cbf9288f024c25240671373bffea1565b9228f/web/src/emulator/browserRuntime.ts#L44)

#### Parameters

##### options

[`BrowserRuntimeBridgeOptions`](../interfaces/BrowserRuntimeBridgeOptions.md)

#### Returns

`BrowserRuntimeBridge`

## Methods

### handleCommand()

> **handleCommand**(`envelope`): `Promise`\<readonly [`EventEnvelope`](../../protocol/interfaces/EventEnvelope.md)[]\>

Defined in: [emulator/browserRuntime.ts:49](https://github.com/Vorpalin/emulators-collection/blob/03cbf9288f024c25240671373bffea1565b9228f/web/src/emulator/browserRuntime.ts#L49)

#### Parameters

##### envelope

[`CommandEnvelope`](../../protocol/interfaces/CommandEnvelope.md)

#### Returns

`Promise`\<readonly [`EventEnvelope`](../../protocol/interfaces/EventEnvelope.md)[]\>

***

### revokeControl()

> **revokeControl**(): `void`

Defined in: [emulator/browserRuntime.ts:59](https://github.com/Vorpalin/emulators-collection/blob/03cbf9288f024c25240671373bffea1565b9228f/web/src/emulator/browserRuntime.ts#L59)

Releases every action pressed by the agent. Call when a lease is revoked or expires.

#### Returns

`void`
