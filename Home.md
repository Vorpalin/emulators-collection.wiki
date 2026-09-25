# Emulator Collection

Welcome to the **Emulator Collection** Wiki.

This project is a collection of emulators written in **C++**, developed with a focus on understanding and reproducing the hardware and software behavior of classic systems.

## Emulators

### CHIP-8 / Super-CHIP

A CHIP-8 emulator with support for Super-CHIP extensions.

- CPU / virtual machine
- Display
- Timers
- Keyboard
- ROM loading

See the [CHIP-8 documentation](CHIP-8).

### Atari 2600

An Atari 2600 emulator currently under development.

The emulator is divided into several hardware components:

- **6507 CPU**
- **TIA** — Television Interface Adapter
- **RIOT** — RAM, I/O and Timer
- **Cartridge**
- **System Bus**

See the [Atari 2600 documentation](Atari-2600).

## Documentation

- [API Reference](API-Reference) — Automatically generated C++ API documentation

## Project Structure

```text
emulators-collection/
├── .github/
│   └── workflows/
│       └── ci.yml                 # GitHub Actions CI
├── .clang-format                  # C/C++ formatting rules
├── .pre-commit-config.yaml        # Pre-commit configuration
├── src/
│   ├── main.cc                    # Application entry point
│   ├── emulators/                 # Emulator implementations
│   │   ├── Chip8/
│   │   ├── Atari2600/
│   │   └── ...
│   ├── emulator_schema/           # Common emulator interface
│   ├── game/                      # Game/ROM representation
│   ├── game_selector/             # Game selection and management
│   └── UI/                        # Graphical user interface
│
├── games/                         # Local ROM collection
├── Dockerfile                     # Docker build configuration
├── CMakeLists.txt                 # Build configuration
├── LICENSE                        # MIT license
└── README.md
