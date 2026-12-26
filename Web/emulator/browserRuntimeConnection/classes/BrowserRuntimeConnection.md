# Class: BrowserRuntimeConnection

Defined in: [emulator/browserRuntimeConnection.ts:34](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntimeConnection.ts#L34)

Opt-in transport between the authenticated PortalByte session API and the
local browser emulator. The ROM and emulator state never leave this tab.

## Constructors

### Constructor

> **new BrowserRuntimeConnection**(`options`): `BrowserRuntimeConnection`

Defined in: [emulator/browserRuntimeConnection.ts:46](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntimeConnection.ts#L46)

#### Parameters

##### options

`BrowserRuntimeConnectionOptions`

#### Returns

`BrowserRuntimeConnection`

## Accessors

### activeLease

#### Get Signature

> **get** **activeLease**(): [`ControlLease`](../../protocol/interfaces/ControlLease.md) \| `null`

Defined in: [emulator/browserRuntimeConnection.ts:200](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntimeConnection.ts#L200)

The lease an agent currently holds on this session, if any.

##### Returns

[`ControlLease`](../../protocol/interfaces/ControlLease.md) \| `null`

***

### currentSessionId

#### Get Signature

> **get** **currentSessionId**(): `string` \| `null`

Defined in: [emulator/browserRuntimeConnection.ts:195](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntimeConnection.ts#L195)

ID the owner gives to an MCP client so it can attach to this browser session.

##### Returns

`string` \| `null`

## Methods

### close()

> **close**(): `Promise`\<`void`\>

Defined in: [emulator/browserRuntimeConnection.ts:167](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntimeConnection.ts#L167)

#### Returns

`Promise`\<`void`\>

***

### connect()

> **connect**(): `Promise`\<`void`\>

Defined in: [emulator/browserRuntimeConnection.ts:54](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntimeConnection.ts#L54)

#### Returns

`Promise`\<`void`\>

***

### revokeLease()

> **revokeLease**(): `Promise`\<`void`\>

Defined in: [emulator/browserRuntimeConnection.ts:208](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/emulator/browserRuntimeConnection.ts#L208)

Owner-initiated revocation: the server releases the lease, tells the runtime to drop
any input the agent is holding, and the agent's next command is refused.

#### Returns

`Promise`\<`void`\>
