# Function: decodeBackup()

> **decodeBackup**(`file`): `Promise`\<[`BackupEntry`](../interfaces/BackupEntry.md)[]\>

Defined in: [lib/libraryBackup.ts:84](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/lib/libraryBackup.ts#L84)

Reads and fully validates a backup, so that nothing is written from a damaged file.

## Parameters

### file

`Blob`

## Returns

`Promise`\<[`BackupEntry`](../interfaces/BackupEntry.md)[]\>
