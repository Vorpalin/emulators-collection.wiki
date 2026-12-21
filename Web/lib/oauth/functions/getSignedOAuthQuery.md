# Function: getSignedOAuthQuery()

> **getSignedOAuthQuery**(`search`): `string` \| `undefined`

Defined in: [lib/oauth.ts:5](https://github.com/Vorpalin/emulators-collection/blob/7b28141603ceb176761dea1a6388c16167f3742c/web/src/lib/oauth.ts#L5)

Extract only Better Auth's signed OAuth continuation parameters from a page URL.
The authorization server verifies this value again when consent or sign-in is submitted.

## Parameters

### search

`string`

## Returns

`string` \| `undefined`
