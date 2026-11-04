# Function: keyLabelFor()

> **keyLabelFor**(`code`, `layout`): `string`

Defined in: [emulator/keyboardLayout.ts:86](https://github.com/Vorpalin/emulators-collection/blob/4c4a2f0c89cc299551eff3c93a996d7a6430c223/web/src/emulator/keyboardLayout.ts#L86)

Returns a human-readable label for a given keyboard code, using the provided layout map if available.

## Parameters

### code

`string`

The keyboard code to get the label for.

### layout

[`LayoutMap`](../type-aliases/LayoutMap.md) \| `null`

The layout map to use for localization, or null if not available.

## Returns

`string`

The human-readable label for the given keyboard code.
