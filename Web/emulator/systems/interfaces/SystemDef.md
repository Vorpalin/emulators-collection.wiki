# Interface: SystemDef

Defined in: [emulator/systems.ts:36](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L36)

Defines the structure of a system within the emulator, including its unique identifier, display label, supported file extensions, display aspect ratio, available actions, and default input bindings.
Each system represents a specific platform or console that can be emulated, with its own set of actions and input configurations.

## Properties

### actions

> **actions**: [`ActionDef`](ActionDef.md)[]

Defined in: [emulator/systems.ts:64](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L64)

The list of available actions for the system, defining the inputs that can be triggered.

***

### aspectRatios?

> `optional` **aspectRatios?**: `object`[]

Defined in: [emulator/systems.ts:58](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L58)

Optional aspect-ratio overrides offered by the display settings panel.

#### aspect

> **aspect**: `number`

#### label

> **label**: `string`

#### value

> **value**: `string`

***

### defaultBindings

> **defaultBindings**: `Record`\<`string`, `string` \| `string`[]\>

Defined in: [emulator/systems.ts:68](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L68)

The default input bindings for the system, mapping action identifiers to key codes or input sources.

***

### displayAspect

> **displayAspect**: `number`

Defined in: [emulator/systems.ts:52](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L52)

The aspect ratio of the display for the system, used to correctly render the output.

***

### extensions

> **extensions**: `string`[]

Defined in: [emulator/systems.ts:48](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L48)

The list of supported file extensions for ROMs associated with the system.

***

### frameRate

> **frameRate**: `number`

Defined in: [emulator/systems.ts:56](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L56)

Nominal frame rate (Hz), used when audio cannot pace emulation.

***

### id

> **id**: [`SystemId`](../type-aliases/SystemId.md)

Defined in: [emulator/systems.ts:40](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L40)

The unique identifier for the system, used to reference it in the emulator session.

***

### label

> **label**: `string`

Defined in: [emulator/systems.ts:44](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L44)

The display label for the system, used in user interfaces to describe the system.

***

### palettes?

> `optional` **palettes?**: `object`[]

Defined in: [emulator/systems.ts:60](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/emulator/systems.ts#L60)

Optional color palettes offered by the display settings panel.

#### label

> **label**: `string`

#### value

> **value**: `string`
