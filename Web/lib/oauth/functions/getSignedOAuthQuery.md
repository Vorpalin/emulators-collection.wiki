# Function: getSignedOAuthQuery()

> **getSignedOAuthQuery**(`search`): `string` \| `undefined`

Defined in: [lib/oauth.ts:5](https://github.com/Vorpalin/emulators-collection/blob/457529e28c8b2d52cdafeabe588c551270761041/web/src/lib/oauth.ts#L5)

Extract only Better Auth's signed OAuth continuation parameters from a page URL.
The authorization server verifies this value again when consent or sign-in is submitted.

## Parameters

### search

`string`

## Returns

`string` \| `undefined`
