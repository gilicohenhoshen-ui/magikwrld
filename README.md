# Magic World — The Last Spark

A browser-based 3D fantasy exploration game, built as a standalone GitHub Pages project.

## Play

https://gilicohenhoshen-ui.github.io/magikwrld/

## Features

- A 3D enchanted forest with several tree models, a winding trail and a lake.
- A fairy-tale castle landmark, hidden cave, waterfall and magical grove.
- Third-person movement, running, jumping and mouse camera control.
- A flying-pose dragon that glides around the forest and Nitzri, the winged forest spirit.
- A changing mini-map and a story objective: find the last spark.
- Cinematic lighting, fog, glowing particles and a redesigned fantasy interface.

## 3D models and licenses

The scene loads these GLB models at runtime from Mint's public model library:

- [Pine Tree](https://mint.gg/free-3d-models/pine-tree)
- [Old Oak Tree](https://mint.gg/free-3d-models/old-oak-tree)
- [Giant Redwood Tree](https://mint.gg/free-3d-models/giant-redwood-tree)
- [Fantasy Magic Tree](https://mint.gg/free-3d-models/fantasy-magic-tree)
- [Neuschwanstein Castle](https://mint.gg/free-3d-models/neuschwanstein-castle)
- [Flying Dragon](https://mint.gg/free-3d-models/flying-dragon)
- [Elf Mage Character](https://mint.gg/free-3d-models/elf-mage-character)

The model pages identify these assets as CC0 1.0 Universal. The game loads the GLB files from the model host, so an internet connection is needed while playing.

Some models are static meshes. The dragon glides along a flight path but does not have independently rigged wing-flap animation; Nitzri's wings and the player movement are animated in the scene.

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
