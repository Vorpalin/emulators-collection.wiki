# Function: useStateFiles()

> **useStateFiles**(`__namedParameters`): `object`

Defined in: [hooks/player/useStateFiles.ts:17](https://github.com/Vorpalin/emulators-collection/blob/9ab339e9358783422f5e2a20639025ad19e181b6/web/src/hooks/player/useStateFiles.ts#L17)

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
