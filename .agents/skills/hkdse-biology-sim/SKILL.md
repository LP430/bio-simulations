---
name: hkdse-biology-sim
description: "Design scientifically accurate, visually appealing, interactive 3D simulations and mini-games aligned with the HKDSE Biology curriculum (EDB/HKEAA). Use when planning, building, or reviewing any HKDSE Biology topic, 3D anatomical/cellular model, abstract physiological process, bilingual EN/繁體中文 educational overlay, or classroom mini-game."
---

# HKDSE Biology 3D Simulation & Mini-Game Skill

Design and build visually appealing, scientifically accurate, interactive 3D biology simulations and mini-games tailored to Hong Kong Diploma of Secondary Education (HKDSE) Biology students.

## 1. Curriculum & Scientific Accuracy

Align terminology, diagrams, and causal explanations with the EDB/HKEAA HKDSE Biology syllabus:

- **Compulsory Part**
  - *Cells and Molecules of Life*: biological molecules, cell structure & organelles, fluid mosaic membrane, transport across membranes (diffusion, osmosis, active transport), enzymes, cellular respiration, photosynthesis.
  - *Genetics and Evolution*: DNA structure & replication, transcription/translation, mitosis & meiosis, Mendelian inheritance, genetic engineering/biotechnology basics, natural selection.
  - *Organisms and Environment*: nutrition & gas exchange in humans and plants, transpiration & transport (xylem/phloem, heart & double circulation, blood), coordination & response (neurones, synapse, reflex arc, eye, hormones), homeostasis, reproduction & growth, ecosystem energy flow & nutrient cycling.
  - *Health and Diseases*: non-infectious & infectious diseases, immune response (phagocytes, B/T cells, antibodies, vaccination), antibiotics.
- **Elective Part**
  - *Human Physiology: Regulation and Control*: thermoregulation, osmoregulation & nephron, gas exchange & heart rate control, hormonal control of reproduction.
  - *Applied Ecology*, *Microorganisms and Humans*, *Biotechnology* (PCR, gel electrophoresis, recombinant DNA).

### Common HKDSE Exam Misconceptions to Counter Visually

Always design mechanisms so students *see* why common exam misconceptions are wrong:

- **Osmosis**: Show net movement of *water molecules* down a *water potential gradient* across a differentially permeable membrane (never imply solute molecules vanish or only water on one side moves).
- **Enzymes**: Show reversible induced-fit / lock-and-key active site binding, conformational change (denaturation) at extreme temperature or pH, and substrate collision frequency. Never describe enzymes as "killed" or "dead" when denatured.
- **Heart & Double Circulation**: Match accurate valve opening/closing timing (atrioventricular vs semilunar valves) with ventricular systole, atrial systole, diastole, and left vs right ventricular wall thickness differences.
- **Nerve Impulse & Synapse**: Distinguish electrical depolarization waves along the axon from chemical neurotransmitter diffusion across the synaptic cleft and receptor binding on the postsynaptic membrane.
- **Nephron**: Visually separate high-pressure *ultrafiltration* at the glomerulus/Bowman's capsule (size selectivity retaining blood cells & plasma proteins) from *selective reabsorption* along the PCT/loop/DCT/collecting duct.
- **Photosynthesis**: Separate *light reactions* (thylakoid membrane: photolysis, ATP & NADPH generation) from *dark reactions / Calvin cycle* (stroma: carbon fixation into triose phosphate/glucose), showing ATP/NADPH cycling.

## 2. Pedagogical & Mini-Game Loop

Structure every simulation around three modes (or seamlessly connected panels) so it works both as a teacher demo and a student self-learning tool:

1. **Explore**: Free 3D orbit/zoom inspection with optional cutaway, X-ray shell, or exploded view and clickable anatomical/molecular structures.
2. **Experiment**: Live adjustable variables (e.g., temperature, pH, substrate concentration, solute concentration, light intensity, CO₂ level, heart rate) causing immediate 3D visual changes plus a clean optional mini-graph or numerical readout.
3. **Challenge / Mini-Game**: Short, purposeful interactive missions using the *Predict–Observe–Explain* cycle (e.g., route a blood cell through chambers, match substrates to active sites before saturation, regulate nephron permeability to restore blood water potential, fire neurotransmitter vesicles across a synapse), ending with instant HKEAA marking-scheme-style feedback explaining *why* the answer is right or wrong.

## 3. Bilingual Classroom UX (EN / 繁體中文)

- Provide a one-tap **`EN / 繁中`** toggle in the top HUD bar. Store every label, control title, hint, explanation, and quiz item in a clean bilingual dictionary object (`{ en: "...", zh: "..." }`).
- Load a crisp sans-serif pairing such as `Inter` + `Noto Sans TC` for clean Traditional Chinese rendering.
- Keep 3D callout pills short (1–4 words) with leader lines positioned to avoid covering the hero specimen. Provide a toggle to hide/show labels during quiz or teacher-demo questioning.
- Include predictable simulation controls where relevant: **Play / Pause**, **Speed (0.25x / 0.5x / 1x / 2x)**, **Reset View**, **Labels On/Off**, and **Cutaway / Explode / X-Ray** toggles.

## 4. Visual Craft & Biological Realism

- Build organic silhouettes using smooth curves and procedural geometry (`LatheGeometry`, `TubeGeometry`, `ExtrudeGeometry`, displaced spheres, `CatmullRomCurve3`) rather than bare primitive cubes and spheres.
- Use `InstancedMesh` for repeating biological populations (red blood cells, water/glucose/ion molecules, villi, cilia, phospholipids, alveoli, chloroplasts) to maintain rich visual density at 60 fps.
- Use `MeshPhysicalMaterial` with subtle transmission/opacity, roughness variation, sheen, or subsurface-inspired emissive accents for membranes, cytosol, fluids, lipid bilayers, and semi-transparent organ shells.
- Light the scene like a premium scientific illustration or dark-field microscopy stage (key + cool/warm rim + hemisphere fill, soft shadows, restrained bloom only for electrical impulses, ATP glow, or active transport energy cues). Avoid flat default `AmbientLight`-only scenes.
- Add subtle ambient physiological motion (heartbeat rhythm, cytoplasmic streaming, Brownian molecular jitter, cilia waves, fluid flow) so the model feels alive even while idle.

## 5. Classroom & iPad Compatibility

- Design **touch-first**: set `touch-action: none` on the WebGL canvas, enable damped `OrbitControls` with smooth pinch-to-zoom, and ensure buttons/toggles are at least 44×44 px.
- Use responsive layouts that collapse controls cleanly into drawers or compact sidebars on iPad/tablet landscape and portrait viewports without hiding the central 3D model.
- Keep performance classroom-safe: target 60 fps on integrated GPUs and tablets, cap `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))`, dispose geometries/materials/textures on reset, and avoid expensive multi-pass shaders unless they degrade cleanly.
- Require **zero paid API keys** and run purely in the browser via static files (self-contained HTML or Vite build suitable for GitHub Pages).
