# Godot Project Manager (GPM)

**GPM** is a cross-platform CLI tool for managing **Godot Engine** projects.  
It automates project creation, engine management, and build handling — similar in spirit to `npm` or `npx`, but for **Godot developers**.

> “Because starting a new Godot project should take seconds, not setup manuals.” ✨

---

## Features

### Quick Project Creation
- `gpm new` walks you through a wizard to create a 2D or 3D project.
- Automatically initializes **Git** and optional **Git LFS**.
- Creates a consistent folder structure (`src/`, `assets/`, `tests/`, etc.).
- Generates a ready-to-run `project.godot`.

### Automatic Engine Management
- Installs and caches Godot engines per version.
- Supports both **GDScript** and **Mono (C#)**.
- Cached under:
  - **Unix:** `~/.gpm/engines`
  - **Windows:** `%USERPROFILE%/.gpm/engines`

### Project Environment
- Tracks the active engine version via `.gpmrc`.
- Switch versions using:  `gpm use <version>`

### Build & Run Helpers
- Run your project: `gpm run`
- Launch editor: `gpm run editor`

### Cross-Platform
Runs on **Windows**, **macOS**, and **Linux**.

---

## Installation

Install globally using npm:
``` bash
npm install -g godot-project-manager
```

Or run it without installation using npx:
``` bash
npx gpm new
```

---

## Next Steps

[Getting Started](https://github.com/smegulater/GodotProjectManager/wiki/Getting-Started)

[Commands](https://github.com/smegulater/GodotProjectManager/wiki/Home/Commands)

[Contributing](https://github.com/smegulater/GodotProjectManager/wiki/Contributing)