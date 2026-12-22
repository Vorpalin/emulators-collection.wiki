# Function: restoreSaveState()

> **restoreSaveState**(`session`, `data`): `boolean`

Defined in: [lib/restoreSaveState.ts:13](https://github.com/Vorpalin/emulators-collection/blob/2c221249183c7cbe3cb4d5b13e57b267efe6c988/web/src/lib/restoreSaveState.ts#L13)

Loads a save state without changing the session's original pause state.
If loading fails or throws, a session that was running is resumed as well.

## Parameters

### session

[`SaveStateSession`](../interfaces/SaveStateSession.md)

### data

`string`

## Returns

`boolean`
