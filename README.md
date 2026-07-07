# ⚡ Finger Frenzy — Neon Fruit Arcade

A fast, adrenaline-pumping arcade game you play **with your fingers** — either by
waving your hands at the camera (MediaPipe hand tracking) or with plain touch/mouse.
Works on laptop **and** phone, no install, no build step: one HTML file.

**▶ Play it live:** https://globpercep.github.io/finger-frenzy/

## How to play

| Gesture | Action |
|---|---|
| ☝️ Swipe fast | Your fingertip is a neon blade — slice the flying fruit |
| 🤏 Pinch | Catch golden ⭐ stars for a combo boost (+2 combo) |
| 💣 Pinch + fling | Grab bombs and hurl them off screen to **defuse** them (+50) |
| 🤏 Pinch a button | With the camera on, menus are hand-driven — pinch to click, no touching |
| 🖐🖐 Two hands | Dual blades, double the carnage |
| 👆 Touch / mouse | No camera? Swipe to slice, tap stars, drag bombs away |

## 5 levels + endless mode

Progress unlocks are saved on your device. Each level has a score target, faster
spawns, more bombs, and a faster soundtrack:

| Level | Target |
|---|---|
| 🍼 ROOKIE | 300 |
| 🔪 SLICER | 600 |
| ⚔️ NINJA | 1000 |
| 🔥 BLAZE | 1500 |
| 💀 INSANE | 2500 |

Beat all five to unlock **♾️ ENDLESS** mode. Finish with all 3 ❤️ for a ⭐⭐⭐ rating.

## Fruits & power-ups

- 12 fruits (🍉🍊🍓🍇🍍🥝🍒🍌🍎🍑🥭🍋) — smaller fruits are worth more points
- ⏳ **SLOW-MO** — slice for 5 seconds of bullet time
- ⚡ **ZAPPER** — slice for chain lightning that clears every fruit on screen
- 🔥 **FEVER** at combo 8 (2× points, rainbow blades) · ⚡ **FRENZY** waves of 8 fruits
- **Never slice a bomb** — it costs a life (you have 3 ❤️); 3 missed fruits also cost one

## Tech

- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) hand landmarker (GPU, 2 hands, via CDN)
- One-Euro filtering for buttery-smooth, highly sensitive fingertip tracking
- Pinch detection with hysteresis (no flicker) + pinch-driven DOM cursor for menus
- Canvas 2D rendering with additive glow, particles, screen shake, hit-stop slow-mo
- WebAudio: pentatonic combo notes, echo + compressor chain, synthwave beat
  sequencer that speeds up each level — zero asset files
- Progress + high score saved in `localStorage`

## Run locally

Any static server works:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Camera hand-tracking needs HTTPS or localhost (GitHub Pages is HTTPS, so the live link just works — including on phones).
