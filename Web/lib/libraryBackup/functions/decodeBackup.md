# Function: decodeBackup()

> **decodeBackup**(`file`): `Promise`\<[`BackupEntry`](../interfaces/BackupEntry.md)[]\>

Defined in: [lib/libraryBackup.ts:84](https://github.com/Vorpalin/emulators-collection/blob/684cfc6e2a11cd596d1f2af15dd98ef322ecc005/web/src/lib/libraryBackup.ts#L84)

Reads and fully validates a backup, so that nothing is written from a damaged file.

## Parameters

### file

`Blob`

## Returns

`Promise`\<[`BackupEntry`](../interfaces/BackupEntry.md)[]\>
