# SAMURAI BONK'S ADVENTURE: ROAD TO THE CASTLE

ZUTSUKI! Godot 4 prototype with three connected playable districts.

## Import and play
1. Install Godot 4.2.2 Standard.
2. Import `project.godot`.
3. Press F5.

## Controls
- WASD / Arrow keys: movement
- Space: headbutt
- Shift: dash
- F1: developer menu
- R: restart

## Course
- Level 1 (0-160m): Bamboo Downhill, three active mystery doors in each wall.
- Level 2 (160-320m): Guard Gauntlet, five mystery doors per wall and moving giant guards.
- Level 3 (320-477m): Castle Chaos, more guards, secret side walls and golden kabuto finish.

## Features
Bonk combos and score, mystery doors, guard weak spots, 20m secret shortcuts, kabuto victory confetti, Waradaruma, saved developer settings and best time.

## Windows build
The repository includes a Windows Desktop x86_64 export preset and a GitHub Actions workflow. Push to `main` or run the workflow manually from the GitHub Actions tab. Download the resulting `ZUTSUKI-Windows-x86_64` artifact from that workflow run.

## Prototype notes
This is a procedural Godot prototype. The samurai currently uses a 2D billboard image in the 3D scene, with a procedural placeholder if the artwork is missing. Fully rigged 3D models, audio, and detailed final scenery require additional assets and implementation. Test the exported build before distributing it.
