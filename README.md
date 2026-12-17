# ckc-pared

**Pared Viva** for Crazy Kids Club: ambient interactive wall projection. Whoever walks by or moves in front of the Orbbec Astra Pro camera makes the wall react. Full-body movement only, no precise hand gestures.

## Scenes

| # | Scene | What happens |
|---|---|---|
| 1 | Lluvia de bloques | Bricks rain, stack above the LEGO wall, fly off when someone moves |
| 2 | Silueta de bloques | Movement drawn as colored bricks with a trail |
| 3 | Burbujas musicales | Note bubbles pop with a soft tone |
| 4 | Jardín | Flowers grow where people move; a big flower follows them with its eyes |
| 5 | Despegue | Group movement charges a brick rocket until it launches |
| 9 | ¡Feliz cumpleaños! | Balloons pop with movement; birthday kid's name (panel or `cumpleanos` in config.json) and the Happy Birthday tune every 15 pops |
| 10 | Peluquería loca | Character with giant colorful hair; movement cuts it; new look when almost all is cut, then it regrows |
| 11 | Mosaico misterioso | Movement fills a 12×12 brick grid revealing pixel art (tree, the D, rocket, heart, star) |
| 12 | Lluvia de dulces | Catch falling gumballs to fill the jar; it bursts when full |
| 13 | Carrera en la pista | Brick cars drive down a road into the real LEGO track; movement gives turbo |
| 8 | Fábrica de fichas | Bricks pop out of the LEGO bins (bottom edge), jump and land on the green board; movement makes them jump higher. Set bins side in the panel |
| 7 | La pandilla KIDS | The logo letters K, i, D, S come alive with the brand eyes, follow people and jump with their note |
| 6 | Torre de bloques | Tall tower with a character on top; walking past knocks it down, it rebuilds |

Staff panel: double-click the wall, press Esc, or the **✕ Salir** button (bottom left). Pick scenes, rotation, timing, sensitivity, sound, camera.

## Brand (Manual de Identidad Crazy Kids Club 2026)

Keep it on every change:
- Palette only: azul #32A9FD, amarillo #FDCD41, rosado #FC6AAC, naranja #FD8837, verde #5CCCA0, plus white/black.
- Type: Lilita One (titles), Ubuntu (body).
- Logo: `web/marca/logo-negativo.png` (official negative version, for dark backgrounds). Never stretch, recolor, add effects, or go below 160 px wide.
- Graphic elements: asterisks, wavy line, energy dashes, the logo's eyes.

## Season, background and high contrast

Bright salon on a white wall: use **Alto contraste** with **black background**. A colored background projects as a pale wash and kills contrast; black sends all the projector light to the elements. High contrast boosts saturation, flattens bricks to solid color and thickens white outlines.

Panel: season (Normal / Navidad), wall background color (presets + picker) and **Alto contraste** for a bright room on a white wall (white outlines, bigger shapes, stronger particles).

Remote control: edit `web/config.json` and **increase `rev`**. The wall applies it within 3 minutes, no visit to the salon needed:

```json
{ "rev": 3, "temporada": "navidad", "fondo": "#000000", "altoContraste": true, "cumpleanos": "Valentina" }
```

Christmas mode: snow that moves aside when people move, gifts instead of bricks, ornaments instead of bubbles, trees instead of flowers, Santa hats on characters, "¡Feliz Navidad!" attract.

## Crazy Kids characters

Put transparent PNGs in `web/personajes/` and list them in `web/personajes/personajes.json`:

```json
{ "personajes": [ { "nombre": "Nombre", "imagen": "nombre.png" } ] }
```

They stand on top of the tower and peek over the LEGO wall in the other scenes. Without characters, the flower mascot is used.

## Deploy (Cloudflare Worker `crazy-kids-pared`)

Connected to this repo through Cloudflare Workers Builds: every push to `main` builds and deploys automatically. No tokens or GitHub secrets needed.

Manual: `npx wrangler deploy`

**On every release bump `web/version.txt` and `VERSION` in `web/index.html` to the same value.** The projector checks every 3 minutes and reloads itself when nobody is moving.

## Projector PC (kiosk)

Chrome shortcut, so it opens full screen, with sound and the camera already allowed:

```
chrome.exe --kiosk --autoplay-policy=no-user-gesture-required https://crazy-kids-pared.<subdomain>.workers.dev/#auto
```

`#auto` starts the camera on load (accept the camera permission once). Only one app can use the Astra at a time: close the Arcade first.

---
Created by Airsoft Club House.
