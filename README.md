# bio-simulations

Interactive, realistic, visually appealing 3D simulations and mini-games for teaching **HKDSE Biology** concepts, built with **Three.js**.

## Simulations

| Simulation | Curriculum Topic | Features |
| --- | --- | --- |
| [**Digestive Tract 3D Submarine Explorer**](digestive_tract_submarine.html) | Nutrition in Humans (Compulsory Part) | Free-pilot a 3D micro-submarine in a spacious zoomed-out third-person view (`Sub Cam`) across all 7 stations (`Mouth` → `Rectum`), with `X-Ray Map` and **`Villus Zoom`** (3D single-villus cutaway with X-ray slider, 1-cell-thick epithelium, microvilli, blood capillaries, central lacteal & 3-round **Nutrient Absorption Sorting Mini-Game**); clean distraction-free classroom HUD (single top-left Organ & pH Quick-Card, on-demand `Explore / Lab / Quiz` drawer, compact touch joystick & Bio-Scanner); **6 HKDSE Bio-Missions** (teeth mastication, oesophagus peristalsis push, stomach mucus shield, duodenum giant lipid emulsification, villus sorting, colon water recovery), toggleable 3D landmark tags, interactive `Lab`, 7-question `Quiz`, and bilingual `EN / 繁體中文` UI. |

## Project-Scoped AI Agent Skills

All Three.js, 3D visual, UI, game, and HKDSE Biology skills are installed **strictly inside this repository** under [`.agents/skills/`](.agents/skills/) — nothing is installed globally.

Because Antigravity uses **progressive disclosure**:
- **Other projects pay 0 tokens** for these skills.
- Inside this project, only short skill names and descriptions are indexed up front; full `SKILL.md` instructions are loaded on demand only when relevant to the task (guided by [`AGENTS.md`](AGENTS.md)).

### Installed Skills (24 total)

| Category | Source | License | Skills |
| --- | --- | --- | --- |
| **Three.js r188 Core API (14)** | [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) | MIT | `threejs-fundamentals`, `threejs-geometry`, `threejs-materials`, `threejs-lighting`, `threejs-textures`, `threejs-animation`, `threejs-interaction`, `threejs-labels`, `threejs-shaders`, `threejs-postprocessing`, `threejs-performance`, `threejs-loaders`, `threejs-physics`, `threejs-audio` |
| **3D Game Pipeline & AAA Visuals (7)** | [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | MIT | `threejs-game-director`, `threejs-gameplay-systems`, `threejs-aaa-graphics-builder`, `threejs-aaa-vfx-builder`, `threejs-game-ui-designer`, `threejs-debug-profiler`, `threejs-qa-release` |
| **Interactive Cutaways & Dissection (1)** | [Moh4696/open-3d-skills](https://github.com/Moh4696/open-3d-skills) | MIT | `exploded-view` |
| **UI & Visual Design (1)** | [anthropics/skills](https://github.com/anthropics/skills) | See `LICENSE.txt` | `frontend-design` |
| **HKDSE Biology Curriculum (1)** | Custom ([`SKILL.md`](.agents/skills/hkdse-biology-sim/SKILL.md)) | Project | `hkdse-biology-sim` |

Pinned upstream commit SHAs, deliberate exclusions, and security audit notes are recorded in [`.agents/SOURCES.md`](.agents/SOURCES.md).

## Starter Ideas (Example Prompts)

You do not need to know Three.js to build simulations — just describe the HKDSE Biology concept you want students to experience:

1. **Human Heart & Cardiac Cycle Cutaway**: *"Build a bilingual 3D Human Heart simulation with cutaway and X-ray views, animated atrial/ventricular systole and valve timing, red/oxygenated blood flow particles, and a quiz mode."*
2. **Enzyme Induced-Fit & Denaturation Lab**: *"Create a 3D interactive Enzyme simulation where students adjust temperature and pH, watch real-time substrate collisions and active-site denaturation, and complete a Predict–Observe–Explain mini-challenge."*
3. **Synapse & Action Potential Mini-Game**: *"Build a 3D neuron axon and synapse mini-game showing depolarization waves, Ca²⁺ influx, neurotransmitter vesicle exocytosis, and receptor binding with bilingual EN/繁體中文 explanations."*
4. **Nephron Ultrafiltration & Osmoregulation Explorer**: *"Create a 3D Nephron explorer distinguishing ultrafiltration at the glomerulus from selective reabsorption, with an ADH challenge game to restore blood water potential."*