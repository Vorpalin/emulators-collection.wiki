# Function: keyLabelFor()

> **keyLabelFor**(`code`, `layout`): `string`

Defined in: [emulator/keyboardLayout.ts:86](https://github.com/Vorpalin/emulators-collection/blob/e37b38840b0ef3a26d62b77658c13b7e2e7b3e04/web/src/emulator/keyboardLayout.ts#L86)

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
