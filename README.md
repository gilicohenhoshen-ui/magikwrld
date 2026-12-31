# Magic World — The Last Spark

A browser-based 3D fantasy exploration game, built as a standalone GitHub Pages project.

## Play

https://gilicohenhoshen-ui.github.io/magikwrld/

## Current features

- A denser, varied forest of pines, old oaks, redwoods and glowing fantasy trees.
- Textured forest floor, instanced grass, gently moving trees and a cinematic dawn sky.
- A Neuschwanstein-inspired fairy-tale castle, hidden cave, detailed rocky waterfall and mossy stones.
- A small fairy home beside the trail and Nitzri as a detailed forest fairy model.
- Third-person movement, running, jumping and mouse camera control.
- A flying-pose dragon that glides around the forest.
- A changing mini-map and the story objective: find the last spark.
- Glowing particles, warm windows, lake ripples and atmospheric lighting.

## 3D models and licenses

The game loads CC0 GLB models from Mint's public model library at runtime:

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

Each listed model page identifies the model as CC0 1.0 Universal. The GLB files are loaded from the model host, so an internet connection is required while playing. If the host is unavailable or blocks a request, that model may not appear.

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
- Drag the mouse: rotate the camera

## Publishing

GitHub Pages publishes the `main` branch from the repository root.
