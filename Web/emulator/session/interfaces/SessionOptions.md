# Interface: SessionOptions

Defined in: [emulator/session.ts:39](https://github.com/Vorpalin/emulators-collection/blob/ed4f310070be7d4e2c29bb84efd778e36f8fc9af/web/src/emulator/session.ts#L39)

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

Defined in: [emulator/session.ts:51](https://github.com/Vorpalin/emulators-collection/blob/ed4f310070be7d4e2c29bb84efd778e36f8fc9af/web/src/emulator/session.ts#L51)

A record mapping action IDs to keyboard key codes.

***

### canvas

> **canvas**: `HTMLCanvasElement`

Defined in: [emulator/session.ts:43](https://github.com/Vorpalin/emulators-collection/blob/ed4f310070be7d4e2c29bb84efd778e36f8fc9af/web/src/emulator/session.ts#L43)

The HTML canvas element where the emulator will render its output.

***

### onBatterySave?

> `optional` **onBatterySave?**: (`data`) => `void`

Defined in: [emulator/session.ts:60](https://github.com/Vorpalin/emulators-collection/blob/ed4f310070be7d4e2c29bb84efd778e36f8fc9af/web/src/emulator/session.ts#L60)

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

Defined in: [emulator/session.ts:47](https://github.com/Vorpalin/emulators-collection/blob/ed4f310070be7d4e2c29bb84efd778e36f8fc9af/web/src/emulator/session.ts#L47)

The system definition for the emulator (e.g., Game Boy, Atari 2600).

***

### volume

> **volume**: `number`

Defined in: [emulator/session.ts:55](https://github.com/Vorpalin/emulators-collection/blob/ed4f310070be7d4e2c29bb84efd778e36f8fc9af/web/src/emulator/session.ts#L55)

The initial volume level (0 to 100).
