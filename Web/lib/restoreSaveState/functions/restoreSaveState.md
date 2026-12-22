# Function: restoreSaveState()

> **restoreSaveState**(`session`, `data`): `boolean`

Defined in: [lib/restoreSaveState.ts:13](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/lib/restoreSaveState.ts#L13)

Loads a save state without changing the session's original pause state.
If loading fails or throws, a session that was running is resumed as well.

## Parameters

### session

[`SaveStateSession`](../interfaces/SaveStateSession.md)

### data

`string`

## Returns

`boolean`
