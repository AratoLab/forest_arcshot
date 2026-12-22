# Forest Arcshot 🌲🎯  
**森林拋物線** — Scenic Wildlife · Slingshot Adventure

A cozy, Ghibli-inspired **slingshot physics game** that runs entirely in the browser.  
Drag anywhere to pull back the slingshot, release to launch, and hit the woodland animals across four hand-crafted forest stages.

**Zero build step** — just open `index.html`.

---

## Features

- **Physics-based slingshot** — drag-to-aim, realistic arc with gravity & wind
- **4 scenic stages**, each with unique art, wind, and soundtrack:
  1. 🐰 **晨曦草甸 / Morning Meadow**
  2. 🦊 **金秋楓林 / Golden Autumn Forest**
  3. 🦌 **落日山谷 / Sunset Valley**
  4. 🐼 **迷霧竹海 / Misty Bamboo Sea**
- **3 difficulty levels**: Easy 🌱 · Normal ⚖️ · Master 🔥
- **Star rating** system (up to 12 stars total) + high-score tracking
- **Bilingual UI** — English / 繁體中文 (one-click toggle)
- **Procedural Web Audio BGM** inspired by Studio Ghibli / Joe Hisaishi  
  (Morning Waltz, Autumn Whisper, Spirited Dream, Totoro Lullaby, etc.)
- Nature ambience, bird chirps, SFX toggle
- Soft storybook parchment UI with floating leaves & painted skies
- Progress saved in `localStorage`
- Fully responsive — works on desktop, tablet & mobile (touch-friendly)

---

## How to Play

1. Choose difficulty and (optionally) a music track on the title screen.
2. Select a stage or press **Play**.
3. **Drag** anywhere on the screen to pull the slingshot back.
4. **Release** to launch the projectile in an arc.
5. Hit the animals before you run out of shots.
6. Earn up to **3 stars** per stage. Clear all stages for a perfect 12/12.

Hint at the bottom of the screen:  
> 👆 Drag back anywhere to aim, release to launch!

---

## Tech Stack

| Layer        | Choice                                      |
|--------------|---------------------------------------------|
| Markup       | Single-file HTML5                           |
| Rendering    | HTML5 Canvas                                |
| Logic        | Vanilla JavaScript                          |
| Audio        | Web Audio API (procedural BGM + SFX)        |
| Fonts        | Zen Maru Gothic + Noto Sans TC              |
| Persistence  | `localStorage`                              |

No frameworks, no npm, no backend.

---

## Getting Started

```bash
git clone https://github.com/AratoLab/forest_arcshot.git
cd forest_arcshot

# Open in browser
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
