# 🍉 Fruit Rush — Neon Gesture Arcade

A fast, adrenaline-pumping fruit-slicing game you play **with your fingers** — either by
waving your hands at the camera (MediaPipe hand tracking) or with plain touch/mouse.
Works on laptop **and** phone, no install, no build step: one HTML file.

Built to match a **Claude Design** mockup (deep-purple / lime / cyan neon theme,
hand-drawn fruits, Gen-Z voice), running on a hand-tracking engine with pinch controls.

**▶ Play it live:** https://globpercep.github.io/finger-frenzy/

## How to play

| Gesture | Action |
|---|---|
| ☝️ Swipe fast | Your fingertip is a blade — slice the fruit |
| 🤏 Pinch | Catch golden ⭐ stars for a combo boost (+2 combo) |
| 💣 Pinch + fling | Grab bombs and hurl them off screen to **defuse** them (+50) |
| 🤏 Pinch a button | With the camera on, menus are hand-driven — pinch to press, no touching |
| 🖐🖐 Two hands | Dual blades |
| 👆 Touch / mouse | No camera? Swipe to slice, tap stars, drag bombs away |

**Never slice a bomb** ("BOMB. OUCH." = −1 life, you have 3 🍒). Miss 4 fruits and you also drop a life.

## 5 levels + boss

Progress unlocks are saved on your device. Each level ramps spawn rate, bombs, and soundtrack tempo:

| Level | Target | Vibe |
|---|---|---|
| WARM-UP | 250 | "lock in, it gets real" |
| SPEEDRUN | 450 | "bombs just dropped in the chat" |
| FROSTBITE | 650 | "ice in the veins fr" — periodic ❄ **freeze-frame** |
| CHAOS MODE | 900 | "zero chill detected" — extra spawns |
| FINAL BOSS | 1200 | "melonzilla awaits. gg." — 🍉 **MELONZILLA** boss fight with HP bar |

Clear with all 3 lives for a ⭐⭐⭐ rating. Win callouts like *CERTIFIED SLICER* and
*MAIN CHARACTER ENERGY*; lose and it's *COOKED.* or *CAUGHT LACKING*.

## Fruits & power-ups

- Hand-drawn canvas fruits with realistic gradients (not emoji): 🍉 watermelon, 🍊 orange,
  🍎 apple, 🍓 strawberry, 🍌 banana, 🥭 mango, 🥝 kiwi, 🐉 dragonfruit — smaller = more points
- ⏳ **SLOW-MO** — slice for 5 seconds of bullet time
- ⚡ **ZAPPER** — chain lightning that clears every fruit on screen
- 🔥 **FEVER** at combo 8 (2× points) · ⚡ **FRENZY** waves of 8 fruits · Gen-Z combo callouts

## Settings

Blade color (lime / cyan / pink / purple / gold), screen-shake toggle, sound toggle,
and unlock-all — all saved to `localStorage` (`fruitrush_progress_v1`).

## Tech

- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) hand landmarker (GPU, 2 hands, via CDN)
- One-Euro filtering for buttery, highly sensitive fingertip tracking
- Pinch detection with hysteresis (no flicker) + pinch-driven DOM cursor for menus
- Canvas 2D: hand-drawn fruit rendering, additive glow, particles, screen shake, hit-stop, slow-mo
- WebAudio: pentatonic combo notes, echo + compressor, a synthwave beat that speeds up per level
- Bricolage Grotesque type · zero asset files (fruits are drawn in code)

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Camera hand-tracking needs HTTPS or localhost (GitHub Pages is HTTPS, so the live link just works — including on phones).
