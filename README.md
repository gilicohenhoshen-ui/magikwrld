# Magic World — The Last Spark

A browser-based 3D fantasy exploration game, built as a standalone GitHub Pages project.

## Play

https://gilicohenhoshen-ui.github.io/magikwrld/

## Features

- A 3D enchanted forest, winding trail, lake, waterfall, cave and distant castle.
- A changing mini-map and a story objective: find the last spark.
- Third-person movement, running, jumping and mouse camera control.
- A flying dragon companion and Nitzri, the small forest spirit.
- Cinematic lighting, fog, glowing particles and a more detailed fantasy interface.

## 3D models and licenses

The scene loads these GLB models at runtime from Mint's public model library:

- [Pine Tree](https://mint.gg/free-3d-models/pine-tree)
- [Oak Tree](https://mint.gg/free-3d-models/oak-tree)
- [Dark Fantasy Castle](https://mint.gg/free-3d-models/dark-fantasy-castle)
- [Black Dragon](https://mint.gg/free-3d-models/black-dragon)
- [Elf Mage Character](https://mint.gg/free-3d-models/elf-mage-character)

The model pages identify these assets as **CC0 1.0 Universal**. Attribution is not required. The game loads the model files from the model host, so an internet connection is needed while playing. If a model host is unavailable or blocks the request, that model may not appear.

Some of these supplied models are static meshes. The dragon receives scene-level flight motion, the player receives movement and jump motion, and Nitzri has animated wings; these are not full skeletal animation clips for every model.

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

GitHub Pages is configured to publish the `main` branch from the repository root.
