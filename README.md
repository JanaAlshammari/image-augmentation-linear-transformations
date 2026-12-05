# MATH-304 Linear Algebra – Linear Transformations of an Image

A simulation of how image data augmentation creates new training images for machine learning. To the computer an image
is a matrix of numbers; rotating, scaling, shearing or reflecting it is a linear transformation T(x) = Ax with a 2x2 matrix A,
and every transformed copy is a new training image with the same label. Built for MATH-304: Linear Transformations and
Change of Basis, using the notation and matrices of the lecture.

**Live demo:** [Open the app](https://janaalshammari.github.io/image-augmentation-linear-transformations/)

Just click the link. Nothing to download or install. It works in any modern browser.

- **"What is this?" card** under the header: three short steps (image = matrix, transformation = 2x2 matrix, new training
  image with the same label). It is open on the first visit; when you close it, the browser remembers that (localStorage,
  ignored if the browser blocks it). With the card closed the main screen fits 1280x720; with it open the page scrolls.
- **(?) help icons** next to every control (rotation, scale, shear, reflection, order, separate kx and ky, pixel sampling,
  display quality, image matrix, det A, Random augment): one or two plain-English sentences. Hover, focus or tap to show;
  click or tap again (or anywhere else) to close. The box always stays inside the window.

- **Main screen** (fits 1280x720 without scrolling): the original and transformed images; sliders for rotation θ, scale k
  (or separate kx and ky) and shear k; the **Reflection** select (slides 16-17); Order with a hint that appears only when the
  order really changes A (it shows both matrices); the final matrix A with each step matrix and a det A chip; and the image matrix.
- **Image matrix:** the card fills the right column and the whole N x N table (8, 16, 32 or 64) always fits without scrollbars:
  the square cells are sized from the space available. Cells of about 24 px or more show their numbers; smaller cells
  (usually N = 32 and 64) form a color heat map, and hovering over a cell shows its row, column and value.
  Gray / R / G / B, Original / Transformed, a thin 0-255 legend, and a full-window, zoomable **Expand** view.
- **Pixel sampling:** "Blocky (nearest)" or "Smooth (bilinear)", the way a new pixel is read between old pixels.
- **Display quality** 16, 32, 64, 128, 256, 400, 600 or 800 px (default 600), each labeled with its resolution, e.g. "600 px (600 x 600)".
  At 16, 32 and 64 px the pictures are drawn with crisp square pixels, so the image visibly *is* the matrix.
  At 32 px or less the table size is forced to the same N and shows the **exact pixel values** ("Exact pixel values (N x N)").
- **Pixel inspector:** hover over either image to see the real pixel values of the 8 x 8 patch under the mouse
  (selected channel). Click to pin it, click again to unpin.
- **Random augment:** 6 numbered thumbnails of the same image ("The label stays the same"). Under each, plain-word chips in the
  control colors: violet "Rotate 17°", emerald "Scale x1.08", amber "Shear -0.12", pink "Flip left-right" / "Flip top-bottom"
  (near-zero operations get no chip). Hover (or tap) for a card with the details, A and det A. **Click a thumbnail to load it into
  the controls**: the sliders, the Reflection select, the main images and the matrix card then show exactly that variation.
- **Below the fold:** the Random augment card and a **More tools** section (plane view with the unit square, point checker,
  the lecture examples from slides 9, 18 and 19, and a side-by-side comparison of both orders).
- **Color code:** rotation = violet, scaling = emerald, shear = amber, reflection = pink, final A = blue.

Earlier versions are kept: `index-v1.html` (detailed grayscale version), `index-v2.html` (simplified grayscale version),
`backup/index-v3.html` (color version with flip buttons), `backup/index-v4.html` (Reflection select, scrolling table) and
`backup/index-v6.html` (auto-fit table and new augment card, before the intro card and help icons).

## How to run

Double-click `index.html`. It opens in any modern browser (Edge, Chrome, Firefox).
You don't need to install anything, there is no build step, and it works without internet. All images are processed in your
browser and are never uploaded.
In a normal browser window the images shrink a little so the main screen still fits; press F11 for full size.

## The math used

- **Linear transformation:** T(x) = Ax. A is the standard matrix of T. Its columns are T(e1) and T(e2), with e1 = (1, 0), e2 = (0, 1).
- **Matrices** (θ counterclockwise positive):
  rotation [[cos θ, −sin θ], [sin θ, cos θ]]; expansion / contraction diag(kx, ky); shear [[1, k], [0, 1]].
- **Reflections** (one select, applied last, letter F):
  through the x1-axis [[1, 0], [0, −1]] (flips top and bottom); through the x2-axis [[−1, 0], [0, 1]] (flips left and right);
  through the line y = x [[0, 1], [1, 0]]; through the origin [[−1, 0], [0, −1]] = −I.
  The first three have det A = −1 (orientation flipped). The origin reflection has det A = +1:
  **reflection through the origin = rotation by 180 degrees** (cos 180° = −1, sin 180° = 0).
- **Composition:** if T1 (matrix A) acts first and T2 (matrix B) second, then T = T2 T1 has matrix BA. The reflection is applied last,
  e.g. A = F H S R. Rotation and shear do not commute; uniform scaling commutes with both.
- **Determinant:** det A ≠ 0 means A is invertible. |det A| is the area scale, and det A < 0 means the orientation is flipped.
- **Coordinates:** the origin is at the center of the image, x points right and y points up. Moving the origin is a translation,
  which is not linear, so it is not part of A.
- **Two layers:**
  - *Display layer:* the center square of the picture at the chosen quality (16 to 800 px) in color (R, G, B).
    A large photo (for example 4000 x 3000) is downscaled to this working copy; the label still shows its real size.
    The transformed picture is computed by inverse mapping: for each output pixel p', read the input at p = A⁻¹p'
    ("Smooth (bilinear)" by default, or "Blocky (nearest)"); points outside the image become black.
  - *Matrix layer:* the table is the N x N block average (N = 8, 16, 32 or 64) of the shown picture, so the two always agree.
    When the size is not a multiple of N (for example 600 / 64), the blocks differ by at most one pixel.
    When N equals the image size (quality 16 or 32), every block is one pixel, so the table holds the exact pixel values.
- **Random augment:** θ in [-30°, 30°], one scale k in [0.8, 1.2], shear in [-0.3, 0.3], and with 50% chance a reflection
  through the x1-axis or the x2-axis; A = F H S R, the same inverse mapping, black outside the image. The values are rounded to
  the slider steps (0.1°, 0.01) so that a click loads them exactly.
- **Smooth sliders:** while a slider is dragged, the picture is computed at 300 x 300 (or at the quality, if smaller); when it is
  released, it is recomputed at full quality. The 32 x 32 and 64 x 64 tables update on release.

## Self-tests

When the page loads, 19 `console.assert` tests run: slides 9, 18 and 19, det of a rotation = 1, A·A⁻¹ = I,
"BA means A first", image tests, and the reflections (origin = −I with det +1, T(2,3) = (−2,−3) through the origin,
(2,3) → (2,−3) through the x1-axis, det −1 for the other three). The corner shows "✓ 19/19 tests".
Details are in the browser console (F12).
