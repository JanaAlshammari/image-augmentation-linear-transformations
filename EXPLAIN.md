# How the code works (index.html)

**Screen.** The header has the subtitle ("A simulation of how image data augmentation creates new training images for machine
learning"), Reset and Random augment. Under it is the collapsible **"What is this?"** card with 3 steps. The toolbar has upload,
sample, **Display quality** (16 to 800 px, each labeled like "600 px (600 x 600)") and **Pixel sampling** (Blocky (nearest) /
Smooth (bilinear)); details about an uploaded photo are in the (i) icon. Every control has a small **(?)** help icon.
The footer says the code was written with AI assistance and that images never leave the browser. Below are the
original and transformed images, then the controls: θ, k (or kx and ky), shear, the **Reflection** select, and Order (the hint with
both matrices appears only when the order changes A). On the right: the **A** card and the **Image matrix** card, which fills the
rest of the column. Below the fold: the **Random augment** card and **More tools**.

**Color code.** Rotation R is violet, scaling S is emerald, shear H is amber, the reflection F is pink, and the final A is blue.
The det A chip is green (> 0), pink (< 0) or red (≈ 0, with a warning). The augment chips use the same colors.

**Two layers.**
- *Display layer:* the center square of the picture at the chosen quality, stored as `{ size, r, g, b }`.
  At 64 px or less the canvas uses crisp square pixels (`image-rendering: pixelated`). The origin "+" is drawn on top of the canvas,
  so the canvas holds exactly the layer's pixels.
- *Matrix layer:* N x N block averages of the display layer (`blockAverage`). At quality 32 or less N = quality, so every block is
  one pixel: the table shows the exact pixel values.

**Script parts.**
1. **Matrix math:** rotation, scale, shear and reflection matrices; `multiply2x2(B, A)` = BA; `det2x2`; `invert2x2`; `buildSteps`, `composeSteps`.
2. **Sampling:** `pixelToCoord` (origin at the center, y up), `sampleNearest`, `sampleBilinear`, `transformGrid`.
3. **Self-tests:** 14 original checks plus 5 reflection checks (`runReflectionTests`).
4. **Layers:** `transformChannels` = inverse mapping p = A⁻¹p' with the part 2 sampling functions. `canvasFromImage` downscales a big photo.
5. **Rendering:** `render(preview)` redraws everything (a 300 x 300 copy while dragging). `fitTable` makes the square cells as large as
   the card allows: cells of 24 px or more show numbers, smaller ones are a heat map with a hover tooltip (`setupCellTip`). Expand uses
   the same function times the zoom slider. The **pixel inspector** (`showInspector`) shows the real 8 x 8 patch under the mouse.
6. **Help and intro:** each (?) is a `<button class="help" data-help="...">`. `setupHelp` shows the text in one floating box
   (`#helpTip`): on hover or focus, a click keeps it open, a second click or a tap elsewhere closes it (so it works on touch).
   `placeHelp` puts it below the icon, or above when there is no room, and keeps it inside the window. Matrices in the text
   are shown in a monospace font. `setupIntro` opens the intro card unless localStorage says it was closed; both reads and
   writes are inside try/catch, so a browser that blocks storage simply shows it open.
7. **Events and augment:** `randomAugment` makes 6 parameter sets (rounded to the slider steps); `showAugments` draws them with
   `buildSteps` + `composeSteps` (A = F H S R), adds the chips (`chipsHTML`, near-zero operations hidden) and the tooltip
   (`thumbTipHTML`). A click calls `loadAugment`: it sets the sliders and the Reflection select, redraws, highlights the thumbnail,
   scrolls up and shows a toast.

# 7 talking points for a 3-minute demo

1. **The image is a matrix.** Open "What is this?" for the 3-step idea. Set Display quality to 16 px: the picture is a grid of 16 x 16 squares, and the table shows the exact
   numbers. Back at 600 px, the table shows 8 x 8 block averages; at 64 x 64 it becomes a heat map that looks like the picture.
2. **The origin is the center, so there is no translation in A.** Turning pixel indices into (x, y) is a translation, and a translation
   is not linear (f(x) = x + 1 has f(0) ≠ 0). So it only converts coordinates and is not part of A.
3. **Columns of A are T(e1) and T(e2).** In the plane view, the unit square becomes a parallelogram whose sides are the columns of A.
4. **Reflections (slides 16-17).** The x1-axis, x2-axis and y = x reflections make det A = −1 (pink chip, orientation flipped).
   The origin reflection is −I with det +1: **reflection through the origin = rotation by 180 degrees**. Slide 18 sets y = x: T(3,4) = (4,3).
5. **Why the order matters:** rotation and shear do not commute, while uniform scaling commutes with both.
   With θ = 30 and shear 1 the hint shows H S R ≠ R S H; set either one to 0 and the hint disappears.
6. **det A.** It is the area scale. Drag the scale to 0: det A = 0, the red chip and warning appear, and the inverse mapping fails.
7. **Why it matters: data augmentation.** Random augment makes 6 variations; the label stays the same, which is how CNNs get more
   training data. Hover a thumbnail for its numbers, click it to load it into the controls. Switch Pixel sampling to
   Blocky at 32 px to see why the new pixels must be read between old ones.
