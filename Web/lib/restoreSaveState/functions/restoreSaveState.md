# Function: restoreSaveState()

> **restoreSaveState**(`session`, `data`): `boolean`

Defined in: [lib/restoreSaveState.ts:13](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/lib/restoreSaveState.ts#L13)

Loads a save state without changing the session's original pause state.
If loading fails or throws, a session that was running is resumed as well.

## Parameters

### session

[`SaveStateSession`](../interfaces/SaveStateSession.md)

### data

`string`

## Returns

`boolean`
