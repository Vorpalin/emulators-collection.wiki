# Function: useStateFiles()

> **useStateFiles**(`__namedParameters`): `object`

Defined in: [hooks/player/useStateFiles.ts:17](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/hooks/player/useStateFiles.ts#L17)

Downloads and loads save states as files.

## Parameters

### \_\_namedParameters

`Options`

## Returns

`object`

### loadState

> **loadState**: (`event`) => `Promise`\<`void`\>

#### Parameters

##### event

`ChangeEvent`\<`HTMLInputElement`\>

#### Returns

`Promise`\<`void`\>

### openStatePicker

> **openStatePicker**: () => `void`

#### Returns

`void`

### saveState

> **saveState**: () => `void`

#### Returns

`void`

### stateInputRef

> **stateInputRef**: `RefObject`\<`HTMLInputElement` \| `null`\>
