# 🧟 Zombie Home Defense — Audio-First 2D Survival Game

A 2D HTML5 Canvas survival & base-defense game featuring **3D spatial audio**, **Thai voice narration (TTS)**, and **eyes-free accessibility** so both sighted and visually impaired players can defend their home against waves of zombies.

---

## ✨ Key Features
- **Wave-Based Defense & Upgrades:** Battle 4 zombie archetypes (Normal, Fast, Armored, Boss) across 3 difficulty levels (`normal`, `hard`, `nightmare`). Unlock and upgrade 4 weapons (Pistol, Shotgun, Assault Rifle, Sniper) plus fence, house HP, and an Auto-Turret.
- **3D Spatial Audio (Web Audio API):** Uses `StereoPannerNode` to pan zombie groans, radar pings, and combat SFX left/right based on real-time enemy coordinates.
- **Accessibility & Eyes-Free Play:**
  - **Auto-Aim (`A`) & Keyboard Combat:** Shoot the nearest zombie from anywhere on the canvas or with `Space`.
  - **Thai TTS + BGM Auto-Ducking:** Background music automatically lowers in volume while voice announcements speak.
  - **Screen Reader & Focus Management:** Live announcements (`#sr-announcer`), WAI-ARIA tablists, modal focus traps with `inert` background, and Haptic Feedback (`navigator.vibrate`).
- **Persistent Progress:** Saves best day, best kills, and audio/accessibility preferences in `localStorage`.

---

## 🛠️ Tech Stack
- **Core:** HTML5 2D Canvas, CSS3, Vanilla JavaScript
- **APIs:** Web Audio API (`StereoPannerNode`), Web Speech API, Vibration API, `localStorage`

---

## 🚀 Run Locally
```bash
npx serve .
# or
python -m http.server 8000
```
