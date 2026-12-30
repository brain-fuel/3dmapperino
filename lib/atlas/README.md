# Atlas library

The five Wavelet modules in this directory form a standalone source library. The application owns the maps, dates, UI, search and datasets. The library depends only on its own modules and the Wavelet browser numeric primitives. Its integer topology module runs directly with `wvl exec`.

| Module | File | Imports | Use |
| --- | --- | --- | --- |
| AtlasGeo | [geo.rs.wvl](geo.rs.wvl) | Browser | Frames, projection, navigation and geodesic distance |
| AtlasPaths | [paths.rs.wvl](paths.rs.wvl) | AtlasGeo, Browser | Spatial indexes, paths and point selection |
| AtlasRaster | [raster.rs.wvl](raster.rs.wvl) | AtlasGeo, Browser | Texture coordinates, elevation and raster sampling |
| RasterPlane | [planes.rs.wvl](planes.rs.wvl) | Browser | Strided planes, resampling, convolution, gradients, distance transforms, palettes and compositing |
| AtlasTopology | [topology.rs.wvl](topology.rs.wvl) | None | Integer grids, shared arcs, rings, holes, intersections, adjacency and simplification |

## Use a module

The [project manifest](../../wavelet.rs.wvl) names the files relative to the project root. Page and browser-test targets supply Browser automatically. To use the paths module in another project, include both `geo.rs.wvl` and `paths.rs.wvl` in the target's sources and import the required names. Keep module names unchanged when moving the source directory.

For a standalone browser bundle, set `WVL_STDLIB` to the standard library that came with your compiler and run from the Bible Atlas root.

```sh
out=$(mktemp -d)
wvl web bundle "$WVL_STDLIB/browser/browser.rs.wvl" lib/atlas/*.rs.wvl -o "$out/atlas.mjs"
```

No application files, imagery or network access are required for that build.

## Test the library

```sh
wvl project . topology
wvl project . planes
wvl project . browser
```

The topology check expects 42. The other targets use a local browser. See [integration and data checks](../../docs/atlas.md) for the rest of the application.

The topology module accepts ordered linework and supports pairwise noding, single-seam union and strictly contained difference. It cannot yet perform general polygon overlays. Simplification validates shared boundaries and rolls back invalid moves.

The library is [MIT licensed](LICENSE) to goforge.dev. [Geographic data and artwork](../../docs/data.md) have separate terms.
