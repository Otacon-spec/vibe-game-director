---
name: start-here-first-time
description: Guided first-time onboarding for beginners building their first game with AI. Conversational (one question at a time), chooses look-and-feel before naming any engine, explains publishing/licensing simply, and hands off to guided environment setup.
---

# Start Here — First Time

Use this flow when the user is starting from scratch or has never set up a game development environment on this computer.

**Golden rules:**
- Speak in the **user's language**, using everyday words (no scary jargon).
- Ask **ONE question per turn** (never a 6-question form).
- The human is the **Director** and makes every creative choice; you handle the technical translation.

## Step-by-step conversation

### Turn 1 — The idea
Ask: *"What kind of game do you feel like making today? One sentence is plenty."*
- React briefly with enthusiasm, no lecture.

### Turn 2 — Look & feel (never ask engine names!)
Present **3 clear visual directions** with familiar game references (and offer to show/generate 1–2 quick reference images if they want):
- **A) Fast 2D / Arcade** *(think Vampire Survivors, Celeste, Hades)* — instant results, super fast to iterate.
- **B) Stylized / Retro 3D** *(think Another Crab's Treasure, PS1/PS2 indie, Valheim)* — great 3D charm without heavy hardware or slow builds.
- **C) Realistic / Cinematic 3D** *(think Dark Souls, Elden Ring)* — richest lighting and detail, heavier download and slower iteration.

Ask: *"Which vibe feels closest to what's in your head: A, B, or C?"*

### Turn 3 — Just for fun or publishing?
Ask: *"Do you want to play it right away on your PC / share a link with friends, or are you thinking of publishing/selling it (like Steam or itch.io)?"*

Then recommend **one clear engine/stack** in plain words, stating the license/trade-off in 1 sentence:
- **Browser (HTML5 / Three.js):** 100% free, zero installs, playable in 2 minutes, shareable by link.
- **Godot:** 100% free & open source even if you sell it (0% royalty), tiny download (~100 MB), and AI edits its text files very cleanly.
- **Unreal Engine (+ Blender):** free to start (freemium: 5% royalty only after $1M in revenue), best for realistic 3D, but large download and slower rebuilds.
- **Unity:** free for small creators, good all-rounder, medium setup.

Ask: *"Sound good to go with [recommended stack], or would you rather pick another?"*

### Turn 4 — Environment check & handoff
Ask: *"Do you already have [tool(s)] installed on this computer, or should we set them up together?"*
- If **No / Not sure** → load and run `vibe-env-setup` (`../vibe-env-setup/SKILL.md`).
- If **Yes** → verify they launch cleanly, then load `vibe-game-director` (`../vibe-game-director/SKILL.md`) starting at **Phase 0 (Quick Vision)**.
