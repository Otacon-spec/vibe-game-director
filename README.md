# Vibe Game Director

**A modular AI skill suite that puts you in the Director's chair — even if you have never coded before.**

Built for **Codex**, **Claude**, and **Antigravity** (`SKILL.md` standard), inspired by real beginner bottlenecks when building 3D/2D games with AI agents: endless voice prompt loops on lighting, losing context, fake *"it's ready"* messages, and intimidating technical jargon.

> 🌐 Free lessons, interactive labs & printable cheatsheet: **[vibeengineerit.com](https://vibeengineerit.com)**

---

## What It Solves

| Typical Vibe Coding Trap | What `vibe-game-director` Does Instead |
| --- | --- |
| *"Godot vs Unreal vs Unity?"* — beginners don't know | Asks for **look & feel** first (2D arcade, stylized 3D, realistic 3D) and explains licenses in 1 sentence |
| 45 minutes prompting a light or dust particles | Builds a tiny **F1 Tuning Panel** (5–6 live sliders saved to `tuning.json`) + native editor keys (`F8`) |
| AI says *"it's open and ready"* when the window is stale | Enforces a **Verification Contract** (single build target, visible build #, real visual/test proof) |
| Overdesigning 2D art before any gameplay exists | Guides a **5-Phase Workflow** (10-min Vision → Playable Greybox → Tuning Panel → Atmosphere → Expansion) |
| Scary gamedev jargon (*Ambient Occlusion, Falloff, IK*) | Uses **plain everyday words**, illustrates visually often, and links a printable A4 visual cheatsheet |

---

## Included Skills (7 Modular Skills)

### Start Here (Conversational — 1 Question at a Time)
- **`skills/start-here-first-time`** — First game ever: picks look & feel before naming engines, explains publishing/royalties simply (Browser/Godot free, Unreal 5% over $1M, etc.), and walks through setup.
- **`skills/start-here-second-game`** — Fast track when your environment is already ready: detects installed tools, asks 2 quick questions, jumps straight into Phase 1.

### Core Workflow & Modules
- **`skills/vibe-game-director`** *(Core)* — 5-phase state machine with human decision gates, per-turn micro-algorithm (tiered questions, Parking Lot for out-of-phase ideas, anti-swarm guardrails, plain language + visual illustrations).
- **`skills/vibe-env-setup`** — Guided setup: checks OS/disk/tools, automates CLI installs, opens official browser pages for logins/downloads (never asks for passwords in chat), and verifies launch.
- **`skills/vibe-tuning-panel`** — Minimal in-game `F1` slider panel + `tuning.json` with precedence rules so the AI never overwrites your manual tweaks.
- **`skills/vibe-verify-build`** — Zero *"I spoke too soon"*: single build target, visible build stamp, screenshot/test proof, safe checkpoints for binary UE5/Blender assets.
- **`skills/vibe-visual-vocab`** — Plain-language translation + printable visual cheatsheet.

---

## Printable Visual Gamedev Cheatsheet

Don't memorize jargon — print the 1-page A4 sheet with labeled diagrams and red arrows pointing right at what each term means:

👉 **[Open & Print the Visual Cheatsheet (EN / IT)](https://vibeengineerit.com/cheatsheet-gamedev.html)**

![Visual Gamedev Cheatsheet Preview](assets/cheatsheet-preview.png)

---

## 10-Second Install

Clone this repo and copy the folders inside `skills/` into your AI agent's skills directory:

```bash
git clone https://github.com/Otacon-spec/vibe-game-director.git
```

- **Codex / Claude Code:** copy `skills/*` into `~/.codex/skills/` or `~/.claude/skills/` (or `.agents/skills/` inside your project).
- **Start a new chat** and run:
  - `/start-here-first-time` *(first game — full guided setup)*
  - `/start-here-second-game` *(returning — jump straight to building)*

---

## Learn More

- **Full free curriculum & interactive labs:** [https://vibeengineerit.com](https://vibeengineerit.com)
- **Interactive Token & Context Lab:** [https://vibeengineerit.com/laboratorio-token-contesto.html](https://vibeengineerit.com/laboratorio-token-contesto.html)
- **License:** MIT
