# Atlas library

The Wavelet modules in this directory form a standalone source library. The application owns the maps, dates, UI, search and datasets. The library depends only on its own modules and Wavelet browser primitives. Its integer topology module runs directly with `wvl exec`.

| Module | File | Imports | Use |
| --- | --- | --- | --- |
| AtlasLayers | [layers.rs.wvl](layers.rs.wvl) | None | Ordered visibility and selection by stable ID |
| AtlasFeatures | [features.rs.wvl](features.rs.wvl) | AtlasLayers | Date readers, snapshot delivery, feature navigation and caching |
| LayerInk | [ink.rs.wvl](ink.rs.wvl) | AtlasFeatures, AtlasLayers, AtlasGeo, Browser, DOM, CanvasPaths | Project visible geometry and highlight the current feature |
| AtlasGeo | [geo.rs.wvl](geo.rs.wvl) | Browser | Frames, projection, navigation and geodesic distance |
| AtlasPaths | [paths.rs.wvl](paths.rs.wvl) | AtlasGeo, Browser | Spatial indexes, paths and point selection |
| AtlasRaster | [raster.rs.wvl](raster.rs.wvl) | AtlasGeo, Browser | Texture coordinates, elevation and raster sampling |
| RasterPlane | [planes.rs.wvl](planes.rs.wvl) | Browser | Strided planes, resampling, convolution, gradients, distance transforms, palettes and compositing |
| AtlasTopology | [topology.rs.wvl](topology.rs.wvl) | None | Integer grids, shared arcs, rings, holes, intersections, adjacency and simplification |
| AtlasPicking | [picking.rs.wvl](picking.rs.wvl) | AtlasFeatures, AtlasGeo, AtlasLayers | Reverse-order center and segment picks |
| AtlasViewport | [viewport.rs.wvl](viewport.rs.wvl) | AtlasGeo, Browser | Tile camera, Mercator projection and centre scale |
| AtlasBoundary | [boundary.rs.wvl](boundary.rs.wvl) | Browser, CanvasPaths, DOM | Ranked boundary strokes, highlights and clipped inner washes |
| AtlasVectors | [vectors.rs.wvl](vectors.rs.wvl) | AtlasViewport, AtlasGeo, Assets, CanvasPaths, DOM | Cached multipart paths for planar and spherical frames |
| AtlasDeck | [deck.rs.wvl](deck.rs.wvl) | AtlasPicking, LayerInk, AtlasFeatures, AtlasGeo, AtlasLayers | Compositing, picking, navigation and custom renderers |
| AtlasMenu | [menu.rs.wvl](menu.rs.wvl) | AtlasLayers, DOM, UI | Accessible layer controls, rebuilt when the ID list changes |

## Use a module

The [project manifest](../../wavelet.rs.wvl) names the files relative to the project root. Page and browser-test targets supply Browser automatically. To use the paths module in another project, include both `geo.rs.wvl` and `paths.rs.wvl` in the target's sources and import the required names. Keep module names unchanged when moving the source directory.

For a standalone numeric bundle, use the [pinned local kit](../../README.md#run-locally) and run from the Bible Atlas root.

```sh
export WVL_STDLIB="$PWD/node_modules/@goforgedev/wavelet/source/stdlib"
out=$(mktemp -d)
wvl web bundle "$WVL_STDLIB/browser/browser.rs.wvl" lib/atlas/{geo,paths,raster,planes,topology}.rs.wvl -o "$out/atlas.mjs"
```

No application files, imagery or network access are required for that build.

## Add a layer

Call `BibleAtlas.initWith(env, extend)` from a page entry point. It calls `extend` with the standard scene before creating the layer menu. Pass the resulting transitions through the normal BibleAtlas update and render functions.

```wvl
fn extend(s: Scene) -> Scene {
    let label = Entry("archive", "Archive survey", Topology(), false);
    attach(s, Source(label, "#884b75", survey))
}
```

Import `Entry` and `Kind` from AtlasLayers and `Scene`, `attach`, `Source` and `Features` from AtlasFeatures. Supply a pure `survey(period: Int) -> Features`. The demo uses a zero-based index into the nine eras. [SharedBorders](../../wvl/app/seams.rs.wvl) derives edges common to two distinct owners from matching quantized endpoints, in either direction. Differently sampled edges need noding before comparison.

Each `Feature(label, center, zoom, edges)` carries its own target and linework. Points take longitude then latitude in integer microdegrees. Zoom uses billionths of a logarithmic step. The renderer draws a pin and the edges in the source color. An empty color delegates painting to the host, as for shaded relief. IDs must be nonempty and unique. Repeated kinds are allowed.

For data already delivered by a service, use `provide(scene, entry, color, features)` on a new scene for that date. Capture `Scene_revision(scene)` when requesting data. Changing dates discards the snapshots and increments that revision. Deliver the next response with `refreshSnapshot(scene, id, revision, features)` to the same registered layer. Stale revisions and attempts to overwrite reader sources are ignored. The host owns request ordering within a single date. Readers attached with `attach` are instead called again as needed. A pan or zoom reuses the current data.

## Drawing borders

For filled surfaces, draw the fills first. Group shared edges by their
endpoints and owners. Draw each unique line with `AtlasBoundary.rule`
using the same path transform and density as the fill. Use `Coast` for
water, `Division` for a district, `Surrounding` for context, `Frontier`
for an outer edge and `Shared` for a boundary between neighbours.
To shade a border, call `edgeWash` before the rule for each adjacent
face. The face clips the wash. Keep the original paths for picking.
Use `emphasize` only for the active path.

## Use custom geometry and UI

The [deck example](../../tests/picking/deck.rs.wvl) uses two filled
surfaces and a buoy survey. For ordinary points and edges, the scene above
is enough. For a filled surface, register an entry with an empty color.
Add `Surface(id, paint, pick)` to the ordered `Surfaces` vector.

- `paint(id, frame)` draws into the host canvas and returns success.
  Each surface has its own saved drawing state.
- `pick(id, frame, x, y)` returns a host record key. Zero is valid and
  negative means a miss. Pass frame-local CSS pixel coordinates.
- Pass the same scene, frame and surfaces to `render` and `probe`.
  Clear the canvas before rendering. Colored features draw above custom
  surfaces. Picking visits them in reverse order and skips hidden entries.
  Use `selectHit` on the original scene for a feature, or open the native
  record using the surface ID and key. Recompute hits after a refresh.
- `AtlasMenu.sync(trigger, panel, catalog, open)` installs and updates
  buttons for a single menu in the page. Route their click IDs and the
  `back` and `forward` controls through `AtlasDeck.command`.
  The caller chooses where to mount the menu and where to display
  `AtlasDeck.caption(scene)`. Use a page with event routing enabled.
- For multipart vector data use a distinct DOM-safe namespace per source
  on the canvas. Each table chunk contains a start flag, vertex count,
  then pairs of longitude and south-positive Mercator microdegrees.
  The [vector fixture](../../tests/vectors) demonstrates chunk continuity
  and invalidation on a camera change.

## Test the library

```sh
wvl project . topology
wvl project . planes
wvl project . picking-laws
wvl project . deck
wvl project . demo-picking
wvl project tests/vectors multipart
wvl project . browser
```

The topology check expects 42. The other targets use a local browser. See [integration and data checks](../../docs/atlas.md) for the rest of the application.

The topology module accepts ordered linework and supports pairwise noding, single-seam union and strictly contained difference. It cannot yet perform general polygon overlays. Simplification validates shared boundaries and rolls back invalid moves.

The library is [MIT licensed](LICENSE) to goforge.dev. [Geographic data and artwork](../../docs/data.md) have separate terms.
