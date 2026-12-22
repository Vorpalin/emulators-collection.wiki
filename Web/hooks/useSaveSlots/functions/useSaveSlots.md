# Function: useSaveSlots()

> **useSaveSlots**(`__namedParameters`): `object`

Defined in: [hooks/useSaveSlots.ts:28](https://github.com/Vorpalin/emulators-collection/blob/2c221249183c7cbe3cb4d5b13e57b267efe6c988/web/src/hooks/useSaveSlots.ts#L28)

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

> **saveDialog**: `"delete"` \| `"create"` \| `null`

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

> **setSaveDialog**: `Dispatch`\<`SetStateAction`\<`"delete"` \| `"create"` \| `null`\>\>

### setSelectedSaveSlot

> **setSelectedSaveSlot**: `Dispatch`\<`SetStateAction`\<`string`\>\>
