# AGENTS.md — Key Sniper 3D: Mars

## What this is
3D third-person sniper game on GitHub Pages. Made by coolboy354059 + Muse.
Play: https://coolboy354059-muse.github.io/key-sniper-3d/

## Files
- `index.html` — the whole game (Three.js r128 via CDN, single file)
- `key.glb` — real Blender 3D model of the evil golden key (gold bow, shaft, teeth, red glowing eyes, angry eyebrows). Made in Blender 4.2.9. Loaded with GLTFLoader; if it fails to load, the game falls back to a procedural key in `makeKeyMesh()`.
- `README.md` — short intro

## Gameplay
- 90 levels. WASD move, mouse look, click = snipe, hold right-click = zoom, Shift = run.
- Each level: collect the golden keys (need = 1 + level/10, max 9), snipe all targets (2 + level/6, max 14), then reach the green door.
- Enemies (purple) chase and attack: -10 HP per hit, 0.8s cooldown. HP 100. Death restarts the level.
- Enemies take 2 sniper hits. Targets take 1 hit (150 damage, like Rivals sniper).
- Keys are EVIL: they float, glow red, and dodge away from the player within 4 units (1.5s cooldown).
- Mars theme: red ground, orange sky/fog, Mars dust particles, big red Mars planet + grey moon in the sky.

## Rules for agents working here
- Keep it a single `index.html` + `key.glb`. No build step.
- Preserve existing work. Don't break: 90 levels, third-person camera, pointer lock, win/death handling.
- Before pushing, extract the inline `<script>` and run `node --check` on it.
- Known bugs (filed as GitHub issues, found by Copilot Chat): player walks through walls, win can trigger repeatedly, enemies attack during death restart, no resize handler, target/key bobbing drifts, spawns can overlap, no WebGL/CDN failure handling, pointer lock can fail silently. Fix only when Teo asks.
- Never ask Teo for passwords or codes. Teo approves merges/deploys/posts.
