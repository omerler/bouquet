# Bouquet — 6D Iris Dataset Visualizer

A single-file 3D data visualization of Fisher's Iris dataset, rendered as a living flower bouquet.

**Live demo:** open `bouquet.html` in any modern browser (no build step, no dependencies to install).

## What you're looking at

150 flowers, each a real data point from the Iris dataset, mapped across 6 simultaneous dimensions:

| Channel | Dimension |
|---------|-----------|
| X position | PCA component 1 (73% variance) |
| Y position | PCA component 2 (23% variance) |
| Z position | PCA component 3 (4% variance) |
| Hue | PCA component 1 |
| Saturation | PCA component 2 |
| Lightness | PCA component 3 |

Flower **shape** encodes the raw measurements:
- Overall size → sepal length
- Openness (cup angle) → sepal width
- Petal elongation → petal length
- Petal spread → petal width

## Features

- PCA and t-SNE projection modes
- Hover any flower for its full data card
- i18n: English, Hebrew, Arabic, Persian, Spanish, Portuguese (RTL supported)
- 3D porcelain vase, organic curly stems, procedural leaf sprites
- Runs entirely in the browser — no server required

## Tech

Three.js r158 (ESM via CDN) · PCA from scratch · t-SNE from scratch · InstancedMesh · CatmullRom stems · Canvas 2D leaf textures

## License

MIT
