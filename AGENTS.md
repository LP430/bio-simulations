# HKDSE Biology 3D Simulations & Mini-Games

Interactive, visually appealing, scientifically accurate 3D simulations and classroom mini-games for HKDSE Biology, built with Three.js.

## Project-Scoped Skills

All skills live strictly inside `.agents/skills/` (project-local only — never install project skills globally). Skills use progressive disclosure: load only the 1–3 skills relevant to the current task.

| Task | Load these skills |
| --- | --- |
| Plan a new HKDSE Bio topic or mini-game | `hkdse-biology-sim` + `threejs-game-director` (mini-games) or `threejs-fundamentals` (focused 3D model/lab) |
| Anatomical cutaways, cell dissection, X-ray shells, leader-line labels | `exploded-view` + `threejs-labels` |
| Realistic organic visuals, lighting, shaders, particle/energy VFX | `threejs-aaa-graphics-builder`, `threejs-aaa-vfx-builder`, `threejs-materials`, `threejs-lighting`, `threejs-shaders` |
| Core Three.js r188 API reference | `threejs-fundamentals`, `threejs-geometry`, `threejs-animation`, `threejs-interaction`, `threejs-textures`, `threejs-postprocessing`, `threejs-loaders`, `threejs-physics`, `threejs-audio`, `threejs-performance` |
| Game mechanics, controls, scoring, feel | `threejs-gameplay-systems` |
| Educational HUD, bilingual EN/繁體中文 UI, responsive iPad layout | `frontend-design` + `threejs-game-ui-designer` |
| Debugging, FPS profiling, browser/mobile QA | `threejs-debug-profiler` + `threejs-qa-release` |

## Conventions

- Align biological terminology, mechanisms, and misconceptions with the HKDSE Biology syllabus (EDB/HKEAA).
- Support bilingual `EN / 繁體中文` UI toggles and touch-first controls suitable for classroom tablets/iPads.
- Keep simulations runnable in the browser with zero paid API keys.
- Provenance and pinned upstream commit SHAs are documented in `.agents/SOURCES.md`.
