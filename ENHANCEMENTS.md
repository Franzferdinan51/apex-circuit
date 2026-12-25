# Apex Circuit — Enhancement Backlog

Status as of 2026-12-25 (commit `2fa665b`).

## Done (Tier 1)

- [x] **6th track: Desert Canyon** — ~4.91 km, long straights + huge sweepers,
      built for top speed. Geometry verified: min non-adjacent separation
      264.5 m (no overlaps), autopilot 0.00 offroad, AI max 48.3 m/s.
      Unlock: 9 career wins (tracks 2–6 at 1 / 3 / 5 / 7 / 9 wins).
- [x] **AI differentiation** — rubber-band softened (catch-up 1.05, hold-back
      floor 0.96) so the pack spreads instead of forming a train.
- [x] **In-game screenshot** — 📷 button + `K` key saves a JPEG of the current
      frame (works in menu and during races).
- [x] **Dusk demo MP4** — `apex-circuit-canyon-dusk.mp4` (30 s, 1280×576,
      countdown + race on Desert Canyon at sunset, AI-driven demo).

## Done (Tier 2, verified with `apex_probe_t23.mjs` / harnesses)

- [x] **Pit stops / tyre wear** — wear accumulates with lateral slip/speed;
      grip and top speed degrade with wear; pit window = first 200 m after
      the start/finish line; `T` key (player, lap > 1) or AI auto-pit
      (wear > 0.72, once per lap); 3 s stop; pit resets wear + damage.
      HUD tyre-wear/damage bars. Probe: forced wear 0.9 + damage 0.4 → both
      reset to 0 after the pit stop.
- [x] **Damage model** — hard barrier impacts accumulate damage → grip/top-
      speed penalty + smoke when damage > 0.5; repaired at pit stops.
      (GLB models aren't dented — no fake texture damage.)
- [x] **Dynamic weather during a race** — rain intensity ramps mid-race
      (target flips every 14–32 s); AI reacts (target speed and corner
      margin derated by rain intensity); banner announces rain/clearing.
      Probe: `setWeather('dynamic')` → rain within 90 s.
- [x] **Start-light gantry** — physical 3D gantry (poles + beam + 5 emissive
      light spheres) at the start/finish line, synced with the HUD countdown.
- [x] **AI racecraft** — pass-side commitment (locked 1.5 s), defensive hold
      when a rival is < 8 m behind on a straight, direct drafting behind at
      12–15 m.
- [x] **Bigger championship** — 6 rounds (all tracks), standings persisted
      in localStorage (`apexChamp.v1`), reverse-grid final round.
- [x] **Scenery biomes** — `SCENERY_DEFS` filtered by track kind: canyon gets
      rock formations / dead trees / fallen logs / sparse grass, city gets
      street trees + shrubs, green tracks get the full forest set.
- [x] **Photo mode upgrade** — spherical orbit camera (drag to orbit, wheel
      to zoom, WASD to move the target), HUD hidden, PNG save.
- [x] **Apex infield widening** — ATTEMPTED and reverted: widening infield
      control points 14–38 dropped min non-adjacent separation to 26.7 m
      (below the 40 m standard) and hairpin corner speed stayed at 39 m/s.
      The infield's ~53 m radius is physics in the corner-speed model, not
      a bug — the original points (52.5 m separation) stand.

## Done (Tier 3, verified)

- [x] **Split-screen / local co-op** — P2 driven by arrow keys
      (`ShiftRight` handbrake), second chase camera. Probe: P2 reached
      34.7 m/s and steered.
- [x] **Career divisions** — Rookie / Pro / Legend; win the championship →
      promote, finish last → demote.
- [x] **Replays** — positions recorded at ~10 Hz during racing; "▶ WATCH
      REPLAY" from the results overlay, chase-cam playback, `P` exits.
      Probe: replay button visible, state `replay`, `P` returns to menu.
- [x] **Track editor** — draw control points on a 2D canvas (≥ 6 points),
      geometry auto-verified (min separation ≥ 40 m, length 1500–9000 m),
      then race the custom circuit. Probe: 8-point ring → `custom-*` track,
      2.76 km, state `racing`.
