# Interface: ActionDef

Defined in: [emulator/systems.ts:10](https://github.com/Vorpalin/emulators-collection/blob/3fbb3dd43f3326415914b43628f710c310fbb273/web/src/emulator/systems.ts#L10)

Defines the structure of an action within a system, including its unique identifier, display label, and associated key code.
Each action represents a specific input or control that can be triggered within the emulator session for the corresponding system.

## Properties

### id

> **id**: `string`

Defined in: [emulator/systems.ts:14](https://github.com/Vorpalin/emulators-collection/blob/3fbb3dd43f3326415914b43628f710c310fbb273/web/src/emulator/systems.ts#L14)

The unique identifier for the action, used to reference it in bindings and input handling.

***

### key

> **key**: `number`

Defined in: [emulator/systems.ts:22](https://github.com/Vorpalin/emulators-collection/blob/3fbb3dd43f3326415914b43628f710c310fbb273/web/src/emulator/systems.ts#L22)

The key code associated with the action, representing the input that triggers it.

***

### label

> **label**: `string`

Defined in: [emulator/systems.ts:18](https://github.com/Vorpalin/emulators-collection/blob/3fbb3dd43f3326415914b43628f710c310fbb273/web/src/emulator/systems.ts#L18)

The display label for the action, used in user interfaces to describe the action.
