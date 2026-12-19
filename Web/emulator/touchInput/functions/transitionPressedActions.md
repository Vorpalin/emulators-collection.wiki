# Function: transitionPressedActions()

> **transitionPressedActions**(`current`, `actionId`, `pressed`): `Set`\<`string`\> \| `null`

Defined in: [emulator/touchInput.ts:6](https://github.com/Vorpalin/emulators-collection/blob/9be33c06d8a08fa7e5a62a2c0fea1fa3dc3ce919/web/src/emulator/touchInput.ts#L6)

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
