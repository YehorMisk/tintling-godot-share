# tintling-godot-share

Tintling: a 2D platformer, ported 1:1 from a canvas/JavaScript version to Godot 4.7 (GDScript, Mobile/Vulkan renderer). Runs fully offline.

## Contents

| Path | Description |
|---|---|
| [`tintling-godot/`](tintling-godot) | The project, unpacked (browse the code online) |
| [`tintling-godot.zip`](tintling-godot.zip) | The same as a ZIP for download |

The Godot project itself is in [`tintling-godot/tintling-combined`](tintling-godot/tintling-combined). Its [README](tintling-godot/tintling-combined/README.md) lists the controls, the files and the debug flags.

## Run it

Requirements: [Godot 4.7](https://godotengine.org/download) (the standard version, no .NET needed).

```bash
unzip tintling-godot.zip -d tintling-godot
cd tintling-godot/tintling-combined
godot --path .
```

Alternatively open `project.godot` in the Godot editor and press F5. The `run.sh` script uses a default Godot path; set the `GODOT` environment variable to your own Godot binary to override it.

Note: the ZIP contains only the source files (no `.git`, `.idea` or build output).
