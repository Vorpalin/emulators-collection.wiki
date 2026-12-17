# Function: localizedMessage()

> **localizedMessage**(`key`, `fallback`, `values?`): `string`

Defined in: [lib/errors.ts:34](https://github.com/Vorpalin/emulators-collection/blob/daf7c01d200777f7b3092750352aead8ee627949/web/src/lib/errors.ts#L34)

Returns a message in the current language.

## Parameters

### key

`string`

The translation key.

### fallback

`string`

The English text used while no translator is registered (before the
interface has mounted, or in tests).

### values?

`Record`\<`string`, `string` \| `number`\>

The values of the `{name}` placeholders of the message, if any.

## Returns

`string`

The translated message.
