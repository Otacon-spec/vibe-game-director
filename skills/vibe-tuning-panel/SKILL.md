---
name: vibe-tuning-panel
description: Phase 2 module for building a minimal in-game Director Panel (5-6 live sliders + tuning.json) and teaching native editor shortcuts so non-developers can fine-tune lighting, camera, and movement in seconds instead of endless prompt loops.
---

# Vibe Tuning Panel — Stop Prompting Sliders

Load this skill in **Phase 2** (or whenever the user starts spending multiple prompts tweaking continuous visual/feel values like brightness, fog, speed, or camera distance).

**Core Vibe Engineering principle:**
> Never spend 45 minutes prompting continuous values. Build a tiny control panel once, let the human dial in the exact look in 5 seconds, and save those values to a file the AI respects.

For a standalone browser file without file access, use local browser storage for the same settings instead of tuning.json throughout. Explain where values live, handle unavailable storage honestly, and verify by reloading.

## Keep v1 minimal (avoid over-engineering!)
Do **NOT** build a giant custom 3D editor from scratch. Build ONLY:
1. **A `tuning.json` file** at the project root holding **5–6 scalar parameters** with safe min/max ranges and defaults, e.g.:
   ```json
   {
     "moveSpeed": 420,
     "cameraDistance": 320,
     "lightIntensity": 2.4,
     "fogDensity": 0.04,
     "dustAmount": 25,
     "_updatedBy": "human",
     "_updatedAt": "2026-12-18T15:00:00Z"
   }
   ```
2. **A lightweight toggleable overlay (`F1` or `Tab`)** with:
   - Those 5–6 live sliders (updating the game immediately, zero rebuild!).
   - **Reset to defaults** button.
   - **Save (`tuning.json`)** button.

## Let the player experiment
- Capture the current values when opening the panel. **Before / After** temporarily switches between that snapshot and the live preview, keeping the camera and scene fixed. Never save a comparison by accident.
- **Undo** reverses the last adjustment. **Reset** previews defaults and can itself be undone. **Save preset** keeps a named copy. Confirm overwrites, load a preset as a preview and persist active settings only on explicit Save. Keep approved values and presets intact on cancel or write failure.
- Pause gameplay input while open. F1, Escape, × and a click outside close it without passing the click to gameplay. Offer Save or Discard if there are unsaved changes. Restore focus and mouse capture where supported.
- Test comparison, undo, reset, preset recall, cancel, close and reopening after restart. Mark unsupported or untested controls honestly. When the player changes one value, point to the visible effect and optionally teach its name in one line.

## Precedence rule (so AI never overwrites human tweaks)
- Whenever the game starts, it loads `tuning.json` on top of code defaults.
- Before editing code or scenes, the AI **must read `tuning.json`**. If `_updatedBy: "human"`, the AI **must NOT reset or overwrite those numbers** unless the human explicitly asks to change them.
- Verify persistence: change 1 slider → Save → close and reopen the game → confirm the saved value is still active.

## Don't reinvent native 3D editor controls!
For moving or rotating 3D objects/NPCs in **Unreal Engine** (or Godot/Unity), do NOT waste an hour coding a custom raycast gizmo in Blueprint. Instead, show the human a **3-key visual cheat card**:
- **Unreal Play-in-Editor:** press **`F8`** (Eject from character) → click any object → **`W`** (Move) / **`E`** (Rotate) / **`R`** (Scale) → **`F8`** to jump back into the game.
- **Browser / custom engine:** a simple click-to-inspect overlay showing the clicked object's name and position is fine because it takes <20 lines of code.
