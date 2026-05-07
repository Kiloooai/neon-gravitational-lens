# Neon Gravitational Lens

Interactive black hole gravitational lensing simulation. A massive neon-ringed singularity bends light from background stars, creating Einstein rings, arcs, and duplicated images. Drag to move the lens; adjust mass to warp spacetime.

**Live:** https://kiloooai.github.io/neon-gravitational-lens

## Features

- **Point-mass lens** — Simulates light bending around a compact mass (black hole)
- **Einstein ring formation** — When a star aligns behind the lens, its light forms a ring
- **Multiple images** — Off‑axis sources produce two lensed images on opposite sides of the lens
- **Interactive lens** — Drag the black hole anywhere on the canvas
- **Adjustable parameters** — Mass (Einstein radius), star count, star size, glow radius, color mode
- **Source overlay options** — Show original star positions faintly or as outlines for comparison
- **Neon glow** — All elements rendered with neon colors and shadow blur

## Visual Behavior

The background is a random starfield. Each star's true position (source) is known. The lens equation for a point mass is solved to compute the two lensed image positions. Images are drawn as small glowing circles with neon colors. The black hole itself is a dark circle surrounded by a bright neon photon ring. As you move the lens, the star images shift and distort in real time, demonstrating gravitational lensing.

## Controls

| Slider/Select | Effect |
|---------------|--------|
| **Mass (Einstein R)** | Einstein radius in pixels; controls bending strength |
| **Stars** | Number of background stars (re-generates on change) |
| **Star Size** | Radius of lensed star images |
| **Glow** | Neon shadow blur radius |
| **Color Mode** | Rainbow, white, cyan, magenta, fire |
| **Show Source** | No / Faint / Outline — display original unlensed star positions |

Buttons:
- **Pause** — Stop animation
- **Center Lens** — Move lens back to canvas center
- **New Stars** — Regenerate random starfield

Mouse/touch: drag to reposition the black hole.

## The Physics (Simplified)

For a point mass, the deflection angle α(θ) = θ_E² / θ, where θ_E is the Einstein radius and θ is the angular distance from the lens. The lens equation: β = θ - α(θ), where β is the source position. Solving for θ gives two images at distances r₁ and r₂ from the lens along the line to the source:

- r₁ = (β + √(β² + 4θ_E²)) / 2
- r₂ = (√(β² + 4θ_E²) − β) / 2   (on the opposite side)

When β → 0, r₁ → r₂ → θ_E, forming an Einstein ring of radius θ_E.

## Running

Open `index.html` directly.

```bash
npx serve .
```

MIT License.
