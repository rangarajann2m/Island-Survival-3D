# Pelagos — Island Survival

A self-contained, procedurally generated 3D browser survival game built with HTML, CSS, JavaScript and WebGL.

## Run locally

Open `index.html` (or `Island_Survival.html`) in a modern desktop browser with WebGL enabled. No dependencies or server are required. For a local server, run `python -m http.server 8000` in this folder and visit http://localhost:8000/.

## Audio

The game synthesizes ocean ambience, footsteps, resource collection, crafting, eating and completion sounds using Web Audio. Start an expedition to enable audio. Use the Sound on/off button to mute it. No external audio files are required.

## Play

- **W A S D** or arrow keys — move
- **Mouse** — look. Click the world to capture the pointer, or drag to look
- **Shift** — sprint
- **E** — collect nearby resources
- **C** — open crafting
- **F** — eat berries
- **M** — open the map
- **H** — controls
- **Esc** — release the mouse

Gather wood from trees, stone from rocks, fiber from grass and berries from bushes. Craft a campfire or escape raft in the crafting panel. Once the raft is crafted, reach the beach to complete the expedition. Hunger falls over time. Progress is saved in browser local storage when available. Touch devices have basic movement and action controls.

## Publish on GitHub Pages

1. Create a repository and upload `index.html` and this README.
2. If using the standalone download, rename `Island_Survival.html` to `index.html` first.
3. Open Settings → Pages, choose Deploy from a branch, and select your default branch and root folder.
4. Open the published URL shown in Pages settings.

## Development milestones

Use real feature changes as commits while extending the project.

1. Procedural terrain and water
2. First-person movement and controls
3. Resource collection and inventory
4. Crafting and escape objective
5. Survival HUD, map and local saves

## Limitations

The world uses low-poly geometry. The game has one fixed island layout, single-player play and local saves tied to the browser and origin. WebGL support is required. Touch controls are basic. No online multiplayer or cloud saves are included.
