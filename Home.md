<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Emulators Collection</h1>
<p>Welcome to the <strong>Emulators Collection</strong> Wiki.</p>
<p>Emulators Collection is a modular collection of classic computer and video game system emulators written in <strong>C++20</strong> and compiled to <strong>WebAssembly</strong>. The emulator cores are independent from the browser and expose a common interface; a <strong>React + TypeScript + Vite</strong> frontend connects them to the browser for video, audio, input and ROM loading.</p>
<blockquote>
<p><strong>One emulator architecture — multiple systems — one browser interface.</strong></p>
</blockquote>
<p><strong><a href="https://vorpalin.github.io/emulators-collection/">▶ Play in the browser</a></strong> · <a href="https://github.com/Vorpalin/emulators-collection">Repository</a> · <a href="https://github.com/Vorpalin/emulators-collection#readme">README</a></p>
<hr>
<h2>Supported systems</h2>

System | Status | Hardware / Features
-- | -- | --
CHIP-8 | Available | CHIP-8 interpreter, 64×32 display
Super-CHIP 48 | Available | Extended instruction set, 128×64 display
Atari 2600 | Available | MOS 6507, MOS 6532 RIOT, TIA, cartridges
Game Boy | Available | Sharp LR35902, PPU, timer, joypad, cartridges


<p>The API pages are regenerated automatically on every push to <code>main</code> that touches the source code. Do not edit them by hand.</p>
<hr>
<h2>Architecture overview</h2>
<p>The project is split into three layers. The C++ emulator never depends on the web application: the browser is only one possible frontend.</p>
<pre><code class="language-text">┌──────────────────────────────────────┐
│             React / Vite             │
│             Web frontend             │
└──────────────────┬───────────────────┘
                   │  TypeScript
                   ▼
┌──────────────────────────────────────┐
│          Emulator Session            │
│  Canvas • Audio • Input • Timing     │
└──────────────────┬───────────────────┘
                   │  WebAssembly
                   ▼
┌──────────────────────────────────────┐
│     WASM bindings (Emscripten)       │
└──────────────────┬───────────────────┘
                   ▼
┌──────────────────────────────────────┐
│          Emulator interface          │
└──────────────────┬───────────────────┘
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
   ┌───────┐  ┌─────────┐  ┌──────────┐
   │CHIP-8 │  │Atari2600│  │ Game Boy │
   └───────┘  └─────────┘  └──────────┘
</code></pre>
<p>Larger systems are composed of reusable hardware components (CPU, bus, PPU, timer, input, audio, cartridge) rather than a single monolithic class. See the <a href="https://github.com/Vorpalin/emulators-collection#readme">README</a> for the detailed Game Boy and Atari 2600 diagrams.</p>
<hr>
<h2>Project structure</h2>
<pre><code class="language-text">emulators-collection/
├── .github/
│   └── workflows/                  # CI, security, release and documentation
│       ├── checks.yml
│       ├── documentation.yml
│       ├── release.yml
│       └── security.yml
├── assets/
│   └── fonts/
├── docs/                           # Hand-written wiki pages (synced to this Wiki)
├── scripts/                        # Helper scripts (wiki generation, ...)
├── src/
│   ├── wasm/
│   │   └── bindings.cc             # WebAssembly bindings
│   └── emulators/
│       ├── console/                # Complete systems (chip_8, atari2600, gameboy)
│       ├── cpu/                    # CPU cores (6507, LR35902)
│       ├── processor/              # Specialized chips
│       ├── bus/                    # Interconnects and memory mapping
│       ├── ppu/                    # Video processors
│       ├── timer/                  # Timers
│       ├── audio/                  # Audio hardware
│       ├── cartridge/              # Cartridges and mappers
│       ├── controller/             # Input devices
│       └── interrupt_controller/   # Interrupt handling
├── web/                            # React + TypeScript + Vite frontend
│   ├── public/wasm/                # Generated WebAssembly artifacts
│   └── src/                        # components, emulator session, pages, systems
├── CMakeLists.txt                  # CMake build (WebAssembly via Emscripten)
├── Dockerfile                      # Development / execution environment
├── Doxyfile                        # Doxygen configuration
├── .clang-format                   # C++ formatting rules
├── .pre-commit-config.yaml         # Code quality hooks
├── .releaserc.json                 # semantic-release configuration
├── LICENSE                         # MIT license
└── README.md
</code></pre>
<hr>
<h2>Contributing</h2>
<ul>
<li>Use <a href="https://www.conventionalcommits.org/">Conventional Commits</a> (<code>feat(gameboy): ...</code>, <code>fix(atari2600): ...</code>).</li>
<li>Run <code>pre-commit run --all-files</code> before opening a pull request.</li>
<li>The README describes <a href="https://github.com/Vorpalin/emulators-collection#-adding-a-new-emulator">how to add a new emulator</a>.</li>
</ul>
<p>ROMs are not distributed with this project. Only use ROMs you own or have permission to use.</p></body></html><!--EndFragment-->
</body>
</html># Emulators Collection

Welcome to the **Emulators Collection** Wiki.

Emulators Collection is a modular collection of classic computer and video game system emulators written in **C++20** and compiled to **WebAssembly**. The emulator cores are independent from the browser and expose a common interface; a **React + TypeScript + Vite** frontend connects them to the browser for video, audio, input and ROM loading.

> **One emulator architecture — multiple systems — one browser interface.**

**[[▶ Play in the browser](https://vorpalin.github.io/emulators-collection/)](https://vorpalin.github.io/emulators-collection/)** · [[Repository](https://github.com/Vorpalin/emulators-collection)](https://github.com/Vorpalin/emulators-collection) · [[README](https://github.com/Vorpalin/emulators-collection#readme)](https://github.com/Vorpalin/emulators-collection#readme)

---

## Supported systems

| System | Status | Hardware / Features |
| --- | :---: | --- |
| [[CHIP-8](https://claude.ai/chat/ba2983fb-6376-4914-8158-999af6678d5a#chip-8--super-chip-48)](#chip-8--super-chip-48) | Available | CHIP-8 interpreter, 64×32 display |
| [[Super-CHIP 48](https://claude.ai/chat/ba2983fb-6376-4914-8158-999af6678d5a#chip-8--super-chip-48)](#chip-8--super-chip-48) | Available | Extended instruction set, 128×64 display |
| [[Atari 2600](https://claude.ai/chat/ba2983fb-6376-4914-8158-999af6678d5a#atari-2600)](#atari-2600) | Available | MOS 6507, MOS 6532 RIOT, TIA, cartridges |
| [[Game Boy](https://claude.ai/chat/ba2983fb-6376-4914-8158-999af6678d5a#game-boy)](#game-boy) | Available | Sharp LR35902, PPU, timer, joypad, cartridges |

### CHIP-8 & Super-CHIP 48

Interpreter for CHIP-8 programs, including the Super-CHIP 48 extensions.

- 64×32 display (CHIP-8) and 128×64 extended display (Super-CHIP 48)
- Extended instruction set
- Keypad input and timers

### Atari 2600

Hardware-oriented emulation of the Atari 2600, built from separate components:

- **MOS 6507** CPU (`CPU65`)
- **TIA** — Television Interface Adapter (`TIA1A`)
- **RIOT** — MOS 6532 (RAM, I/O and timer)
- **Cartridge** memory mapping
- **System bus** (`Atari2600Bus`)

### Game Boy

Game Boy emulation split into hardware components:

- **Sharp LR35902** CPU
- **GameBoyPPU** — pixel processing unit
- **GameBoyTimer** — hardware timer
- Joypad and cartridge
- **System bus** (`GameBoyBus`)

---

## Documentation

| Page | Content |
| --- | --- |
| [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) | Entry point for all generated API documentation |
| [[C++ API](https://claude.ai/chat/API/API)](API/API) | Emulator cores, generated with Doxygen |
| [[Web API](https://claude.ai/chat/Web/Web-API)](Web/Web-API) | React / TypeScript frontend, generated with TypeDoc |

The API pages are regenerated automatically on every push to `main` that touches the source code. Do not edit them by hand.

---

## Architecture overview

The project is split into three layers. The C++ emulator never depends on the web application: the browser is only one possible frontend.

```text
┌──────────────────────────────────────┐
│             React / Vite             │
│             Web frontend             │
└──────────────────┬───────────────────┘
                   │  TypeScript
                   ▼
┌──────────────────────────────────────┐
│          Emulator Session            │
│  Canvas • Audio • Input • Timing     │
└──────────────────┬───────────────────┘
                   │  WebAssembly
                   ▼
┌──────────────────────────────────────┐
│     WASM bindings (Emscripten)       │
└──────────────────┬───────────────────┘
                   ▼
┌──────────────────────────────────────┐
│          Emulator interface          │
└──────────────────┬───────────────────┘
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
   ┌───────┐  ┌─────────┐  ┌──────────┐
   │CHIP-8 │  │Atari2600│  │ Game Boy │
   └───────┘  └─────────┘  └──────────┘
```

Larger systems are composed of reusable hardware components (CPU, bus, PPU, timer, input, audio, cartridge) rather than a single monolithic class. See the [[README](https://github.com/Vorpalin/emulators-collection#readme)](https://github.com/Vorpalin/emulators-collection#readme) for the detailed Game Boy and Atari 2600 diagrams.

---

## Project structure

```text
emulators-collection/
├── .github/
│   └── workflows/                  # CI, security, release and documentation
│       ├── checks.yml
│       ├── documentation.yml
│       ├── release.yml
│       └── security.yml
├── assets/
│   └── fonts/
├── docs/                           # Hand-written wiki pages (synced to this Wiki)
├── scripts/                        # Helper scripts (wiki generation, ...)
├── src/
│   ├── wasm/
│   │   └── bindings.cc             # WebAssembly bindings
│   └── emulators/
│       ├── console/                # Complete systems (chip_8, atari2600, gameboy)
│       ├── cpu/                    # CPU cores (6507, LR35902)
│       ├── processor/              # Specialized chips
│       ├── bus/                    # Interconnects and memory mapping
│       ├── ppu/                    # Video processors
│       ├── timer/                  # Timers
│       ├── audio/                  # Audio hardware
│       ├── cartridge/              # Cartridges and mappers
│       ├── controller/             # Input devices
│       └── interrupt_controller/   # Interrupt handling
├── web/                            # React + TypeScript + Vite frontend
│   ├── public/wasm/                # Generated WebAssembly artifacts
│   └── src/                        # components, emulator session, pages, systems
├── CMakeLists.txt                  # CMake build (WebAssembly via Emscripten)
├── Dockerfile                      # Development / execution environment
├── Doxyfile                        # Doxygen configuration
├── .clang-format                   # C++ formatting rules
├── .pre-commit-config.yaml         # Code quality hooks
├── .releaserc.json                 # semantic-release configuration
├── LICENSE                         # MIT license
└── README.md
```

---

## Contributing

- Use [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/) (`feat(gameboy): ...`, `fix(atari2600): ...`).
- Run `pre-commit run --all-files` before opening a pull request.
- The README describes [[how to add a new emulator](https://github.com/Vorpalin/emulators-collection#-adding-a-new-emulator)](https://github.com/Vorpalin/emulators-collection#-adding-a-new-emulator).

ROMs are not distributed with this project. Only use ROMs you own or have permission to use.