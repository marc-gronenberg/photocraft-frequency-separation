# Frequency Separation for PhotoCraft

A free one-click action that sets up frequency separation in [PhotoCraft](https://github.com/storytold/photocraft), the open-source Photoshop alternative.

It splits your portrait into two layers:

- **Low Frequency** – color and light. Even out redness and blotchy skin here (Lasso Tool with feather + Gaussian Blur).
- **High Frequency** – texture, pores and fine lines. Fix wrinkles here with the Healing Brush (Sample: Current Layer).

Video tutorial: Beauty Retouching in PhotoCraft – Part 2: Frequency Separation (YouTube, Marc Gronenberg)

## Install

1. Download `Frequency Separation.atn`
2. In PhotoCraft: **Window › Actions**
3. Panel menu › **Load Actions…** › choose `Frequency Separation.atn`

## Use

1. Open your portrait and select the image layer
2. Select the action **Frequency Separation** and press **Play**
3. In the Gaussian Blur dialog, raise the radius until the pores just disappear (usually 4–10 px, depending on resolution)

## What the action does

1. Duplicates the active layer twice: *Low Frequency* and *High Frequency*
2. Low Frequency: Gaussian Blur (dialog opens)
3. High Frequency: Apply Image from Low Frequency – Add, Invert, Scale 2, Offset 0 – blend mode Linear Light
4. Puts both layers into a group *Frequency Separation* and selects High Frequency

Combined, the two layers look exactly like the original (16-bit: identical, 8-bit: max. 1 tonal value difference).

## Compatibility

Tested in PhotoCraft (desktop). It uses the Photoshop action format, but it has not been tested in Adobe Photoshop.

## License

MIT
