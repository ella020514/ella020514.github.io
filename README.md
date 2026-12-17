# WEN STUDIO — portfolio website

Personal portfolio of Wen (胡镜文), digital artist — Daz3D, Blender and Unreal Engine.

Live site: https://ella020514.github.io

One URL, two layouts: screens 760px wide or narrower get the phone layout, wider screens get the desktop layout. Nothing needs to be configured; the page switches by itself.

- **Entry page** — WEN STUDIO logo and loading bar, then ENTER (this click also unlocks the background music). Entering plays a blue chip-block transition that reveals the home page while the logo flies into the top bar.
- **Home** — fixed top bar (WEN STUDIO, page links, 简 / 繁 switch) and a rotary menu with a rendered 3D character (`hi/` wave, `look/` gaze, `ret/` turn-back frames). On desktop she follows the mouse over the menu; on phones she follows your finger.
- **About** — draggable profile card; turning it swaps to a second photo.
- **Environment** (was Works) — tilted ring of five videos (four UE scenes + the 2024 graduation game *Closed Loop Child*) (project name as the big title, scene number above it); click one to enlarge it over a frosted background. Phones/PCs that decode AV1 in hardware get `*.av1.mp4`, everything else gets the H.264 files.
- **Characters** — three Daz characters (Yoyo, Laura, Vela) on CD-style pedestals with profile and making-of notes. Each character's frames are packed into one file (`chars/*.pack.webp`) so they download in a single request.
- **Artbook** — 41 illustrations in a 3D card row; the centre one pops out, click it for the full image and a bilingual one-line note (`album/NNs.webp` for the row, `album/NNl.webp` for the full view).
- **Ads** — `ads/`: Mob Control-style vertical UA ad (raw render vs final cut), personal practice.
- **Props** — `props/`: two items switched by tabs (01 Nightstand `n_*`, 02 House `h_*`); each has a chaptered video and process shots.
- **Contact** — email and WeChat (each with a copy button), ArtStation, LinkedIn, Instagram.
- **Fonts** — all web fonts are self-hosted in `fonts/` (no Google Fonts request). The Chinese font is subset to the characters the page uses; regenerate it after adding new Chinese text.
- **Music** — `audio/bgm.mp3`, toggle in the top bar.

## Run locally
Open it through a local server rather than double-clicking `index.html`:

```
python3 -m http.server
```
