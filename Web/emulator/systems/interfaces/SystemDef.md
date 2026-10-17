# Interface: SystemDef

Defined in: [emulator/systems.ts:35](https://github.com/Vorpalin/emulators-collection/blob/5b5725376d862b13900ffd82898788c59e7f72e8/web/src/emulator/systems.ts#L35)

Defines the structure of a system within the emulator, including its unique identifier, display label, supported file extensions, display aspect ratio, available actions, and default input bindings.
Each system represents a specific platform or console that can be emulated, with its own set of actions and input configurations.

## Properties

### actions

> **actions**: [`ActionDef`](ActionDef.md)[]

Defined in: [emulator/systems.ts:55](https://github.com/Vorpalin/emulators-collection/blob/5b5725376d862b13900ffd82898788c59e7f72e8/web/src/emulator/systems.ts#L55)

The list of available actions for the system, defining the inputs that can be triggered.

***

### defaultBindings

> **defaultBindings**: `Record`\<`string`, `string`\>

Defined in: [emulator/systems.ts:59](https://github.com/Vorpalin/emulators-collection/blob/5b5725376d862b13900ffd82898788c59e7f72e8/web/src/emulator/systems.ts#L59)

The default input bindings for the system, mapping action identifiers to key codes or input sources.

***

### displayAspect

> **displayAspect**: `number`

Defined in: [emulator/systems.ts:51](https://github.com/Vorpalin/emulators-collection/blob/5b5725376d862b13900ffd82898788c59e7f72e8/web/src/emulator/systems.ts#L51)

The aspect ratio of the display for the system, used to correctly render the output.

***

### extensions

> **extensions**: `string`[]

Defined in: [emulator/systems.ts:47](https://github.com/Vorpalin/emulators-collection/blob/5b5725376d862b13900ffd82898788c59e7f72e8/web/src/emulator/systems.ts#L47)

The list of supported file extensions for ROMs associated with the system.

***

### id

> **id**: [`SystemId`](../type-aliases/SystemId.md)

Defined in: [emulator/systems.ts:39](https://github.com/Vorpalin/emulators-collection/blob/5b5725376d862b13900ffd82898788c59e7f72e8/web/src/emulator/systems.ts#L39)

The unique identifier for the system, used to reference it in the emulator session.

***

### label

> **label**: `string`

Defined in: [emulator/systems.ts:43](https://github.com/Vorpalin/emulators-collection/blob/5b5725376d862b13900ffd82898788c59e7f72e8/web/src/emulator/systems.ts#L43)

The display label for the system, used in user interfaces to describe the system.
