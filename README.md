# Bubu's Birthday Website ♡

A one-off, responsive birthday surprise for Bubu from Harry.  
**Birthday: 13 December 2026**

## New Features (Enhanced)

- **Password gate** — site unlocks only after correct password (default: `bubu`)
- **Envelope letter** — beautiful closed envelope that opens to reveal the letter
- **3 different letters / wishes** — switch between them with tabs
- **Polaroid-style photo gallery** — tilted polaroids with hover lift
- **Floating balloons** + soft ambient glows
- **Music** — tries to auto-play after unlock / first interaction  
  - Pause button works  
  - Auto-pauses when you leave the tab
- Overall more aesthetic animations & polish

## How to customize

### 1. Change password
Open `script.js` → find `CONFIG.password` and change it.

```js
const CONFIG = {
  password: "bubu",   // ← change this
  birthdayDate: "2026-12-13T00:00:00+05:30"
};
```

### 2. Edit the letters
In `script.js` inside the `LETTERS` object you can edit Letter 1, 2 and the Wish.

### 3. Add photos
Upload photos into the `images/` folder with these exact names:

- `jpg1.jpg` … `jpg5.jpg` (main)
- Optional: `jpg6.jpg` … `jpg10.jpg`

### 4. Add music
Put your song as `audio/music.mp3`

Browsers block autoplay until user interacts — after password unlock or first button click it will try to play.

## Deploy

### GitHub Pages
1. Push this folder to a GitHub repo
2. Settings → Pages → Deploy from branch → `main` / root
3. Site will be live at `https://username.github.io/repo-name/`

### Vercel
Import the repo → Framework: Other → Build command empty → Output directory `.`

---

Made with love for Bubu ♡  
13.12.2026
