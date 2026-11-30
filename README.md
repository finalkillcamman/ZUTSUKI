# ZUTSUKI! - Samurai Bonk's Adventure: Road to the Castle

A Japanese-inspired 3D action obstacle adventure prototype built with Godot 4.

## Run in Godot

1. Install Godot 4.2.2 Standard.
2. Import this repository's `project.godot`.
3. Press F5 to run the game.

## Controls

- **WASD / Arrow keys:** Move
- **Space:** Headbutt / bonk
- **Shift:** Dash
- **F1:** Open live developer settings
- **R:** Restart run

## Windows build

A Windows x86_64 export is configured in `export_presets.cfg`.

Every push to `main`, every version tag beginning with `v`, and manual workflow dispatch runs the Windows export workflow. When it succeeds, download **ZUTSUKI-Windows-x86_64** from the workflow run's **Artifacts** section on GitHub.

The artifact is a ZIP containing the Windows executable and its exported game data. Extract the ZIP before launching `ZUTSUKI.exe`.

## Prototype status

This is a procedural Godot prototype. The samurai currently uses a 2D billboard image in the 3D scene, with a procedural placeholder if the artwork is missing. Fully rigged 3D characters, audio, and final scenery are still future production work. The Windows export workflow packages the current project; it does not turn placeholder assets into finished art.
