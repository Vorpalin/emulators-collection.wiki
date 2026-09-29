# Emulator Collection

Welcome to the **Emulator Collection** Wiki.

This project is a collection of classic video game console and computer emulators written in **C++20**[cite: 2], developed with a focus on understanding and reproducing hardware behavior behind a unified SDL2 application interface[cite: 2].

## Emulators

### CHIP-8 & Super-CHIP 48

Interpretive emulation for CHIP-8 programs, including Super-CHIP 48 extensions[cite: 1, 2].

* **Status:** Available[cite: 2]
* **Features:**
  * 128×64 extended display mode support[cite: 2]
  * Extended instruction set[cite: 2]
  * Keypad input and timers[cite: 1, 2]

### Atari 2600

Full system emulation of the Atari 2600 architecture[cite: 1, 2].

* **Status:** Available[cite: 2]
* **Hardware Components:**
  * **MOS 6507** CPU (`CPU65`)[cite: 1, 2]
  * **TIA** — Television Interface Adapter (`TIA1A`)[cite: 1, 2]
  * **RIOT** — MOS 6532 RAM, I/O, and Timer[cite: 1, 2]
  * **Cartridge** memory mapping[cite: 1, 2]
  * **System Bus** (`Atari2600Bus`)[cite: 1, 2]

### Game Boy

A Game Boy system implementation focused on cycle-accurate modular components[cite: 2].

* **Status:** In development[cite: 2]
* **Hardware Components:**
  * **Sharp LR35902** CPU[cite: 2]
  * **GameBoyPPU** pixel processing unit[cite: 2]
  * **GameBoyTimer** hardware timing[cite: 2]
  * Joypad, cartridge controllers, and system bus (`GameBoyBus`)[cite: 2]

See the [API Reference](API-Reference) for detailed C++ component documentation[cite: 1].

## Documentation

* [API Reference](API-Reference) — Automatically generated C++ Doxygen API documentation[cite: 1, 2]

## Architecture Overview

The system decoupling allows generic control of distinct hardware configurations through a uniform host application pipeline[cite: 2]:

```text
                         ┌─────────────────┐
                         │       UI        │
                         │     SDL2        │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │  GameSelector   │
                         │ ROM discovery   │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │      Game       │
                         │ ROM + Emulator  │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │    Emulator     │
                         │   Interface     │
                         └────────┬────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │             │             │
                    ▼             ▼             ▼
                ┌────────┐   ┌─────────┐   ┌─────────┐
                │ CHIP-8 │   │ Atari   │   │  Game   │
                │        │   │  2600   │   │   Boy   │
                └────────┘   └─────────┘   └─────────┘

## Project Structure

```text
emulators-collection/
├── .github/
│   └── workflows/                     # CI, security, and release workflows
│       ├── checks.yml
│       ├── release.yml
│       └── security.yml
├── assets/
│   └── fonts/                         # UI font resources
├── scripts/                           # Build and documentation helper scripts
├── src/
│   ├── main.cc                        # Application entry point
│   ├── ui/                            # SDL2 graphical user interface
│   ├── game/                          # ROM/game representations
│   ├── game_selector/                 # File scanning and emulator association
│   └── emulators/
│       ├── console/                   # Top-level emulator instances
│       ├── cpu/                       # CPU core implementations (6502/6507, LR35902)
│       ├── bus/                       # Interconnects and memory mapping
│       ├── ppu/                       # Video generation processors
│       ├── processor/                 # Coprocessors and specialized chips
│       ├── timer/                     # System timers
│       ├── audio/                     # Audio hardware processing
│       └── cartridge/                 # Memory bank controllers and mapper hardware
├── games/                             # ROM storage directory
├── .clang-format                      # Code style definitions
├── .pre-commit-config.yaml            # Code quality and linting hooks
├── .releaserc.json                    # Semantic Release configuration
├── CMakeLists.txt                     # Native CMake build definition
├── Dockerfile                         # Container development and execution environment
├── Doxyfile                           # Doxygen configuration file
├── LICENSE                            # MIT license
└── README.md                          # Repository overview
```