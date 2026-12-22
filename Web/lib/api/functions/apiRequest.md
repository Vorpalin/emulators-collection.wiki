# Function: apiRequest()

> **apiRequest**\<`T`\>(`path`, `init?`): `Promise`\<`T`\>

Defined in: [lib/api.ts:8](https://github.com/Vorpalin/emulators-collection/blob/a79a5ef8d51f003f71b959b552aa9f68a8b8b2d5/web/src/lib/api.ts#L8)

Same-origin client for the Cloudflare Pages Function proxy and Worker API.
Better Auth cookies are deliberately sent with every request.

## Type Parameters

### T

`T`

## Parameters

### path

`string`

### init?

`RequestInit` = `{}`

## Returns

`Promise`\<`T`\>
