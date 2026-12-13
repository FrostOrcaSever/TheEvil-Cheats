# TheEvil‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-4f46e5?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-9333ea?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-2563eb?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-65a30d?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-7c3aed?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Capabilities](#key-capabilities)
3. [Getting Started Quickly](#getting-started-quickly)
4. [Configuration Guide](#configuration-guide)
5. [Supported Platforms & Environments](#supported-platforms--environments)
6. [Frequently Asked Questions](#frequently-asked-questions)
7. [How to Contribute](#how-to-contribute)
8. [Legal Notice & Licensing](#legal-notice--licensing)

---

## Project Overview

**TheEvil‑Cheats** is a modular, open‑source toolkit designed for developers, researchers, and hobbyists who need a flexible foundation for creating automated assistance scripts for a wide variety of interactive applications. The repository provides a clean, well‑documented codebase that emphasizes extensibility, maintainability, and cross‑platform compatibility.

The core philosophy behind the project is **separation of concerns**: every feature lives in its own self‑contained module, configuration is handled through declarative files, and the runtime engine orchestrates everything through a simple event‑driven pipeline. By keeping the architecture lightweight, the library can be embedded in larger projects without imposing heavy dependencies or runtime overhead.

> **Note:** This project is intended for educational purposes, research, and legitimate automation scenarios. Users are expected to respect the terms of service and legal constraints of any software they interact with.

---

## Key Capabilities

| Category | Description | Why it matters |
|----------|-------------|----------------|
| **Modular Architecture** | Each functional block (input simulation, screen analysis, network monitoring, etc.) is a separate crate / package. | Allows you to pick only the pieces you need, reducing binary size and attack surface. |
| **Cross‑Platform Core** | The engine runs on Windows, macOS, and major Linux distributions out of the box. | No need to maintain separate codebases for each OS. |
| **Pluggable Input Layer** | Supports keyboard, mouse, and game‑controller emulation through a unified API. | Write one script and have it work with any supported device. |
| **Screen & Vision Utilities** | Built‑in image matching, OCR integration, and region‑based pixel analysis. | Enables robust detection of UI elements without manual pixel hunting. |
| **Network Hooking** | Optional packet capture and pattern matching utilities (based on libpcap / WinPcap). | Useful for synchronizing actions with network events. |
| **Scripting Interface** | Native support for Lua, Python, and a custom DSL for quick prototyping. | Choose the language you are most comfortable with. |
| **Extensive Logging** | Structured JSON logs, rotating file support, and optional remote telemetry. | Simplifies debugging and post‑mortem analysis. |
| **Safety Mechanisms** | Built‑in watchdog timers, anti‑loop detection, and a sandboxed execution mode. | Prevents runaway scripts from consuming resources or causing unintended behavior. |

---

## Getting Started Quickly

Below is a step‑by‑step guide that walks you through cloning the repository, building the core library, and running a simple “Hello World” automation script.

### Prerequisites

| Tool | Minimum Version | Installation Hint |
|------|-----------------|-------------------|
| **Git** | 2.30+ | `git clone https://github.com/your‑org/TheEvil-Cheats.git` |
| **Rust** (for the core engine) | 1.70+ | Follow the official instructions at <https://rustup.rs> |
| **Python** (optional, for scripting) | 3.9+ | `python -m venv .venv && source .venv/bin/activate` |
| **Lua** (optional) | 5.4+ | Use your package manager (`apt`, `brew`, `choco`). |
| **CMake** | 3.20+ | Required for native bindings on Windows/macOS. |

> **Tip:** If you only need the pre‑compiled binaries, you can skip the build steps and jump directly to the *Running a Script* section.

### Clone & Build

```bash
# 1. Clone the repository
git clone https://github.com/your-org/TheEvil-Cheats.git
cd TheEvil-Cheats

# 2. Build the core engine (release mode)
cargo build --release

# 3. (Optional) Build the Python bindings
cd bindings/python
python -m pip install -e .
```

The compiled binary will be located at `target/release/theevil-cheats`.

### Running a Script

Create a file called `example.lua` in the repository root with the following content:

```lua
-- Simple demonstration: Move the mouse to the center of the primary monitor,
-- wait two seconds, then type "Hello, world!" followed by an ENTER key.

local screen = require("screen")
local input = require("input")
local time = require("time")

local width, height = screen:get_primary_resolution()
input:move_mouse(width/2, height/2)
time:sleep(2000) -- milliseconds
input:type_text("Hello, world!")
input:press_key("enter")
```

Now execute the script using the engine:

```bash
./target/release/theevil-cheats run example.lua
```

You should see the cursor glide to the middle of the screen, pause, and then type the message into the active window.

---

## Configuration Guide

The toolkit uses a hierarchical, JSON‑compatible configuration format (`config.yaml` by default). All options are optional; omitted values fall back to sensible defaults.

### Sample Configuration

```yaml
engine:
 log_level: "info" # debug | info | warn | error
 log_file: "logs/engine.log"
 max_threads: 4

input:
 mouse_speed: 0.8 # 0.0 (slow) → 1.0 (fast)
 key_delay_ms: 15 # Delay between simulated keystrokes

vision:
 ocr_engine: "tesseract"
 match_threshold: 0.85 # 0.0 → 1.0 (higher = stricter)

network:
 capture_enabled: true
 filter:
    - "tcp port 443"
    - "udp"

scripting:
 default_language: "lua" # lua | python | dsl
 sandbox: true # Run scripts in an isolated environment
```

### Loading the Configuration

The engine automatically looks for `config.yaml` in the current working directory. To use a custom file, pass the `--config` flag:

```bash
theevil-cheats --config custom_config.yaml run script.py
```

### Overriding at Runtime

Individual settings can be overridden on the command line, which is handy for CI pipelines or temporary experiments:

```bash
theevil-cheats \
 --log-level debug \
 --max-threads 8 \
 run my_script.dsl
```

### Extending the Configuration

If you create a new module (e.g., a custom hardware interface), you can add a top‑level key to the configuration file. The engine will deserialize unknown keys into a generic map, which your module can query at initialization.

```yaml
my_custom_hardware:
 device_id: "0xABCD1234"
 polling_interval_ms: 250
```

---

## Supported Platforms & Environments

| Operating System | Minimum Version | Tested Build Tools | Remarks |
|------------------|-----------------|--------------------|---------|
| **Windows** | 10 (1809) | MSVC 2019+, CMake | Full input & vision stack available. |
| **macOS** | 12 (Monterey) | Xcode 14+, CMake | Requires `brew` for some optional dependencies. |
| **Linux** | Ubuntu 20.04, Fedora 34 | GCC 11+, CMake | Headless operation supported via virtual frame buffers. |
| **WSL2** | Ubuntu 22.04 | Same as Linux | Input emulation works through the Windows host. |
| **Docker** | Any (Linux base) | Docker 20.10+ | Official images provide a sandboxed runtime. |

### Runtime Requirements

| Component | Minimum Requirement | Optional Enhancements |
|-----------|---------------------|-----------------------|
| **Graphics** | Any GPU supporting OpenGL 3.2 (for vision modules) | CUDA / OpenCL for accelerated image processing. |
| **Audio** | None (audio is not used by the core) | Optional sound‑feedback module can use PortAudio. |
| **Network** | libpcap / WinPcap installed for packet capture | Wireshark‑compatible filters for advanced monitoring. |
| **Python** | 3.9+ (if using Python scripts) | `numpy`, `opencv-python`, `pytesseract` for richer analysis. |
| **Lua** | 5.4+ | `luarocks` packages for extended libraries. |

---
