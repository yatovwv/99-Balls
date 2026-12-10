# 99 Balls 3D

A 3D brick-breaker. Aim, shoot a stream of balls, and break the numbered blocks before they reach the red line.

- Each hit takes 1 off a block's number; at 0 it breaks.
- Grab the green rings for +1 ball next turn.
- After every turn the blocks move down one row and a new, tougher row appears.
- Once per run you can **revive** when you lose: it clears the 3 lowest rows.
- Long turns speed up automatically (×2, ×3), or tap **Recall** to bring the balls back.

Made for iPhone: open it in Safari → Share → **Add to Home Screen**. It runs full screen, works offline and saves your run.

## Publish on GitHub Pages
Upload every file (including `three.min.js` and the `icons` folder) to a public repo, then
Settings → Pages → Deploy from a branch → `main` / `(root)`.

## Updating
Bump `CACHE` in `sw.js` after changes so phones get the new version.

Built with [three.js](https://threejs.org) (MIT license).
