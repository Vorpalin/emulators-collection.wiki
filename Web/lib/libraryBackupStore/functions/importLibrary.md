# Function: importLibrary()

> **importLibrary**(`file`, `ownerId`): `Promise`\<\{ `imported`: `number`; `skipped`: `number`; \}\>

Defined in: [lib/libraryBackupStore.ts:61](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/lib/libraryBackupStore.ts#L61)

Restores a backup. Games already in the library are left untouched, so importing never
overwrites newer progress. Everything is written in a single transaction.

## Parameters

### file

`Blob`

### ownerId

`string`

## Returns

`Promise`\<\{ `imported`: `number`; `skipped`: `number`; \}\>
