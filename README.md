# 🏎️ APEX CIRCUIT

A real-time 3D arcade racing game built with [three.js](https://threejs.org/) —
single self-contained HTML file, no build step. Race 5 AI rivals on 4
hand-designed circuits with drift physics, slipstreaming, dynamic weather,
day/night lighting and a full career mode with car upgrades.

![Apex Circuit — chase cam on the main straight](assets/demo-apex.jpg)

> **Play it now:** http://100.68.208.113:8417/apex-circuit.html

## ▶️ Run it yourself

You need a static file server (the game loads `.glb` car/tree models from
`assets/`, so opening the file with `file://` won't work):

```bash
git clone https://github.com/Franzferdinan51/apex-circuit.git
cd apex-circuit
python3 -m http.server 8417
# open http://localhost:8417/apex-circuit.html
```

Requires an internet connection (three.js is loaded from the jsDelivr CDN)
and a WebGL2-capable browser. Best on desktop; touch controls are included
for mobile.

## 🏁 Tracks

| Track | Length | Character |
|---|---|---|
| **Apex Circuit** | 5.5 km | Home circuit — long main straight, fast sweepers, technical infield |
| **Sunset Ridge** | 5.0 km | Tight, twisty mountain circuit — braking points, hairpins, esses |
| **Coastal Grand Prix** | 4.1 km | Big, fast, flowing — long straights and high-speed sweepers |
| **Night City** | 3.3 km | Neon-lit downtown street circuit — 90° corners, night racing |

All four circuits are generated from Catmull-Rom splines and verified
geometrically (no self-intersection: minimum self-separation ≥ 52 m, smooth
turns ≤ 44° per sample).

## 🎮 Modes

- **Circuit** — full-length 3-lap race
- **Sprint** — one lap, head-to-head
- **Drift** — drift skill-chains, bank points, don't hit barriers
- **Time Trial** — race your ghost
- **Free Roam** — drive anywhere, no rivals
- **Championship** — multi-round series with points
- **Elimination** — last place is cut each lap
- **Duel** — 1-on-1 against a single rival
- **Two-player** — local split-screen (arrows + Right Shift)

## 🎯 Controls

| Player 1 | Player 2 | Universal |
|---|---|---|
| **W / S** — throttle / brake | **↑ / ↓** — throttle / brake | **C** — camera (chase / hood / cockpit) |
| **A / D** — steer | **← / →** — steer | **G** — photo mode |
| **SPACE** — handbrake | **Right Shift** — handbrake | **R** — reset to track, **P / Esc** — pause |
| | | **M** — mute, **Enter** — start from menu |

## ✨ Features

- **6 driveable supercars** — real `.glb` models with PBR textures
  (wedge supercar, GT race car, electric hypercar, super GT, track coupe, V8)
- **Arcade physics with real sliding** — heading/velocity slip model, drift
  decay, handbrake slides, off-road drag, slipstream
- **5 AI rivals** with per-driver skill, apex targeting, pure-pursuit steering
  and light rubber-banding — difficulties: **Rookie / Pro / Legend**
- **Career & money** — position prizes, lap bonuses, drift bonuses; spend
  earnings on **Engine, Tires, Aero and Brakes** upgrades (4 levels each)
- **Dynamic weather** — clear / rain / dynamic (rain changes grip and
  headlights kick in), **time of day** — noon, dawn, dusk, night
- **F1-style start lights**, countdown, live standings board, minimap,
  split-screen HUD, photo mode, engine audio (WebAudio, synthesized)

## 🛠️ Tech

- three.js 0.160.0 (CDP-verified headless testing with Metal GPU)
- GLTF/GLB car models + PBR ground textures in `assets/`
- Single `apex-circuit.html` (~2,200 lines) — all game logic, HUD and UI in
  one file; no framework, no build step

## 📁 Repo layout

```
apex-circuit/
├── apex-circuit.html   # the whole game
├── assets/             # car GLBs, tree/jungle models, PBR textures
└── README.md
```

Built and play-tested with an agent harness — every track redesign and AI
tuning change is verified headless (full-lap sprints, money deltas, zero
console errors) before it's pushed.
