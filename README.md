# 🎨🖍️ Color Fun

A magic-marker **coloring game** for **preschoolers (ages 3–5)**. Every page is a **procedurally generated** black-outline coloring-book drawing (robots, flowers, bugs, houses, vehicles, trees, towers, suns — never the same twice); just **move the oversized marker** over the page (no press needed) and the colors magically reveal underneath. When it's mostly colored and you pause, the toy **comes to life, does a little wiggle-dance, and parades off the page**, then a new page loads.

**▶️ Play it here:** https://ynsbiz3502.github.io/coloring-fun/

## What it does
- 🖍️ **Oversized marker** follows your finger/mouse; hold and scribble to reveal the picture — no need to stay in the lines, so it's forgiving and fun for little hands.
- 🔴🔵🟡 **Primary colors** — the toys (rocket, house, car, boat, flower, balloon) are drawn in red, blue, and yellow with bold black outlines.
- 🎉 **Comes to life** — color the majority and pause a moment (or finish it) and the toy grows googly eyes, wiggle-dances, showers confetti, and slides off; a fresh page appears.
- ⭐ **Dopamine every few seconds** — sparkles and chimes as you color, milestone bursts at 25/50/75%, spoken praise, and a growing star count.
- 🏠 **Main menu** links straight to the other games: **Bubbles**, **Shapes**, and **Music**.
- 🔀 Toys appear in a **random order** each time.

## Learning goals
- Color and **primary-color** recognition, cause-and-effect, and fine-motor "drawing".
- Recognizing simple shapes and objects.

## Tech & reuse
- A single `index.html` — **no build step, no dependencies, no external assets.**
- Reuses the **Shape Builders** toy artwork (SVG shapes) recolored in primary colors, plus the come-to-life googly-eye skit, and the shared Web-Audio chimes / SpeechSynthesis voice.
- The "reveal" effect uses a canvas cover the marker erases (`destination-out`), with a small offscreen mask to track how much has been colored.
- Hosted free on **GitHub Pages**.

Made with ❤️ for little artists. Best with sound on 🔊.
