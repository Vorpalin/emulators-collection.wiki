# Function: transitionPressedActions()

> **transitionPressedActions**(`current`, `actionId`, `pressed`): `Set`\<`string`\> \| `null`

Defined in: [emulator/touchInput.ts:6](https://github.com/Vorpalin/emulators-collection/blob/d4b8b9f2be035c6e9dec8153a5ac7886b89e14ad/web/src/emulator/touchInput.ts#L6)

Apply one touch-control transition without mutating the current set.
Returns null for duplicate press/release events so callers can avoid
emitting duplicate emulator input events.

## Parameters

### current

`ReadonlySet`\<`string`\>

### actionId

`string`

### pressed

`boolean`

## Returns

`Set`\<`string`\> \| `null`
