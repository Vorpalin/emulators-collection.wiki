# Function: setErrorTranslator()

> **setErrorTranslator**(`next`): `void`

Defined in: [lib/errors.ts:22](https://github.com/Vorpalin/emulators-collection/blob/b868898b9e9dc045d1fb925702c17b7b25da42d4/web/src/lib/errors.ts#L22)

Registers the function used to translate error messages. Called by `I18nProvider` each time
the displayed language changes.

## Parameters

### next

[`Translate`](../type-aliases/Translate.md) \| `null`

The translation function, or null to unregister it.

## Returns

`void`
