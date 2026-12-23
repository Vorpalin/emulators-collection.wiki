# Function: decodeBackup()

> **decodeBackup**(`file`): `Promise`\<[`BackupEntry`](../interfaces/BackupEntry.md)[]\>

Defined in: [lib/libraryBackup.ts:84](https://github.com/Vorpalin/emulators-collection/blob/9ab339e9358783422f5e2a20639025ad19e181b6/web/src/lib/libraryBackup.ts#L84)

Reads and fully validates a backup, so that nothing is written from a damaged file.

## Parameters

### file

`Blob`

## Returns

`Promise`\<[`BackupEntry`](../interfaces/BackupEntry.md)[]\>
