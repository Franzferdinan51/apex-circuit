# Apex Circuit — Enhancement Backlog

Status as of 2026-12-25 (commit `726157d` + Tier 1 work below).

## Done (Tier 1, this round)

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

## Tier 2 — next round

- [ ] **Pit stops / tyre wear** — tyre grip fades over a stint; pit window
      with a tyre choice (soft/medium/hard) that trades grip for durability.
- [ ] **Visual damage model** — barrier hits dent panels / scuff paint and
      slow the car slightly until repaired.
- [ ] **Dynamic weather during a race** — rain intensity ramps mid-race
      (currently only a static clear/rain toggle); wet-weather AI braking
      already reacts via the grip factor.
- [ ] **Start-light gantry** — physical 5-light gantry at the start/finish
      line synced with the countdown lights.
- [ ] **AI racecraft** — overtaking decisions (commit to a side instead of
      oscillating), defensive blocking on straights, better slipstream
      hunting.
- [ ] **Bigger championship calendar** — more rounds, persistent standings
      across sessions, reverse-grid round.
- [ ] **More scenery variety** — billboards, grandstands, extra tree/rock
      types per biome (canyon gets cacti/rock formations, city gets more
      neon props).
- [ ] **Photo mode upgrade** — free orbit camera, hide HUD, save PNG.
- [ ] **Apex infield widening** — Apex Circuit's ~53 m-radius infield caps
      everyone at ~39 m/s. Widening the infield (carefully, with geometry
      re-verification) would lift the whole track's pace.

## Tier 3 — bigger ideas

- [ ] **Split-screen / local co-op** — two-player is in the code
      (`twoPlayer` flag) but needs a second set of controls + split HUD.
- [ ] **Career season structure** — divisions that promote/demote based on
      championship results.
- [ ] **Replays** — record a race and watch it back from chase/hood/cockpit.
- [ ] **Track editor** — draw control points in the menu and generate a
      custom circuit (geometry auto-verified for overlaps).
