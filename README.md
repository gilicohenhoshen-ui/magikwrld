# Magic World — The Last Spark

A browser-based 3D fantasy exploration game, built as a standalone GitHub Pages project.

## Play

https://gilicohenhoshen-ui.github.io/magikwrld/

## Current features

- A dense enchanted forest with pines, old oaks, redwoods, glowing fantasy trees, ferns and reeds.
- A PBR forest floor with CC0 diffuse, normal and roughness textures from Poly Haven, plus instanced grass, moving treetops and a cinematic dawn sky.
- A fairy-tale castle, a stone arch bridge, an ancient sanctuary, hidden cave and waterfall.
- A small fairy home and Nitzri, a forest-fairy character.
- A stream that flows from the waterfall toward the lake.
- Third-person movement, running, jumping and mouse camera control.
- A flying dragon, a changing mini-map and the story objective: find the last spark.
- Interaction prompts and short dialogue with Nitzri, the dragon, the old bridge and ancient ruins.
- Glowing particles, lake ripples, warm lights and atmospheric lighting.

## 3D models and licenses

The game loads these GLB models at runtime from Mint's public model library:

- [Pine Tree](https://mint.gg/free-3d-models/pine-tree)
- [Old Oak Tree](https://mint.gg/free-3d-models/old-oak-tree)
- [Giant Redwood Tree](https://mint.gg/free-3d-models/giant-redwood-tree)
- [Fantasy Magic Tree](https://mint.gg/free-3d-models/fantasy-magic-tree)
- [Neuschwanstein Castle](https://mint.gg/free-3d-models/neuschwanstein-castle)
- [Flying Dragon](https://mint.gg/free-3d-models/flying-dragon)
- [Elf Mage Character](https://mint.gg/free-3d-models/elf-mage-character)
- [Forest Fairy Character](https://mint.gg/free-3d-models/forest-fairy-character)
- [Rocky Waterfall](https://mint.gg/free-3d-models/rocky-waterfall)
- [Mossy Boulder](https://mint.gg/free-3d-models/mossy-boulder)
- [Fairy House](https://mint.gg/free-3d-models/fairy-house)
- [Stone Arch Bridge](https://mint.gg/free-3d-models/stone-arch-bridge)
- [Ancient Ruins](https://mint.gg/free-3d-models/ancient-ruins)
- [Fern Bush](https://mint.gg/free-3d-models/fern-bush)
- [Cattail Reeds Clump](https://mint.gg/free-3d-models/cattail-reeds-clump)

Surface textures from Poly Haven (CC0 1.0):

- [Forest Ground 01](https://polyhaven.com/a/forrest_ground_01)
- [Mossy Rock](https://polyhaven.com/a/mossy_rock)

The model pages identify these assets as CC0 1.0 Universal. Their GLB files include textures. The files are loaded from the model host at runtime, so an internet connection is required while playing. If a model host is unavailable or blocks a request, that model may not appear.

Several models are static meshes. The dragon glides along a flight path but does not have independently rigged wing-flap animation. Nitzri gently floats; her forest-fairy model is static. The code supports embedded GLTF animation clips when a model provides them.

## Run locally

Open `index.html` through a local web server (ES modules and CDN imports require HTTP):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Controls

- W / A / S / D or arrow keys: move
- Shift: run
- Space: jump
- E: interact with nearby characters and landmarks
- Drag the mouse: rotate the camera
- Use the sound button in the top-right corner to turn the soft forest ambience on or off.

## Publishing

GitHub Pages publishes the `main` branch from the repository root.
