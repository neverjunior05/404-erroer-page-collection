# 🚦 404 Gallery – Creative Error Pages

A collection of **5 creative, responsive 404 error pages**, each with a unique theme and a small CSS/JS animation. Built with plain HTML, CSS, and vanilla JavaScript — no frameworks, no external dependencies.

---

## 🧰 Tech Stack

| Technology | Usage |
|------------|-------|
| **HTML5**  | Page structure, inline SVG illustrations |
| **CSS3**   | Layout (Flexbox), animations (`@keyframes`), responsive design (`clamp()`, media queries), pseudo-elements (`::before`, `::after`) |
| **JavaScript** | Minimal — used only in the glitch theme for an extra random-burst effect. All other animations are pure CSS. |

---

## 📁 File / Folder Structure

```
404-gallery/
│
├── index.html                  ← Gallery homepage (links to all 5 themes)
├── 404-minimal.html            ← Theme 1: Minimal / Clean
├── 404-space.html              ← Theme 2: Space (twinkling stars, floating astronaut)
├── 404-glitch.html             ← Theme 3: Glitch / Broken Robot
├── 404-maze.html               ← Theme 4: Maze / Lost (wandering character)
├── 404-construction.html       ← Theme 5: Under Construction (progress bar, caution stripes)
├── README.md                   ← This file
└── screenshots/                ← (optional) Add screenshots here
    ├── minimal.png
    ├── space.png
    ├── glitch.png
    ├── maze.png
    └── construction.png
```

---

## 🚀 How to Run Locally

1. **Download or clone** the repository.
2. **Navigate** to the `404-gallery/` folder.
3. **Double-click** `index.html` — it will open in your default browser.
4. Click any theme card to visit that 404 page.
5. Each 404 page has a **"Back to Home"** button to return to the gallery.

> No server, bundler, or build step required. It's plain HTML + CSS + JS.

---

## 📸 Screenshots

*Add screenshots by placing `.png` files inside a `screenshots/` folder.*

| Theme | Preview |
|-------|---------|
| Minimal / Clean | ![minimal-theme](screenshots/minimal.png) |
| Lost in Space | ![space-theme](screenshots/space.png) |
| Glitch / Robot | ![glitch-theme](screenshots/glitch.png) |
| Maze / Lost | ![maze-theme](screenshots/maze.png) |
| Under Construction | ![construction-theme](screenshots/construction.png) |

---

## 🔍 Theme Overview

### 1. Minimal / Clean (`404-minimal.html`)
- Large, thin-weight "404" text.
- Short witty message: *"Oops… this page went on a coffee break ☕"*.
- Single rounded "Go Home" button.
- Lots of white space; soft card shadow.

### 2. Space (`404-space.html`)
- CSS-drawn star field with twinkling animation (`@keyframes twinkle`).
- Floating inline-SVG astronaut (`@keyframes float`).
- *"Lost in space — this page drifted off"* message.

### 3. Glitch / Broken Robot (`404-glitch.html`)
- Glitch text effect using `::before`/`::after` pseudo-elements with red/blue offsets.
- Shaking robot emoji (`@keyframes shake`).
- Dark background + neon green accent.
- Optional JS: random colour-invert burst every 4 seconds.
- *"⚠️ SYSTEM MALFUNCTION"* message.

### 4. Maze / Lost (`404-maze.html`)
- Inline SVG signpost with funny arrow labels (*"← Home"*, *"→ That way"*, *"↑ Nope"*).
- A small wandering character (CSS circle) that moves along a looping path (`@keyframes wander`).
- Dashed trail that pulses and rotates.
- *"You took a wrong turn 🧭"* message.

### 5. Under Construction (`404-construction.html`)
- Caution-tape border using `repeating-linear-gradient` and `border-image`.
- Bouncing hard-hat emoji (`@keyframes bounce`).
- Animated progress bar (0% → 85% loop) (`@keyframes progressLoad`).
- *"Page Under Construction 🚧"* message.

---

## 🌱 Future Improvements

- **Add more themes** – e.g., a retro terminal, a nature/forest theme, or a "page eaten by a dinosaur" theme.
- **Make theme selectable via query parameter** – so you can go to `index.html?theme=space` and it loads that theme directly.
- **Add a dark/light mode toggle** to each page for extra accessibility.
- **Convert to reusable React/Vue components** after students learn those frameworks.

---

## 📄 License

This project is for educational purposes. Feel free to use, modify, and share.
