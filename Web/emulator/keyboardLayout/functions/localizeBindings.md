# Function: localizeBindings()

> **localizeBindings**(`bindings`, `layout`): `Record`\<`string`, `string`\>

Defined in: [emulator/keyboardLayout.ts:128](https://github.com/Vorpalin/emulators-collection/blob/ed4f310070be7d4e2c29bb84efd778e36f8fc9af/web/src/emulator/keyboardLayout.ts#L128)

Localizes a set of keyboard bindings based on the provided layout map.

## Parameters

### bindings

`Record`\<`string`, `string`\>

A record of keyboard binding codes to localize.

### layout

[`LayoutMap`](../type-aliases/LayoutMap.md) \| `null`

The layout map to use for localization, or null if not available.

## Returns

`Record`\<`string`, `string`\>

A record of the localized keyboard binding codes.
