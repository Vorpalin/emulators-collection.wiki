# Function: setErrorTranslator()

> **setErrorTranslator**(`next`): `void`

Defined in: [lib/errors.ts:22](https://github.com/Vorpalin/emulators-collection/blob/e28ae698e5c424936d06dc114ba9f9c97c852117/web/src/lib/errors.ts#L22)

Registers the function used to translate error messages. Called by `I18nProvider` each time
the displayed language changes.

## Parameters

### next

[`Translate`](../type-aliases/Translate.md) \| `null`

The translation function, or null to unregister it.

## Returns

`void`
