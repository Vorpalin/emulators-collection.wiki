# Class: LocalizedError

Defined in: [lib/errors.ts:45](https://github.com/Vorpalin/emulators-collection/blob/a3ca117a0bb44d44de006b10d222721cce208fb7/web/src/lib/errors.ts#L45)

An error whose message is translated into the current interface language when it is created.

## Extends

- `Error`

## Constructors

### Constructor

> **new LocalizedError**(`key`, `fallback`, `options?`): `LocalizedError`

Defined in: [lib/errors.ts:55](https://github.com/Vorpalin/emulators-collection/blob/a3ca117a0bb44d44de006b10d222721cce208fb7/web/src/lib/errors.ts#L55)

Creates the error.

#### Parameters

##### key

`string`

The translation key of the message.

##### fallback

`string`

The English text used while no translator is registered.

##### options?

The values of the message placeholders, and the error that caused this one.

###### cause?

`unknown`

###### values?

`Record`\<`string`, `string` \| `number`\>

#### Returns

`LocalizedError`

#### Overrides

`Error.constructor`

## Properties

### key

> `readonly` **key**: `string`

Defined in: [lib/errors.ts:47](https://github.com/Vorpalin/emulators-collection/blob/a3ca117a0bb44d44de006b10d222721cce208fb7/web/src/lib/errors.ts#L47)

The translation key of the message.
