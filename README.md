# 程序紋理材質實驗室 (procedural-textures)

Single-file zh-Hant educational site: procedural material lab.

- Value noise, gradient (Perlin-style) noise, fBm, Voronoi (F1/F2 + cell value), domain warping
- Presets: fBm clouds, warped fluid, Voronoi cells, wood, marble, checker, brick
- Normal map derived from the height field by central differences (unit-length normals)
- Seamless tiling mode (wrapped lattices / integer frequencies) with on-page seam-error statistic and 2×2 tiling preview
- Seed/scale/octaves/warp/normal-strength controls, resolution select, PNG export of the current view
- No external dependencies; everything is synthesized per-pixel on canvas

Approximations are labelled on-page: procedural teaching approximation, not measured PBR material data.

Open `index.html` in a browser. Core math is exposed as `window.__app` for tests.
