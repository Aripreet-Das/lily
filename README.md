# Lily — A Digital Bouquet

A procedural WebGL lily flower animation. Blue petals swaying in a simulated breeze, coded as a gift that never wilts.

![Lily Bouquet](lily.html)

## Live Demo

Open [`lily.html`](lily.html) in any modern browser — no build step, no dependencies, just a single file.

Or host it anywhere static (GitHub Pages, Netlify, Vercel) and share the link.

## What's Inside

- **Parametric petal surfaces** — each petal grown from a centerline curve with twist, ruffle, and width variation
- **Point-cloud rendering** — ~200k points for petals, no triangles, no UVs, natural translucency
- **Vertex shader animation** — breathing, ripple, grain shimmer, and hair sway all on GPU
- **Procedural scene** — 3 hero lilies, 1 wilted lily, 1 bud, 5 leaves, quadratic-bezier stems
- **Deterministic seed** — same beautiful arrangement every time
- **~340 lines** — single HTML file, zero dependencies

## Controls

| Key | Action |
|-----|--------|
| Mouse move | Subtle camera parallax |
| Space | Pause / resume animation |

## Tech Stack

- Raw WebGL 1 (no Three.js, no libraries)
- LCG PRNG for deterministic variation
- Flat `Float32Array` buffers (position, color, vector, seed, flag)
- Layered rendering: opaque points → blended lines → hairs with depth bias
- Custom perspective projection in vertex shader

## Why Blue?

Changed from the original crimson/pink palette to shades of blue — deep blue, mid blue, pale cyan — because blue lilies don't exist in nature, making this bouquet impossible in the real world. A small magic for a digital gift.

## License

MIT — share freely, modify, gift onward.

---

*Made with code for someone special.* 💙