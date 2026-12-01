# Representative Derived Semantic Segmentation Masks

This directory contains four representative **single-channel 8-bit integer semantic segmentation masks** (`2048 x 1024`, 2:1 equirectangular aspect ratio)—one from each of the four evaluated cities:

| File | City | Sampled Corridor | Resolution | Format |
| :--- | :--- | :--- | :--- | :--- |
| `istanbul_bagdat-1-118_mask.png` | Istanbul | Bağdat Avenue (`bagdat-1`) | `2048 x 1024` | 8-bit grayscale (`0..3`) |
| `marseille_marsilya-1010_mask.png` | Marseille | City Centre (`marsilya`) | `2048 x 1024` | 8-bit grayscale (`0..3`) |
| `munich_munih-leopold-146_mask.png` | Munich | Leopoldstraße (`munih-leopold`) | `2048 x 1024` | 8-bit grayscale (`0..3`) |
| `paris_paris-champs-102_mask.png` | Paris | Champs-Élysées (`paris-champs`) | `2048 x 1024` | 8-bit grayscale (`0..3`) |

## Pixel Encoding Schema

Each pixel stores an integer class ID in `{0, 1, 2, 3}` (note: when opened in a standard image viewer without color-mapping, values `0..3` appear nearly black because intensities are near zero out of `255`):

- `0`: `background`
- `1`: `pedestrian`
- `2`: `road`
- `3`: `vehicle`

> **Proprietary Imagery Notice:** These files contain **only** author-curated integer class indices generated via box-prompted Segment Anything Model (SAM) refinement and manual dual-annotator verification. No proprietary Google Street View RGB imagery is included or embedded in these files.
