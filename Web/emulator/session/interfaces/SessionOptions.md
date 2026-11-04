# Interface: SessionOptions

Defined in: [emulator/session.ts:15](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L15)

Options for creating an emulator session.

## Props

canvas The HTML canvas element where the emulator will render its output.

## Props

system The system definition for the emulator (e.g., Game Boy, Atari 2600).

## Props

bindings A record mapping action IDs to keyboard key codes.

## Props

volume The initial volume level (0 to 100).

## Properties

### bindings

> **bindings**: `Record`\<`string`, `string`\>

Defined in: [emulator/session.ts:27](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L27)

A record mapping action IDs to keyboard key codes.

***

### canvas

> **canvas**: `HTMLCanvasElement`

Defined in: [emulator/session.ts:19](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L19)

The HTML canvas element where the emulator will render its output.

***

### system

> **system**: [`SystemDef`](../../systems/interfaces/SystemDef.md)

Defined in: [emulator/session.ts:23](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L23)

The system definition for the emulator (e.g., Game Boy, Atari 2600).

***

### volume

> **volume**: `number`

Defined in: [emulator/session.ts:31](https://github.com/Vorpalin/emulators-collection/blob/a4c68c373e4c7495a4beaf52487ceaace882ad45/web/src/emulator/session.ts#L31)

The initial volume level (0 to 100).
