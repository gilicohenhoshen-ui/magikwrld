# Magic World — The Last Spark

A browser-based 3D fantasy exploration game, built as a standalone GitHub Pages project.

## Play

https://gilicohenhoshen-ui.github.io/magikwrld/

## Current features

- A dense forest built from complete forest-clearing environment models, plus pines, old oaks, redwoods, ferns and reeds.
- A textured forest floor with CC0 PBR maps, instanced grass and moving foliage.
- A real forest HDRI used for image-based lighting and reflections, plus a custom dawn sky.
- Forest-covered mountain backdrops, a fairy-tale castle, stone arch bridge, ancient sanctuary, realistic rocky cave entrance and rocky waterfall.
- A small fairy home and Nitzri, a forest-fairy character who roams her own grove.
- A stream that flows from the waterfall toward the lake, lake ripples and waterfall mist.
- Third-person movement, running, jumping, mouse camera rotation and scroll-wheel zoom.
- A flying dragon with animated wing deformation and Nitzri with animated wings.
- A changing mini-map with markers for Nitzri, the waterfall, bridge, ruins, castle, house and the final spark.
- A five-step quest tracker with saved progress and dialogue with nearby characters and landmarks.
- A loading-progress indicator for external models, with fallback behavior if an asset is unavailable.
- An optional forest ambience sound toggle and a discovery chime for the last spark.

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
- [Forest Clearing With Trees](https://mint.gg/free-3d-models/forest-clearing-with-trees)
- [Forest Covered Mountain](https://mint.gg/free-3d-models/forest-covered-mountain)
- [Rocky Cave Entrance](https://mint.gg/free-3d-models/rocky-cave-entrance)

The model pages identify these assets as CC0 1.0 Universal. The GLB files are loaded from the model host, so an internet connection is required while playing. If a model host is unavailable or blocks a request, that model may not appear.

## Surface textures and environment lighting

The game uses these CC0 assets from Poly Haven:

- [Forest Ground 01](https://polyhaven.com/a/forrest_ground_01) — diffuse, normal and roughness maps.
- [Mossy Rock](https://polyhaven.com/a/mossy_rock) — diffuse and normal maps.
- [Forest Slope HDRI](https://polyhaven.com/a/forest_slope) — 2K HDR environment lighting and reflections.

The HDRI is converted to a prefiltered environment map by Three.js. If it cannot load, the realtime lighting rig and custom sky remain active.

## Animation note

The dragon and fairy use vertex-based wing motion in addition to any animation clips embedded in their GLB files. Their supplied models are not guaranteed to include fully rigged skeletal animation. The game also animates their movement through the scene.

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
- Mouse wheel: zoom the camera
- Sound button: toggle forest ambience

## Publishing

GitHub Pages publishes the `main` branch from the repository root.
