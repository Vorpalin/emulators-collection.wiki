# Function: localizeBindings()

> **localizeBindings**(`bindings`, `layout`): `Record`\<`string`, `string`[]\>

Defined in: [emulator/keyboardLayout.ts:128](https://github.com/Vorpalin/emulators-collection/blob/69826cd5b3751461cc73bd44e61173a1604166b7/web/src/emulator/keyboardLayout.ts#L128)

Localizes a set of keyboard bindings based on the provided layout map.

## Parameters

### bindings

`Record`\<`string`, `string` \| `string`[]\>

A record of keyboard binding codes to localize.

### layout

[`LayoutMap`](../type-aliases/LayoutMap.md) \| `null`

The layout map to use for localization, or null if not available.

## Returns

`Record`\<`string`, `string`[]\>

A record of the localized keyboard binding codes.
