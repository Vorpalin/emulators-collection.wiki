# Function: fetchRom()

> **fetchRom**(`url`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [lib/fetchRom.ts:9](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/lib/fetchRom.ts#L9)

Fetch a ROM from a URL and return it as a Uint8Array.
Throws an error if the ROM is too large or if the fetch fails.

## Parameters

### url

`string`

The URL of the ROM to fetch.

## Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

A promise that resolves to a Uint8Array containing the ROM data.
