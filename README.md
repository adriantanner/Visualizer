# Visualizer

Interactive 2D visual effects that run in the browser, with sliders to tune each one.

## Run it

Open `index.html` in any modern browser. It's a single file with no build step and no dependencies.

- Open a specific effect with `index.html#rings` or `index.html#paper`.
- Click or drag on the scene to move the center (radiating lines), or press and hold to close your eyes (paper flashes).
- Keys: space pauses, H hides the panel, F goes full screen. The animation fills the space beside the panel; Hide (top of the panel) gives it the whole screen.
- Settings are saved in your browser, and "Copy settings" copies the current values as text.

## Effects

1. **Radiating color lines** (done): wavy rings that slowly spread from the center on a light surface. Controls for line thickness, spacing, radiation speed, fade-out distance, wobble, and a repeating color pattern (default lime green, light red, electric blue) with hue, saturation and lightness sliders per color.
2. **Crumpled paper flashes** (done): starts on a white surface. Press and hold "Close eyes" (or hold B, or hold on the scene) to keep the screen eigengrau; on closing, it shows soft, jagged lines from the edges toward the center at once; they hold for 75 ms, then fade. While held, a gentle purple lava-lamp glow slowly drifts and morphs (this replaces the old "lightning to purple static" idea). Controls for color, thickness, linger time, fade-out time, jaggedness, line length, number of lines, start spacing and inset, breaks in the lines, direction variety, glow, branches (amount, spacing, alternating sides, levels, length, angle, thickness, brightness), and the glow (colors, strength, pattern size, how much is filled, swirl, movement speed, edge softness, fade-in time) and single-pixel rainbow visual static (amount, brightness). Moving any Lines or Color slider holds a live preview of the pattern on screen for 1.5 seconds.
3. **Top-to-bottom line scans** (done, `index.html#scans`): an eigengrau screen where a band of lighter or darker pixels sweeps from top to bottom every few seconds (or on "Scan now" / a click). Controls for darker ↔ lighter, band height, trail, edge softness, pixel speckle, pixel size, waviness, time to cross, pause between scans and pause randomness.
4. **Text fry** (see below)

More detail:

- **Text fry** (`index.html#text`): white lorem ipsum on eigengrau. Waves travel out from the center and make letters tremble by about a pixel in a semi-random, mostly outward direction before settling back. Letters toward the edges flicker to light gray, and single-pixel rainbow static sits over everything. Controls for text size, spacing, tremble distance, wave rate, speed and width, quiver, direction randomness, gray amount, start, shade and change rate, and static amount and brightness. Click or drag to move the wave center.

## Adding an effect

Each effect is an entry in the `EFFECTS` object in `index.html` with `params` (sliders are built from these), `presets`, `init`, `frame` and an optional `pointer` handler.
