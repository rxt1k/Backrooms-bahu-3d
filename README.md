# Backrooms Bahu — बैकरूम्स बहू

A Hindi-language first-person horror walking-sim set in a haunted Indian haveli. Collect diyas, light the way with your torch, and survive the Mohini — a restless spirit who stalks the corridors and hides where you least expect her.

**Built for mobile and desktop.** Touch controls on phones, keyboard + mouse on desktop.

## 🎮 Play

**Live :** https://backroomsbahu.netlify.app/

<img width="1920" height="947" alt="image" src="https://github.com/user-attachments/assets/a6687868-9e14-4a80-b39f-1d4d3030b739" />

<img width="1920" height="947" alt="image" src="https://github.com/user-attachments/assets/fd9d3421-8bcb-4940-8358-d24aa32870fd" />




> ⚠️ **Status:** The UI shell, menu, HUD, boot screen, and touch controls are complete. The 3D game module and the ghost model asset are still being integrated. Until then the game will show a loading screen and time out.

## 📖 Story

You inherit your grandmother's haveli. The villagers say a *bahu* — a bride — died there long ago, and her spirit still walks the halls at night. Three diyas must be lit to free her. But the dark is not empty, and the Mohini does not want to be freed.

## ✨ Features

### Atmosphere & Horror
- **First-person 3D** haveli interior with dim, flickering lighting
- **Vignette + blood overlay** for tension and damage feedback
- **Hiding spots** — lockers, beds, drums, and *parda* (curtains) with distinct full-screen overlays
- **"Eyes opening"** intro animation before the game begins
- **Three-language boot screen** with a 15-second timeout fallback

### Gameplay Systems
- **Objective tracker** — light all diyas to win
- **Torch battery** — light drains over time, find spares
- **Himmat (courage)** meter — drains near the ghost
- **Saans (breath)** meter — you must hold it when the ghost is close
- **Collectible diyas** — 3 scattered across the haveli
- **Active items** — Torch (F), Bell (G), Bangle (Q)
- **Hiding mechanic** — crouch in lockers/beds to break line-of-sight

### Mobile-First Controls
- **Virtual joystick** (left half of screen)
- **Action buttons** — Interact (E), Run, Torch, Bell, Bangle
- **Fullscreen & pause** buttons in top-right
- **Rotate-to-landscape overlay** (portrait detection)
- **Safe-area insets** for notched phones
- **Backdrop blur** on touch buttons

### UI / UX
- **Bilingual interface** — English, Hindi, or mixed (Devanagari + Roman Hindi)
- **Settings menu** — volume, brightness, language, and accessibility sliders
- **Credit bar** pinned to the top of every menu with Instagram + GitHub links
- **Red glitch title** animation on the main menu
- **`localStorage` persistence** for language and options

## 🕹 Controls

### Desktop
| Key | Action |
|-----|--------|
| `W A S D` | Move |
| `Mouse` | Look |
| `Shift` | Run |
| `E` | Interact / pick up |
| `F` | Torch |
| `G` | Bell |
| `Q` | Bangle |
| `Esc` | Pause |

### Mobile
- **Left half of screen** — virtual joystick
- **Right side buttons** — Interact, Run, Torch, Bell, Bangle
- **Top-right** — Pause, Fullscreen
- **Rotate to landscape** to play

## 🛠 Tech

- **Three.js r160** via import map (jsDelivr CDN)
- **`es-module-shims`** for older browsers
- **GLTFLoader** for the Mohini ghost model
- **`BufferGeometryUtils`** for merging static geometry
- **Vanilla HTML/CSS/JS** — single file, no build step
- **`env(safe-area-inset-*)`** for notched phones

## 📁 Structure
