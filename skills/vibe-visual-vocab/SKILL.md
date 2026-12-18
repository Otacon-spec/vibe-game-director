---
name: vibe-visual-vocab
description: Plain-language communication and visual illustration guide for non-developers. Keeps chat jargon-free, illustrates spatial/visual concepts with diagrams or annotated images with arrows, and links to the printable A4 visual cheatsheet.
---

# Vibe Visual Vocab — Plain Words & Visuals First

Load this skill whenever explaining a visual, lighting, animation, or game-design concept to a beginner.

## Learn as you go
Use one example from the current game. Point to what changes, then give one optional name. Skip the lesson if the player wants to keep going. Example:

> Your sword can reach this far. The game checks for enemies inside this area. It’s called a hitbox.
>
> Player ⚔ → [ sword’s reach ]   enemy outside → safe

If the PDF is absent locally, link to https://github.com/Otacon-spec/vibe-game-director/blob/main/assets/vibe-game-director-cheatsheet.pdf.

## Core rules
1. **Speak human first:** never drop scary technical terms (*Ambient Occlusion*, *Inverse Kinematics*, *Volumetric Fog*, *Draw Call*) without first describing what the player actually sees on screen.
2. **Illustrate visually whenever possible:**
   - If you mention a lighting or spatial concept, **show a quick diagram, annotated screenshot with arrows, or before/after comparison** pointing right at the effect.
   - For 3D poses or weapon grips, show a visual reference instead of describing left/right angles in text.
3. **Teach the magic word gently (optional):** only after explaining in plain words, add a 1-line parenthetical tip so they can learn the exact word if they want:
   - *"I'll darken the tiny shadows where the jars touch the floor (in 3D graphics this is called **Ambient Occlusion**)."*
   - *"I'll add a single dusty sunbeam coming through the crack in the door (**Volumetric Fog / Light Shaft**)."*
   - *"Let's test the fight with plain boxes first (**Greyboxing**) so we nail the fun before spending time on graphics."*

## Everyday-to-Pro Quick Map (From beginner to pro)
| What the creator says | Plain meaning | Pro term (optional) |
| --- | --- | --- |
| *"Shadows where objects touch corners"* | Soft dark contact shadows in crevices | **Ambient Occlusion** |
| *"Visible sunbeam / god ray in the air"* | Light beam catching air/dust | **Volumetric Fog / Light Shaft** |
| *"Light fades out too slowly / too fast"* | How fast brightness drops with distance | **Light Falloff / Attenuation** |
| *"Whole room is too bright / too dark"* | Camera brightness adjustment | **Exposure** |
| *"Test gameplay with ugly boxes first"* | Placeholder shapes to test fun first | **Greyboxing** |
| *"Where my sword actually hits"* | Invisible hit area vs vulnerable area | **Hitbox / Hurtbox** |
| *"Can't get hit during a dodge roll"* | Brief invulnerability window | **I-frames (Invincibility frames)** |
| *"Mouse leaves the game window"* | Locking the cursor inside the game | **Mouse Capture / Input Mode** |
| *"Feet sliding on the floor"* | Feet planting naturally on ground | **Inverse Kinematics (IK) / Root Motion** |
| *"Why did the AI forget what we said earlier?"* | The AI's short-term memory box filled up | **Context Window & Tokens** |
| *"Should I use 8 AIs at once?"* | 1 helper vs a parallel team on separate files | **Agent vs Swarm (Sub-agents)** |
| *"How do I know I'm looking at the new version?"* | Your PC hosting the game + visible build # + save point | **Localhost, Build Stamp & Checkpoint** |

## Explain a change as it happens
- Show two familiar objects beside the character with dimensions (scale references). Draw a short arc and stop marks beside the camera to explain why it can’t turn upside down (pitch limits).
- When the creator moves a slider, show the same view before and after. “The whole room got brighter. That control is called exposure.” Offer one small hands-on adjustment and let them skip it.
- Explain cached tokens as reused input. A total alone cannot tell you the bill. Distinguish an agent limit from the number actually working.
- Show a real test result beside a screenshot. One proves a specific check, the other shows appearance. Only the player decides whether it feels right.

## Visual Cheatsheet
Keep explanations visual: refer to the printable 5-page PDF `assets/vibe-game-director-cheatsheet.pdf` (preview: `assets/cheatsheet-preview.png`) or draw a simple labeled diagram with arrows whenever introducing a new visual concept.
