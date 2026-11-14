# Interface: SessionOptions

Defined in: [emulator/session.ts:58](https://github.com/Vorpalin/emulators-collection/blob/13665c192509a0ec695b2b638e1a014350a48a96/web/src/emulator/session.ts#L58)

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

Defined in: [emulator/session.ts:70](https://github.com/Vorpalin/emulators-collection/blob/13665c192509a0ec695b2b638e1a014350a48a96/web/src/emulator/session.ts#L70)

A record mapping action IDs to keyboard key codes.

***

### canvas

> **canvas**: `HTMLCanvasElement`

Defined in: [emulator/session.ts:62](https://github.com/Vorpalin/emulators-collection/blob/13665c192509a0ec695b2b638e1a014350a48a96/web/src/emulator/session.ts#L62)

The HTML canvas element where the emulator will render its output.

***

### onBatterySave?

> `optional` **onBatterySave?**: (`data`) => `void`

Defined in: [emulator/session.ts:79](https://github.com/Vorpalin/emulators-collection/blob/13665c192509a0ec695b2b638e1a014350a48a96/web/src/emulator/session.ts#L79)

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

Defined in: [emulator/session.ts:66](https://github.com/Vorpalin/emulators-collection/blob/13665c192509a0ec695b2b638e1a014350a48a96/web/src/emulator/session.ts#L66)

The system definition for the emulator (e.g., Game Boy, Atari 2600).

***

### volume

> **volume**: `number`

Defined in: [emulator/session.ts:74](https://github.com/Vorpalin/emulators-collection/blob/13665c192509a0ec695b2b638e1a014350a48a96/web/src/emulator/session.ts#L74)

The initial volume level (0 to 100).
