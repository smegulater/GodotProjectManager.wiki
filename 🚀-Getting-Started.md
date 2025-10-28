This guide helps you install Godot Project Manager (GPM), create your first project, and manage your Godot engine versions.



## 📦 Installing GPM

### Prerequisites
Before installing GPM, ensure you have the following:
- Node.js 18+ (includes npm)
- Git (optional but recommended for version control)

You can install GPM globally using npm:
``` bash
npm install -g godot-project-manager
```

Alternatively, if you don’t want to install it globally, you can use npx to run it directly:
``` bash
npx gpm new
```

To verify GPM is installed, run:
``` bash
gpm --version
```

## 🧱 Creating a New Project

Run the interactive project creation wizard - this will create a project folder in the working directory:
``` bash
gpm new
```

You’ll be prompted to choose:

| Option | Description |
|--------|-------------|
| **Project Name** | The name and folder for your new project. |
| **Project Description** | The name and folder for your new project. |
| **Template Type** | Choose between 2D or 3D. |
| **Language** | Select GDScript or Mono (C#). |
| **Godot Version** | GPM will automatically install the required version if not already available. |
| **Git Setup** | Optionally initialize Git and enable Git LFS for large binary assets. |

After creation, your project will have a consistent structure similar to:

``` css
my-godot-project/
├── project/
│   ├── project.godot
│   ├── src/
│   ├── scenes/
│   ├── assets/
│   ├── tests/
│   └── addons/
├── build/
├── scripts/
└── gpm.json
```

You can then open your project directly in Godot or run it using GPM.

## ▶️ Running the Project

Once inside your project directory, launch the project in the editor using:
``` bash
gpm run
```

Open the Godot editor without opening a project using:
``` bash
gpm run editor
```

To execute automated tests (if available):
``` bash
gpm run test
```

## ⚙️ Engine Management

GPM automatically installs and manages multiple versions of the Godot engine.
Engines are cached locally, so you can switch projects or versions instantly.

### Engine Storage Locations

**Unix/macOS: **

``` bash
~/.gpm/engines
```

**Windows: **

``` pwsh
%USERPROFILE%/.gpm/engines
```

### Setting a Specific Version

Each project tracks its engine in .gpmrc.
To switch the version manually:
``` bash
gpm use <version>
gpm use 4.3.1
```

If that version isn’t already installed, GPM will automatically download and cache it.

### Listing Installed Engines
``` bash
gpm engine list
```

### Installing a New Engine Version

You can manually install a specific version with:
``` bash
gpm engine install --new
```

Or install the Mono (C#) variant with:
``` bash
gpm engine install --new --mono
```

### Uninstalling Engines

You can remove one or more installed engines with the following command:
``` bash
gpm engine uninstall
```

---

## 💡 Summary

You now have GPM installed, created your first project, and know how to manage engine versions.
From here, explore available commands and configuration options in the next section.

Next → [Commands](https://github.com/smegulater/GodotProjectManager/wiki/Commands)