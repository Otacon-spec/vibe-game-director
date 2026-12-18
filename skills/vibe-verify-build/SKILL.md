---
name: vibe-verify-build
description: Verification contract to eliminate false 'it is ready' claims, stale windows, multi-build waste, and dangerous Git commits on large binary game assets.
---

# Vibe Verify Build — Zero "I Spoke Too Soon"

Load this skill before telling the user a change is live or ready to test.

## Evidence for this build
Report only applicable states, in everyday language. Each needs its own evidence. A later label never implies the earlier checks passed.
- **Planned** — agreed goal only.
- **Built** — produced the new runnable version. If only edited, say “edited, not built”.
- **Auto-tested** — name the check, input and actual result. Mark simulated inputs [SIMULATED]. A scripted test can run in the real engine without a human playing.
- **Visually verified** — inspected an actual frame from this version. Say exactly what it shows. Concept art is never proof.
- **Player approved** — only the creator can confirm this after trying this version. Use [PLAYED LIVE] only for an actual human play session and identify who played. Playing and approval are separate.

No invented progress, timer updates, worker counts or build numbers. State missing evidence or failures directly. Never carry approvals over to changed behavior.
Before delivery check every protected item in DESIGN.md against this build. Compare matching camera views for visuals and replay the agreed actions for behavior. For 3D verify scale and camera extremes. If anything changed unexpectedly, report it and fix within scope or ask. Never silently replace the reference. If you cannot run a check, mark it unverified.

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
After each attempt, preserve the last working build and update `STATE.md` cleanly with:
- Current phase, actual build ID, evidence, approval scope and protected-item checks
- What works right now (3 bullets max)
- Active `tuning.json` overrides
- Next recommended step
- Preserve unresolved problems, failed attempts, evidence and the last working checkpoint until resolved.
