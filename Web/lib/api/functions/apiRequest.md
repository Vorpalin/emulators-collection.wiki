# Function: apiRequest()

> **apiRequest**\<`T`\>(`path`, `init?`): `Promise`\<`T`\>

Defined in: [lib/api.ts:8](https://github.com/Vorpalin/emulators-collection/blob/80795090903dcf1bdcc6ff3110d0ac4979455b44/web/src/lib/api.ts#L8)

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
