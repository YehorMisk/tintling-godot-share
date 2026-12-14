# tintling-godot-share

Tintling: a 2D platformer, ported 1:1 from a canvas/JavaScript version to Godot 4.7 (GDScript, Mobile/Vulkan renderer). Runs fully offline.

## Contents

| Path | Description |
|---|---|
| [`tintling-godot/`](tintling-godot) | The project, unpacked (browse the code online) |
| [`tintling-godot.zip`](tintling-godot.zip) | The same as a ZIP for download |

The Godot project itself is in [`tintling-godot/tintling-combined`](tintling-godot/tintling-combined). Its [README](tintling-godot/tintling-combined/README.md) lists the controls, the files and the debug flags. The ZIP contains only the source files (no `.git`, `.idea` or build output).

## How to run the game

### 1. Install Godot

Download **Godot 4.7** (the standard version, no .NET needed) from <https://godotengine.org/download>. It is a single executable, there is nothing to install: unpack it and remember where it is.

### 2. Get the project

Download and unpack the ZIP:

```bash
unzip tintling-godot.zip -d tintling-godot
cd tintling-godot/tintling-combined
```

or clone this repository:

```bash
git clone https://github.com/YehorMisk/tintling-godot-share.git
cd tintling-godot-share/tintling-godot/tintling-combined
```

### 3. Start it (pick one)

**Option A: from the command line.** Replace the path with your Godot executable:

```bash
/path/to/Godot_v4.7-stable_linux.x86_64 --path .
```

**Option B: with the editor.** Start Godot, click *Import*, choose `project.godot` in the `tintling-combined` folder, then press **F5** (Run).

**Option C: with the script.** `./run.sh` starts the game. It uses a default Godot path, so set your own first:

```bash
GODOT=/path/to/your/godot ./run.sh
```

The first start imports the project files, which takes a few seconds.

### 4. Controls (short)

| Key | Action |
|---|---|
| E | Heal |
| Q | Character ability |
| K / right click | Strong attack |
| Enter | Skip the prologue |
| F11 or Alt+Enter | Fullscreen |

All controls and debug flags are in the [project README](tintling-godot/tintling-combined/README.md).

## Common problems

| Problem | Fix |
|---|---|
| Window stays black or crashes at start | The game needs Vulkan. Update the graphics driver |
| Scripts or the logo are missing | Run the import once: `godot --headless --path . --import`, then start again |
| `./run.sh: Permission denied` | `chmod +x run.sh` |
