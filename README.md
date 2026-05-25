# 🎢 Marcus Mountain

![MarcusMountain](logo.jpg)

A browser-based 3D rollercoaster builder and first-person rider, powered by [Three.js](https://threejs.org/).  
Hosted as a static GitHub Page — no server needed.

## Play it

👉 **https://&lt;your-username&gt;.github.io/marcuscoaster/**

## How to use

### Build mode
| Action | Effect |
|--------|--------|
| Click on ground | Place a track control point |
| **Height** slider | Set the elevation of the next point |
| ↩ Undo | Remove the last point |
| 🗑 Clear | Remove all points |
| 🎲 Load Demo | Load a ready-made example track |
| 🚀 Ride! | Enter first-person ride mode (needs ≥ 4 points) |

Drag to orbit, scroll to zoom, right-drag to pan.

### Ride mode
The camera locks to the track and rides it in first person.  
Speed increases on downhills and decreases on uphills (gravity physics).  
Press **Esc** or click to exit back to build mode.

## Deploy to GitHub Pages

```bash
git remote add origin https://github.com/<your-username>/marcuscoaster.git
git push -u origin main
```

Then in **Settings → Pages**, set Source = `main` branch, `/ (root)`.  
Your game will be live at `https://<your-username>.github.io/marcuscoaster/`.

## Tech

- [Three.js r158](https://threejs.org/) via CDN (no build step)
- Single `index.html` — fully static, works offline after first load
- Catmull-Rom spline track with dual rails, wooden ties, support pillars
- Frenet-frame–based camera orientation
