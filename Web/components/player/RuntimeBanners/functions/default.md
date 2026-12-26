# Function: default()

> **default**(`__namedParameters`): `Element`

Defined in: [components/player/RuntimeBanners.tsx:4](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/components/player/RuntimeBanners.tsx#L4)

## Parameters

### \_\_namedParameters

#### runtime

\{ `agentLease`: [`ControlLease`](../../../../emulator/protocol/interfaces/ControlLease.md) \| `null`; `copySessionId`: () => `Promise`\<`void`\>; `revokeAgentControl`: () => `Promise`\<`void`\>; `revokingLease`: `boolean`; `runtimeConnecting`: `boolean`; `runtimeEnabled`: `boolean`; `runtimeSessionId`: `string` \| `null`; `sessionIdCopied`: `boolean`; `toggleRuntimeAccess`: () => `Promise`\<`void`\>; \}

#### runtime.agentLease

[`ControlLease`](../../../../emulator/protocol/interfaces/ControlLease.md) \| `null`

#### runtime.copySessionId

() => `Promise`\<`void`\>

#### runtime.revokeAgentControl

() => `Promise`\<`void`\>

#### runtime.revokingLease

`boolean`

#### runtime.runtimeConnecting

`boolean`

#### runtime.runtimeEnabled

`boolean`

#### runtime.runtimeSessionId

`string` \| `null`

#### runtime.sessionIdCopied

`boolean`

#### runtime.toggleRuntimeAccess

() => `Promise`\<`void`\>

## Returns

`Element`
