# Interface: SessionOptions

Defined in: [emulator/session.ts:59](https://github.com/Vorpalin/emulators-collection/blob/7655187fb221539732f1ab79c734fd0a8a0b62a8/web/src/emulator/session.ts#L59)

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

> **bindings**: `Record`\<`string`, [`KeyBinding`](../../../types/type-aliases/KeyBinding.md)\>

Defined in: [emulator/session.ts:71](https://github.com/Vorpalin/emulators-collection/blob/7655187fb221539732f1ab79c734fd0a8a0b62a8/web/src/emulator/session.ts#L71)

A record mapping action IDs to keyboard key codes.

***

### canvas

> **canvas**: `HTMLCanvasElement`

Defined in: [emulator/session.ts:63](https://github.com/Vorpalin/emulators-collection/blob/7655187fb221539732f1ab79c734fd0a8a0b62a8/web/src/emulator/session.ts#L63)

The HTML canvas element where the emulator will render its output.

***

### onBatterySave?

> `optional` **onBatterySave?**: (`data`) => `void`

Defined in: [emulator/session.ts:80](https://github.com/Vorpalin/emulators-collection/blob/7655187fb221539732f1ab79c734fd0a8a0b62a8/web/src/emulator/session.ts#L80)

Called with the cartridge's battery RAM (a `.sav` image) after the game has
saved. Only used by cartridges that have a battery.

#### Parameters

##### data

`Uint8Array`

#### Returns

`void`

***

### system

> **system**: [`SystemDef`](../../systems/interfaces/SystemDef.md)

Defined in: [emulator/session.ts:67](https://github.com/Vorpalin/emulators-collection/blob/7655187fb221539732f1ab79c734fd0a8a0b62a8/web/src/emulator/session.ts#L67)

The system definition for the emulator (e.g., Game Boy, Atari 2600).

***

### volume

> **volume**: `number`

Defined in: [emulator/session.ts:75](https://github.com/Vorpalin/emulators-collection/blob/7655187fb221539732f1ab79c734fd0a8a0b62a8/web/src/emulator/session.ts#L75)

The initial volume level (0 to 100).
