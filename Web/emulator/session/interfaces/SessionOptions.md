# Interface: SessionOptions

Defined in: [emulator/session.ts:57](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/emulator/session.ts#L57)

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

Defined in: [emulator/session.ts:69](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/emulator/session.ts#L69)

A record mapping action IDs to keyboard key codes.

***

### canvas

> **canvas**: `HTMLCanvasElement`

Defined in: [emulator/session.ts:61](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/emulator/session.ts#L61)

The HTML canvas element where the emulator will render its output.

***

### onBatterySave?

> `optional` **onBatterySave?**: (`data`) => `void`

Defined in: [emulator/session.ts:78](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/emulator/session.ts#L78)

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

Defined in: [emulator/session.ts:65](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/emulator/session.ts#L65)

The system definition for the emulator (e.g., Game Boy, Atari 2600).

***

### volume

> **volume**: `number`

Defined in: [emulator/session.ts:73](https://github.com/Vorpalin/emulators-collection/blob/d2c89b09aedc0366854a70f9bf8d7f14f5adfa52/web/src/emulator/session.ts#L73)

The initial volume level (0 to 100).
