# Function: localizeBindings()

> **localizeBindings**(`bindings`, `layout`): `Record`\<`string`, `string`\>

Defined in: [emulator/keyboardLayout.ts:128](https://github.com/Vorpalin/emulators-collection/blob/d9ae86d82d80a4ee5ca725da2f53fc62e6eb8b88/web/src/emulator/keyboardLayout.ts#L128)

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
