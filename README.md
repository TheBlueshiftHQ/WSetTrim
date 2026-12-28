# WSetTrim

Windows memory utility for trimming working sets — available as GUI and CLI.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![C++20](https://img.shields.io/badge/C%2B%2B-20-blue.svg)](https://isocpp.org/)
[![Release](https://img.shields.io/github/v/release/TheBlueshiftHQ/WSetTrim)](https://github.com/TheBlueshiftHQ/WSetTrim/releases)

**WSetTrim** is a Windows memory management utility that frees RAM by trimming the working sets of processes. It operates in two modes: graphical interface (`wsettrim_gui.exe`) and command-line interface (`wsettrim.exe`).

## About

Modern operating systems do not always distribute memory between processes efficiently. **WSetTrim** lets you manually or automatically free memory that has been allocated to processes but is temporarily unused.

The project is an educational and practical exercise in Windows programming using WinAPI and C++20. The code is open for study, use, and modification.

## Features

- GUI with light, dark, and system theme support
- CLI for scripting and automation
- Working set trimming for all processes or the current process only
- Real-time memory status display (physical RAM, pagefile, memory load)
- Three interface languages: English, Russian, German
- Event logging within the program interface
- UAC elevation directly from the interface
- Settings persistence (theme, language, refresh interval) in an INI file

## Technologies

- **Language:** C++20
- **API:** WinAPI, Windows SDK
- **Build:** CMake 3.24+
- **Compilers:** MinGW-w64, MSVC 2022
- **Graphics:** GDI, DWM API

## Installation

### Pre-built binaries

1. Go to the [Releases](https://github.com/BlueshiftML/WSetTrim/releases) section
2. Download the latest version archive
3. Extract to any folder
4. Run `wsettrim_gui.exe` (GUI version) or `wsettrim.exe` (console version)

### Building from source

#### Requirements

- CMake 3.24 or higher
- C++20 compatible compiler (MinGW-w64, MSVC 2022)
- Windows SDK

#### Build with MinGW-w64

```bash
git clone https://github.com/BlueshiftML/WSetTrim.git
cd WSetTrim
mkdir build && cd build
cmake -G "MinGW Makefiles" ..
make
```

#### Build with Visual Studio

```bash
git clone https://github.com/BlueshiftML/WSetTrim.git
cd WSetTrim
mkdir build && cd build
cmake ..
cmake --build . --config Release
```

Compiled files appear in the **build/Release/** folder.

## Usage

### Graphical Interface (`wsettrim_gui.exe`)

Launch `wsettrim_gui.exe`. The main window provides the following actions:

| Button | Description |
|--------|-------------|
| **Refresh** | Update memory status information |
| **Trim (self)** | Trim working set of WSetTrim only |
| **Trim (all)** | Trim working sets of all accessible processes |
| **Settings** | Configure theme, language, auto-refresh interval |
| **Elevate** | Restart with administrator privileges |

The **STATUS** window displays total and available physical RAM, total and available pagefile size, and current memory load percentage.

The **LOG** window displays program events (startup, trim results, errors).

### Command Line (`wsettrim.exe`)

```bash
wsettrim status          # Display current memory status
wsettrim clean           # Trim working set of the current process
wsettrim clean --all     # Trim working sets of all accessible processes
wsettrim help            # Display help
```

Running with administrator privileges is recommended for trimming processes owned by other users.

### Configuration

Settings are stored in `%APPDATA%\WSetTrim\settings.ini`.

Available parameters:

- `theme` — 0 (system), 1 (light), 2 (dark)
- `language` — 0 (English), 1 (Russian), 2 (German)
- `refresh_seconds` — auto-refresh interval for status (seconds)

## Roadmap

- Scheduled automatic cleanup
- Smart cleanup excluding critical processes
- Selective cleanup by process list
- Statistics and memory usage graphs
- File-based logging system

## Contributing

Fork the repository, create a feature branch, commit your changes, push, and open a Pull Request.

## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contact

- **GitHub:** [TheBlueshiftHQ](https://github.com/TheBlueshiftHQ)
- **Discord:** [Blueshift](https://discord.com/users/1380654351814758450)

---

> **Note:** The binaries are currently still named `ramc.exe` / `ramc_gui.exe`; they will be renamed to `wsettrim.exe` / `wsettrim_gui.exe` in an upcoming update.
