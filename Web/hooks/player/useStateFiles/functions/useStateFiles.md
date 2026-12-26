# Function: useStateFiles()

> **useStateFiles**(`__namedParameters`): `object`

Defined in: [hooks/player/useStateFiles.ts:17](https://github.com/Vorpalin/emulators-collection/blob/457529e28c8b2d52cdafeabe588c551270761041/web/src/hooks/player/useStateFiles.ts#L17)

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
