# Function: transitionPressedActions()

> **transitionPressedActions**(`current`, `actionId`, `pressed`): `Set`\<`string`\> \| `null`

Defined in: [emulator/touchInput.ts:6](https://github.com/Vorpalin/emulators-collection/blob/8bac0d52421c4a4ff0b51a87c7694071762532a2/web/src/emulator/touchInput.ts#L6)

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
