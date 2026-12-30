# okLCh Ramp Studio

`okLCh Ramp Studio` is a single-file browser tool for building perceptually uniform color ramps and exporting them as ready-to-use tokens.

It is designed for UI and design-system work where HSL-style ramps often feel uneven. You shape a ramp in perceptual lightness, chroma, and hue, then export sRGB hex values for CSS, JSON, SCSS, or Tailwind-style configs.

The interaction model is inspired by digital audio tools: the chroma curve behaves a bit like an EQ envelope, while gamut compression works like a gentler color-domain compressor that reins peaks back into range without flattening the whole signal.

<figure>
  <img src="samples/okLCH_ramps.png" alt="12-hue color system — RED through GRAY, 15 stops each">
  <figcaption>12-hue color system — RED through GRAY, 15 stops each</figcaption>
</figure>

## Quick start

Open [index.html](index.html) in a modern browser. There is no build step, no server, and no runtime dependency setup.

Click any swatch to copy its hex value. Use **Copy tokens** to copy the ramp, or the whole color family, in your preferred format. Your work is saved in the browser, with undo, redo and reset.

## What it does

- Generates ramps in **OKLCH** by default, with support for **SRLCH**, **CIELCH**, **LCHUV**, **JzCzHz**, and **Munsell**
- Applies a **D50**, **D65** or **D75** illuminant to any of those spaces
- Lets you shape chroma directly on top of the sRGB gamut for the current hue
- Matches a brand hex exactly and keeps it as one of the stops
- Supports lightness spacing modes for different ramp behaviors
- Offers gamut compression controls for handling out-of-sRGB colors
- Checks contrast between stops with **WCAG 2** or **APCA**
- Builds and exports a family of hues from the same curve

## Main controls

The chart and ramp stay in view while you adjust the controls beneath them, so you can watch the curve respond to every change.

### Chart

The colored shape is the sRGB gamut for the current hue: lightness runs left to right, chroma runs bottom to top, and empty space is outside sRGB. Drag the five handles to shape the curve, or focus one and use the arrow keys (hold Shift for larger moves). Each stop is marked on the chart and joined to its swatch. A dashed line shows how far a stop was pulled in to fit sRGB.

If you come from audio software, this will feel familiar: you are shaping a color response curve the way you might sculpt an EQ contour, deciding where the ramp stays restrained and where it blooms.

### Color

- **Match** (in the header) takes a brand hex, sets hue and peak, and keeps your exact color as a stop. The match is exact only in OKLCH under D65, so changing either one releases it.
- **Color space** and **Illuminant** (D50 Warm, D65 Normal, D75 Cool) switch the model behind the ramp while keeping your settings. For most web and product work, **OKLCH** with **D65** is the best default.
- **Hue** sets the base hue angle
- **Saturation** scales the full chroma curve up or down
- **Hue shift** rotates hue across the ramp so shadows and highlights can drift slightly
- **Compression** controls how much out-of-sRGB chroma is removed: at 100% each color is brought exactly to the gamut edge, and at lower values the channels are clamped, which can shift lightness and hue

If you want background on the available color spaces, use [docs/colorspaces.md](docs/colorspaces.md).

### Stops

- **Count**, **Darkest** and **Lightest** define the ramp
- **Spacing** controls how intermediate lightness values are distributed
- **Names** are 50 to 950, or 1, 2, 3. Eleven stops use the conventional 50, 100, 200 … 900, 950.

The available spacing modes are:

- **Even** for equal lightness steps
- **Ends** for more detail near black and white
- **Adjust** for a more perceptual distribution
- **Arc** for spacing that follows the curve shape
- **Prism** for a fixed 21-stop scale

### Curve

Presets give a starting shape. Select a handle to type exact lightness and chroma, use **Sharpness** to narrow or widen the shoulders, and turn on **Smoothing** for a cleaner single-peak shape when gamut limits clip unevenly.

## Family

Add hues that share the main ramp's curve, name them, and copy them all together. **Add neutral** creates a low-chroma ramp from the same settings.

<figure>
  <img src="samples/okLCH_saturations.png" alt="Saturation comparison — three levels per hue across the full Color System View">
  <figcaption>Saturation comparison — three levels per hue across the full Color System View</figcaption>
</figure>

## Output

The tool can export the main ramp or the whole family, as hex or `oklch()` values, in these formats:

- CSS custom properties
- Tailwind 4 theme variables
- Tailwind 3 config objects
- SCSS maps
- JSON
- A plain list

## Documentation

This README stays intentionally short. For deeper reference:

- [docs/colorspaces.md](docs/colorspaces.md) explains the supported color spaces and illuminants
- [docs/chroma-curve-math.md](docs/chroma-curve-math.md) documents the spline, curve parameters, and gamut math

## Browser support

Requires a modern browser with:

- Canvas 2D API
- Clipboard API
- support for the CSS `light-dark()` color function

The generated hex output is standard sRGB and is safe to use anywhere hex colors are accepted.

## File structure

The app is a single file. It loads the [Excon](https://www.fontshare.com/fonts/excon) typeface from the Fontshare API and falls back to Helvetica or Arial offline:

```text
index.html
README.md
LICENSE
docs/
samples/
```

## License

Released under the [MIT License](LICENSE).
