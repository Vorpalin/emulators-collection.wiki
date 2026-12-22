# Function: getSignedOAuthQuery()

> **getSignedOAuthQuery**(`search`): `string` \| `undefined`

Defined in: [lib/oauth.ts:5](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/lib/oauth.ts#L5)

Extract only Better Auth's signed OAuth continuation parameters from a page URL.
The authorization server verifies this value again when consent or sign-in is submitted.

## Parameters

### search

`string`

## Returns

`string` \| `undefined`
