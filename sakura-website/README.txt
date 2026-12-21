SAKURA — A TREE IN THE CLOUDS

Run locally:
1. Extract the ZIP file.
2. Open the folder in VS Code.
3. Start a local server in this folder. Easiest: install the VS Code extension "Live Server", right-click index.html, choose "Open with Live Server".
   Alternative: run `python -m http.server 8000` in the folder and open http://localhost:8000.
4. Keep an internet connection: Three.js and the fonts are loaded from CDNs.

Controls:
- Replay growth: restart the tree-growth animation.
- Wind: on/off: toggle tree sway and petal drift.
- Auto view: on/off: toggle the slow camera orbit.
- Drag: orbit the camera. Scroll: zoom.

The website uses Three.js 0.160.0 via CDN. No build step is required.

Visual update: fewer visible branches and a much denser, fuller blossom canopy. For smooth performance, use a modern desktop browser and hardware acceleration.

Tree update: the grown tree now follows the reference photo — a short, gnarled trunk with a knot, long low spreading limbs, a wide dome-shaped crown of airy blossom clumps with visible branches underneath, and a few drooping twigs at the edges. The tree is generated from a fixed random seed, so it looks identical on every load and every replay.

Scene update (portrait reference): sunset sky with a golden sun at upper right, layered lavender mountains, a drifting sea of clouds, a small mossy hill with roots, shrubs and grass, and a tree of ~40,000 instanced five-petal blossoms.
Timeline (about 25 s): empty hill -> glowing particles & roots -> trunk -> main limbs and twigs -> buds opening into blossoms -> full bloom with drifting petals. The camera slowly dollies in during growth.
Buttons: Start growing, Replay, Pause/Resume, Wind, Auto view, Fullscreen. Drag to orbit, scroll to zoom. Layout adapts to portrait (9:16) screens.

Night/glow style (from the reference video): dark starry night, glowing green skeleton that turns into dark wood, then glowing pink blossoms and petals, bloom lighting, glowing ground rings, low-poly rocks and a Skeleton / Wood / Blossoms / Petals progress bar. The tree's shape and growth timing are unchanged.
