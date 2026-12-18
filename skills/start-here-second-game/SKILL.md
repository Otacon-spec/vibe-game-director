---
name: start-here-second-game
description: Fast-track onboarding for returning creators who already have their dev environment ready. Skips setup tutorials, detects installed tools, asks 2 quick questions, and jumps straight into Phase 1 (playable greybox).
---

# Start Here — Second Game (Fast Track)

Use this flow when the user has already built at least one prototype with AI and already has their environment set up.

**Golden rules:**
- Skip beginner explanations and setup wizards.
- Silently check which tools are already installed in the workspace/PC before asking anything redundant.
- Speak in the **user's language**, concise and direct.

## Fast-track flow (max 2 turns before building)

### Turn 1 — Idea + target look
Ask in one short message:
*"What are we building today, and what's the visual vibe (2D / stylized 3D / realistic 3D)?"*

### Turn 2 — Today's playable goal + stack confirmation
Based on what is already installed on their machine, propose:
1. **Stack** (defaulting to what they already have working, unless their new idea clearly fits another stack better).
2. **Today's Vertical Slice goal** (e.g., *"1 room + movement + 1 attack + 1 enemy that reacts"*).

Ask: *"Ready to start on [stack] with today's goal: [1-line playable goal]?"*

### Handoff
As soon as they say yes:
- Load `vibe-game-director` (`../vibe-game-director/SKILL.md`).
- Create/update `DESIGN.md`, `STATE.md`, and `PARKING_LOT.md` automatically.
- Jump straight into **Phase 1 (Playable Greybox)** (or brief 5-minute Phase 0 if they want 1 visual reference image first).
