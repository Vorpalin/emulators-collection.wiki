# Function: useRuntimeAccess()

> **useRuntimeAccess**(`__namedParameters`): `object`

Defined in: [hooks/player/useRuntimeAccess.ts:18](https://github.com/Vorpalin/emulators-collection/blob/9ab339e9358783422f5e2a20639025ad19e181b6/web/src/hooks/player/useRuntimeAccess.ts#L18)

Manages the optional remote (MCP) access to the running session.

## Parameters

### \_\_namedParameters

`Options`

## Returns

`object`

### agentLease

> **agentLease**: [`ControlLease`](../../../../emulator/protocol/interfaces/ControlLease.md) \| `null`

### copySessionId

> **copySessionId**: () => `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

### revokeAgentControl

> **revokeAgentControl**: () => `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

### revokingLease

> **revokingLease**: `boolean`

### runtimeConnecting

> **runtimeConnecting**: `boolean`

### runtimeEnabled

> **runtimeEnabled**: `boolean`

### runtimeSessionId

> **runtimeSessionId**: `string` \| `null`

### sessionIdCopied

> **sessionIdCopied**: `boolean`

### toggleRuntimeAccess

> **toggleRuntimeAccess**: () => `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>
