# Project-Scoped Skill Sources

All skills in `.agents/skills/` were audited and installed **locally inside this repository only** (no global `~/.gemini/`, `~/.claude/`, `~/.agents/`, or `~/.codex/` directories were modified).

Because Antigravity uses progressive disclosure, these skills cost **zero tokens** when working on other repositories, and inside this repository only each skill's short `name` and `description` are exposed until the full `SKILL.md` is loaded on demand.

## Upstream Repositories

| Repository | Stars (Dec 2026) | License | Pinned Commit SHA | Installed Skills |
| --- | ---: | --- | --- | --- |
| [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) | 5,556 | MIT ([copy](licenses/CloudAI-X-threejs-skills-LICENSE)) | `208aaaf983468db1eb9d110ad3cb53afbd0039eb` | 14 core skills: `threejs-fundamentals`, `threejs-geometry`, `threejs-materials`, `threejs-lighting`, `threejs-textures`, `threejs-animation`, `threejs-interaction`, `threejs-labels`, `threejs-shaders`, `threejs-postprocessing`, `threejs-performance`, `threejs-loaders`, `threejs-physics`, `threejs-audio` |
| [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | 3,947 | MIT ([copy](licenses/majidmanzarpour-threejs-game-skills-LICENSE)) | `def2d5b2525bde4cfc1a4f4be33049f7a09c60c9` | 7 zero-API-key skills: `threejs-game-director`, `threejs-gameplay-systems`, `threejs-aaa-graphics-builder`, `threejs-aaa-vfx-builder`, `threejs-game-ui-designer`, `threejs-debug-profiler`, `threejs-qa-release` |
| [Moh4696/open-3d-skills](https://github.com/Moh4696/open-3d-skills) | 820 | MIT ([copy](licenses/Moh4696-open-3d-skills-LICENSE)) | `abb53d2322de84e18c644c4fb43bbddd2cb6ca7e` | 1 skill: `exploded-view` |
| [anthropics/skills](https://github.com/anthropics/skills) | 210,942 | See `skills/frontend-design/LICENSE.txt` | `719bc4d770751e89b8937629f83a2f87bcdef070` | 1 skill: `frontend-design` |
| Custom (this repo) | — | Project | — | 1 skill: `hkdse-biology-sim` |

## Deliberate Exclusions (Token & Key Hygiene)

To keep the skill catalog lean and avoid paid external dependencies:

- From `CloudAI-X/threejs-skills`, excluded: `threejs-webxr`, `threejs-exporters`, `threejs-asset-pipeline`, `threejs-react-three-fiber`.
- From `majidmanzarpour/threejs-game-skills`, excluded: `threejs-3d-generator`, `threejs-image-generator`, `threejs-audio-generator` (require paid `TRIPO_API_KEY`, `GEMINI_API_KEY`, or `ELEVENLABS_API_KEY`).

## Security Note

Skills were cloned directly from the audited upstream GitHub repositories above instead of running `npx skills` or downloading from `skills.sh` / `*.surge.sh` sources. In December 2026, a supply-chain campaign (`LeaderboardCoup`) flooded `skills.sh` leaderboards with fake Three.js skills hosted on `surge.sh`. Third-party install scripts were not executed; only the vetted skill directories were copied into `.agents/skills/`, and bundled helper scripts (`check_evidence.py`, `create_threejs_game.py`, `inspect-threejs-canvas.mjs`, `explode.js`) were inspected prior to installation.
