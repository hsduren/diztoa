# How to Invert a Picture Online and Keep the Background Transparent

[简体中文](invert-transparent-png.md)

The whale on the right is black. To use it on a dark cover, we wanted a white whale with the narrow gaps in its belly still open. The peach and teal backgrounds below make those gaps visible.

![Original black whale on peach at right and the inverted white whale on teal at left](images/invert-transparent-png/compare.jpg)

## Check the source first

Slide your PNG across two colors. Watch the gaps between the waves. If the color underneath shows through, those pixels are transparent. If a white rectangle moves with the whale, find the transparent original or remove the background first. Inverting an opaque white background will turn it black.

## Invert the PNG in Diztoa

1. Open [Diztoa Invert Image](https://diztoa.com/invert-image/), click **Choose image**, and select your transparent PNG.
2. Under **Negative**, select **Color**. Set **Strength** to **100%**. At 51% our black whale was still gray.
3. Press **Hold for original** to see the black outline. Release to see the white version. Select **PNG** and click **Download image**.

## Check the file you saved

Place the exported file over a split background. Drag the whale sideways and watch the narrow gaps below the eye and between the waves. The color in each gap should change as it crosses the boundary.

![One exported white whale spans two background colors visible through the gaps](images/invert-transparent-png/result.jpg)

We compared the alpha channels of the two 2,000 × 1,560 PNGs. All 3,120,000 values matched, including 34,237 partially transparent pixels. Every visible pixel went from black to white.

| What you see | What to check |
| --- | --- |
| The preview looks blank | Try a dark background. White artwork can disappear against white. |
| A white rectangle follows the whale | Diztoa fills transparent areas with white for JPG. Reopen the transparent original and export as PNG. |
| The lines stay the same color when you move the image | Zoom in on the original. Solid strokes will change color during inversion but stay opaque. |
