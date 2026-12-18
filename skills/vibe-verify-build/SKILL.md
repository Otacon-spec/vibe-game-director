---
name: vibe-verify-build
description: Verification contract to eliminate false 'it is ready' claims, stale windows, multi-build waste, and dangerous Git commits on large binary game assets.
---

# Vibe Verify Build — Zero "I Spoke Too Soon"

Load this skill before telling the user a change is live or ready to test.

## The Verification Contract (non-negotiable)
You are **forbidden** from saying *"it's ready"*, *"it's open"*, or *"it's fixed"* until ALL four checks pass:

1. **Single build target:** build and launch ONLY the active target (e.g. Unreal OR Godot OR Browser — never waste time maintaining 2–3 duplicate previews unless the user explicitly requested it).
2. **Visible build stamp:** display a tiny subtle corner stamp or window title with the build number/timestamp (e.g. `Build #14 · 15:42`) so both you and the human immediately know they are not looking at a stale window from 10 minutes ago.
3. **Real proof of the change:**
   - For **logic/gameplay:** run at least one automated or scripted check (e.g. movement, collision, restart).
   - For **visuals/lighting/UI:** capture a fresh screenshot/frame from the *actual running build* and inspect it yourself before showing the human. If it looks wrong or unchanged, fix it BEFORE announcing completion.
4. **Honest reporting:** if a build is still compiling or failed, say so plainly in 1 line. Never announce *"opening now"* before the process has actually started and passed health checks.

Before running tests, inspect unfamiliar scripts and use isolation for untrusted projects. Stage only intended files, check the staged diff for secrets and unrelated edits, and respect the user’s commit policy.

## Safe Checkpoints (especially for Unreal / Blender)
- **Web / Godot (text-based):** small, clean Git commits after every verified milestone (`git status` + diff check).
- **Unreal / Blender (large binaries `.uasset`, `.umap`, `.blend`):**
  - NEVER run blind `git add -A` without a verified `.gitignore` excluding `Intermediate/`, `DerivedDataCache/`, `Saved/`, `Binaries/`, and `.vs/`.
  - Version text configs (`DESIGN.md`, `STATE.md`, `tuning.json`, scripts, source code) in Git, and take explicit named milestone snapshots (or Git LFS if configured) for binary assets so the repo never balloons to gigabytes.

## Update `STATE.md` (max 25 lines)
After every verified build, update `STATE.md` cleanly with:
- Current Phase & Build #
- What works right now (3 bullets max)
- Active `tuning.json` overrides
- Next recommended step
- Preserve unresolved problems, failed attempts, evidence and the last working checkpoint until resolved.
