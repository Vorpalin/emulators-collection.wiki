# Function: localizedMessage()

> **localizedMessage**(`key`, `fallback`, `values?`): `string`

Defined in: [lib/errors.ts:34](https://github.com/Vorpalin/emulators-collection/blob/ebb5c1e1c6ce8db8911f624614c5570e45252f34/web/src/lib/errors.ts#L34)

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
