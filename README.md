# Portfolio Effects

Three effects from my video-editor portfolio, each as a small standalone demo you can open, read and copy.
Plain HTML, CSS and JavaScript. No framework, no build step, no install.

| | Effect | What it does |
|---|---|---|
| 🪪 | [`01-id-card`](01-id-card/) | A crew-pass ID card hangs on a lanyard, drops in and bounces. Grab it, pull it, throw it. |
| 🕷️ | [`02-hero-reveal`](02-hero-reveal/) | Hover a photo and a round lens reveals you as Spider-Man, Batman or any hero. |
| 🫧 | [`03-lets-collab`](03-lets-collab/) | A glossy 3D button floats at the bottom. Liquid goo reaches out and grabs your cursor. |

**Live example:** https://jaman-mahi-portfolio.vercel.app
**Free guide + Claude PDF:** https://portfolio-guide-free.vercel.app

---

## Run it

Download the repo (green **Code** button → **Download ZIP**), unzip, then start a tiny local server in the folder:

```bash
python -m http.server 8000
```

Open http://localhost:8000. (Opening the files by double-click mostly works too, but the 3D button needs a server.)

## Make it yours

Every demo has a `CONFIG` block at the top of its `<script>` and colour variables at the top of its `<style>`. Change those first.

### 01 · ID card
- `CONFIG.name`, `role`, `code`, `strapText`: the text on the card and strap.
- `CONFIG.photo`: your face photo. Move or zoom it inside the frame with `.card__photo img { top; width }`.
- `CONFIG.anchorX`: where the strap hangs from (0 = left, 1 = right).
- Physics: `GRAVITY`, `DAMPING`, `MAX_SPEED`, `SEGMENTS`.

**How it works:** the strap is 12 points joined by sticks (Verlet integration). Each frame every point keeps its speed, gravity pulls it down, then the sticks are pushed back to their length. The card is 4 more points held in a rigid rectangle. The strap is an SVG path drawn through the points, with the text on a `textPath`. Dragging pulls the grabbed spot of the card toward the pointer.

### 02 · Hero reveal
- `CONFIG.normal` and `CONFIG.hero`: your two photos. **Same size, person in the same place.**
- `size`, `pressSize`, `smooth`: lens size and how it follows.

Make the hero photo with an AI image editor (Gemini works best) using your normal photo:

> Edit this photo. Keep everything exactly the same: same person, same pose, same framing, same crop, same background, same lighting and camera angle. Only change the person into **[HERO]**: full [HERO] mask and suit, realistic fabric and detail. Same image size. Photorealistic. No text.

**How it works:** the hero photo sits on top of the normal one, hidden by a CSS `mask-image: radial-gradient(circle ...)`. JavaScript moves the circle with the mouse and eases its size, so only a round "window" of the hero photo shows.

### 03 · Let's collab
- `CONFIG.label`: text on the button. `CONFIG.link`: where a click goes (WhatsApp, email, a section).
- `--collab-y` in the CSS: how high it floats.
- `CONFIG.speedTest`: off in the demo so you always see the 3D. **Turn it on for your real site**: slow graphics chips then get the light CSS pill, so the page never lags.

**How it works:** the 3D goo is a WebGL2 raymarching shader running in a transparent `<iframe>`. The iframe ignores the mouse, so the page forwards pointer moves with `postMessage`, and a real `<a>` link sits exactly over the 3D pill. It loads last, tests the graphics chip first (if a goo frame takes over 10 ms it falls back to a plain CSS pill), and phones always get the CSS pill so nothing lags.

## Credits & license

- The 3D goo button is **Venom Button by [exteestudio](https://github.com/exteestudio/venom-button)**, MIT licence. `03-lets-collab/venom.html` is adapted from it (transparent background, label from the URL, input from the parent page). Its licence is in `03-lets-collab/LICENSE`. Keep it if you use it.
- Everything else: MIT, see `LICENSE`. Use it, change it, ship it. A credit or a tag is appreciated but not required.
- The photos are mine. Please replace them with your own.
