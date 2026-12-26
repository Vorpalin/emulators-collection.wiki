# Function: useSaveSlots()

> **useSaveSlots**(`__namedParameters`): `object`

Defined in: [hooks/useSaveSlots.ts:29](https://github.com/Vorpalin/emulators-collection/blob/457529e28c8b2d52cdafeabe588c551270761041/web/src/hooks/useSaveSlots.ts#L29)

Manages a game's local save-state slots and their CRUD/load operations.

## Parameters

### \_\_namedParameters

`UseSaveSlotsOptions`

## Returns

`object`

### createSaveSlot

> **createSaveSlot**: () => `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

### loadFromSlot

> **loadFromSlot**: () => `void`

#### Returns

`void`

### newSlotName

> **newSlotName**: `string`

### removeSaveSlot

> **removeSaveSlot**: () => `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

### saveDialog

> **saveDialog**: `"delete"` \| `"manage"` \| `"create"` \| `null`

### saveSlots

> **saveSlots**: [`SaveStateRecord`](../../../lib/saveStateStore/interfaces/SaveStateRecord.md)[]

### saveToSlot

> **saveToSlot**: () => `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

### selectedSaveSlot

> **selectedSaveSlot**: `string`

### setNewSlotName

> **setNewSlotName**: `Dispatch`\<`SetStateAction`\<`string`\>\>

### setSaveDialog

> **setSaveDialog**: `Dispatch`\<`SetStateAction`\<`"delete"` \| `"manage"` \| `"create"` \| `null`\>\>

### setSelectedSaveSlot

> **setSelectedSaveSlot**: `Dispatch`\<`SetStateAction`\<`string`\>\>
