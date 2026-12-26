# Function: decodeBackup()

> **decodeBackup**(`file`): `Promise`\<[`BackupEntry`](../interfaces/BackupEntry.md)[]\>

Defined in: [lib/libraryBackup.ts:84](https://github.com/Vorpalin/emulators-collection/blob/457529e28c8b2d52cdafeabe588c551270761041/web/src/lib/libraryBackup.ts#L84)

Reads and fully validates a backup, so that nothing is written from a damaged file.

## Parameters

### file

`Blob`

## Returns

`Promise`\<[`BackupEntry`](../interfaces/BackupEntry.md)[]\>
