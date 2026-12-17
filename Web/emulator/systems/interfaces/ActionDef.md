# Interface: ActionDef

Defined in: [emulator/systems.ts:11](https://github.com/Vorpalin/emulators-collection/blob/f0aec9755398cf44a575614a443776568d70b008/web/src/emulator/systems.ts#L11)

Defines the structure of an action within a system, including its unique identifier, display label, and associated key code.
Each action represents a specific input or control that can be triggered within the emulator session for the corresponding system.

## Properties

### id

> **id**: `string`

Defined in: [emulator/systems.ts:15](https://github.com/Vorpalin/emulators-collection/blob/f0aec9755398cf44a575614a443776568d70b008/web/src/emulator/systems.ts#L15)

The unique identifier for the action, used to reference it in bindings and input handling.

***

### key

> **key**: `number`

Defined in: [emulator/systems.ts:23](https://github.com/Vorpalin/emulators-collection/blob/f0aec9755398cf44a575614a443776568d70b008/web/src/emulator/systems.ts#L23)

The key code associated with the action, representing the input that triggers it.

***

### label

> **label**: `string`

Defined in: [emulator/systems.ts:19](https://github.com/Vorpalin/emulators-collection/blob/f0aec9755398cf44a575614a443776568d70b008/web/src/emulator/systems.ts#L19)

The display label for the action, used in user interfaces to describe the action.
