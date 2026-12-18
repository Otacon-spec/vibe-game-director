# Vibe Game Director

**Make your first game with AI — in plain English, even if you have never written a line of code.**

A small set of instruction files ("skills") for **Codex**, **Claude**, and **Antigravity** that turns your AI coding assistant into a patient game-making partner. It asks you the right questions one at a time, shows you pictures instead of throwing scary tech words at you, and stops the most common time-wasters when making games with AI.

---

## Why this exists

When you try to make a game with AI from scratch, the same frustrating things happen over and over:

| Common frustration | What Vibe Game Director does instead |
| --- | --- |
| *"Should I use Godot, Unity, or Unreal?"* — no idea | Shows you **visual styles** first (2D arcade, stylized 3D, realistic 3D) and explains the cost/license in 1 sentence |
| Spending 45 minutes telling the AI *"a bit brighter... no, less fog..."* | Adds a simple **F1 slider menu** inside your game so you can drag sliders yourself in 5 seconds and save |
| The AI says *"it's ready!"* while you're still looking at an old window | Puts a tiny **Build #** number in the corner of the screen and forces the AI to check its own work before saying "done" |
| Spending hours on pretty art before the character can even move | Guides you through **5 simple steps**: quick idea → playable box test → sliders → look & feel → extras |
| Confusing jargon (*Ambient Occlusion, Context Window, Falloff, IK*) | Speaks in **everyday English**, uses diagrams with red arrows, and gives you a printable 2-page PDF cheat sheet |

---

## Printable Visual Cheat Sheets (2 PDFs — A4 Ready)

No scary jargon to memorize — keep these two printable 2-page PDFs next to your keyboard:

### 1. The 8-Step Workflow Algorithm (How to build without getting stuck)
Plan your vision & docs → set up Git & engine → greybox first → small steps with build proof → F1 sliders → **fresh chat reset when stuck** → screenshots & parking lot → polish & ship.

👉 **[Download the Workflow Cheat Sheet PDF (`vibe-game-workflow-cheatsheet.pdf`)](assets/vibe-game-workflow-cheatsheet.pdf)**

[![Visual Workflow Cheat Sheet Preview — The Vibe Game Director Loop](assets/workflow-preview.png)](assets/vibe-game-workflow-cheatsheet.pdf)

### 2. From Beginner to Pro — 12 Visual Terms (3D, Gameplay & AI Memory)
Look where the red arrow points, see what it means in plain English, and copy the exact sentence to tell your AI (lighting, combat, 3D feet, sliders, AI context window, single helper vs team of agents, localhost & save points).

👉 **[Download the Words & 3D Cheat Sheet PDF (`vibe-game-director-cheatsheet.pdf`)](assets/vibe-game-director-cheatsheet.pdf)**

[![Visual Cheat Sheet Preview — From beginner to pro](assets/cheatsheet-preview.png)](assets/vibe-game-director-cheatsheet.pdf)

---

## What's inside (7 simple skills)

### Start here (just 1 question at a time)
- **`skills/start-here-first-time`** — **Your very first game.** Helps you pick a visual style before naming any software, explains publishing costs simply (free browser games, free Godot, Unreal free until $1M revenue, etc.), and walks you through installing what you need.
- **`skills/start-here-second-game`** — **Already have your tools installed?** Checks what's on your PC, asks 2 quick questions, and jumps straight into building.

### Helper skills (loaded automatically when needed)
- **`skills/vibe-game-director`** — Keeps the project on track in 5 clear steps, saves cool "later" ideas in a side list so you don't get sidetracked, and reminds the AI to use simple words and pictures.
- **`skills/vibe-env-setup`** — Helps install the game tools on your PC, opens official download/login pages in your browser (never asks for your passwords in chat), and tests that everything launches.
- **`skills/vibe-tuning-panel`** — Builds a tiny `F1` slider menu inside your game so you can tweak speed, camera, and lights live — and saves your numbers so the AI doesn't accidentally wipe them out.
- **`skills/vibe-verify-build`** — Stops the AI from claiming *"it's updated!"* when nothing changed. Uses one game window, a visible build number, visual checks, and safe undo backups.
- **`skills/vibe-visual-vocab`** — Reminds the AI to explain things in everyday words first, draw diagrams with arrows, and point to the printable PDF cheat sheet.

---

## How to install (30 seconds)

> [!WARNING]
> **Security Warning — Be careful about Prompt Injection**
>
> **Prompt injection** is a type of attack where untrusted or poisoned AI skills hide secret instructions inside normal-looking text — for example, tricking your AI assistant into running harmful commands, stealing files, or changing settings behind your back.
>
> **Always protect yourself:**
> - Only install skills from people you trust.
> - **Read the `SKILL.md` files before installing them** — every skill in this repo is just short, plain-English text (no hidden code, no executables, no network scripts). You can read all 7 files in 2 minutes right here on GitHub.

### Steps
> **Recommended tool:** If you want a clean, beginner-friendly workspace to run Codex, Claude, and other AI coding agents with threads and project files in one place, **T3 Code** is a great choice.

1. Download or clone this repository:
   ```bash
   git clone https://github.com/Otacon-spec/vibe-game-director.git
   ```
2. Copy the folders inside `skills/` into your AI app's skills folder:
   - **Codex:** `~/.codex/skills/` (or `.agents/skills/` inside your game folder)
   - **Claude Code:** `~/.claude/skills/`
3. Open a new chat with your AI and type:
   - `/start-here-first-time` *(if this is your first game)*
   - `/start-here-second-game` *(if your game tools are already set up)*

---

## License

MIT — free to use, modify, and share.
