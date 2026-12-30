# Wavelet feature request for Bible Atlas

**Target** — A clean checkout should build, test, serve and regenerate the atlas with Wavelet alone. The main page, 3D renderer, tests and data scripts are already Wavelet. The remaining work is mostly in the offline data pipeline and the toolchain.

## 1. Give Wavelet scripts a direct entry point

**Reproduction** — Wavelet 0.25-dev runs `wvl exec Probe.main probe.rs.wvl` and rejects the identical source as `probe.wvls` with `expected .rs.wvl module`. The working [scripts](scripts/README.md) use named modules with explicit input files. The place builder ran locally in under a second. Compiling on demand is fine.

Please accept `.wvls` as a script file with a default `main` and support both `wvl script file.wvls` and an executable file beginning with `#!/usr/bin/env -S wvl script`. Ignore only the first shebang and keep diagnostic line numbers stable. Resolve imports relative to the script or a project manifest. Pass script arguments after `--` separately from driver options.

* Let a script declare typed input, output and diagnostic streams. Expose binary stdin and stdout, structured failures, exit status and command-line arguments. Keep ordinary `wvl exec` compatible.
* Carry named file, directory and process grants through the script command. The compiled runtime has grants. A script should be able to use them directly, with bounded reads, atomic file replacement and explicit network permissions.
* Cache compilation by toolchain, target, sources and imports. Keep cache entries and generated files outside the source directory.

**Acceptance** — Run [BuildPlaces](scripts/places.rs.wvl) from another directory, once by shebang and once through the CLI. Produce identical results for the same pinned export. Invalid input must return a nonzero exit status, a source location on stderr and no partially replaced output. Pipe arbitrary binary data through a script without a trailing newline or UTF-8 conversion.

## 2. Support geographic coverage in the atlas library

[BuildArcs](scripts/arcs.rs.wvl) currently joins the upstream parts into 33 closed rings across eight stop files. [BuildBorders](scripts/borders.rs.wvl) consumes nine already processed coverages, including the tribal allotments. The gap between these stages is significant.

The atlas library's `AtlasTopology` module supports snapping, pairwise noding, ordered ring assembly, containment, simplification and limited boolean operations. Its difference handles a strictly interior cutter. Union dissolves a single shared seam. Biblical regions also cross, partially overlap, touch at a point or contain multiple disconnected pieces.

Keep the mesh and overlay algorithms in the atlas library. Wavelet can support them with checked wide integer products for orientation and intersection tests, packed coordinate buffers and efficient immutable slices on both CLI and browser targets. The following atlas operations exercise these primitives.

* Node whole line sets with explicit precision and deterministic handling of off-grid crossings. Return diagnostics for cuts, dangles, invalid rings and ambiguous ownership.
* Repair polygons, overlay arbitrary multipart geometries, assign cells by ordered precedence, dissolve by owner and validate a whole coverage. Preserve source IDs across splits.
* Simplify shared arcs together, reject topology-changing edits and compute an interior anchor for the largest remaining part. Return a reason if the requested precision is impossible.

**Acceptance** — Use revision `ec2e7cbaef8405cc35340eda6fccb56d82595e53` and the [data notes](docs/data.md). Snap at 0.0001°, give smaller named regions precedence, then clip the neighboring regional estimates. Simplify the shared coverage at 0.003°. Rebuild all nine stops. Check closed rings, no unintended overlaps, interior anchors and different tints at every shared vertex. Verify the 931 and 853 BC Israel and Judah labels at phone and desktop widths.

## 3. Make the terrain pipeline available to command-line Wavelet

[BuildTerrain](scripts/terrain.rs.wvl) generates four Mercator grids and 539 tile URLs. [BuildRaster](scripts/raster.rs.wvl) converts raw pixels to height codes, produces a tile shading preview and resizes the site illustration. The atlas ships prepared mosaics. A fresh build still needs image codecs, vector masks and numerical operations over whole grids.

**Verified with Wavelet 0.25-dev, commit `a032080`** — [NaturalEarth](scripts/natural_earth.rs.wvl) uses the existing ZIP32, DEFLATE and shapefile readers. All three 1∶10 million archives passed structural checks across 866,672 vertices. Reading the raw shapefiles gave identical counts. These are single local runs including command startup.

| Layer | Unpack ZIP and validate | Validate raw shapefile |
| --- | ---: | ---: |
| Land | 60.8 s | 3.6 s |
| Lakes | 84.0 s | 1.6 s |
| Rivers and lake centerlines | 46.8 s | 2.2 s |

* Add selective ZIP member decoding with explicit size limits. Let the caller request the geometry alone and skip inflation of unrelated files. Check the selected member's CRC and distinguish unread members from verified ones. Use the [Natural Earth checks](scripts/README.md#inspect-natural-earth-inputs) to measure time and peak memory.
* Provide bounded HTTPS downloads, retry, content validation and an offline cache keyed by source and revision. Support Git blob reads, TOML and GeoJSON.
* Supply PNG and WebP decoding and encoding for contiguous grey and RGB(A) planes with explicit sample format and stride. Support direct binary streams and tile windows.
* Expose packed numeric buffers and floating-point operations under `wvl exec`. The atlas library's `RasterPlane` already covers separable filters, gradients, Euclidean distance transforms, palette interpolation and nearest or bilinear resampling. Its browser dependency fails under `wvl exec` at `host_f`. Portable numerics would let the atlas add polygon and river rasterization, Lanczos resampling and bounded tile margins without duplicating the existing operations.

**Acceptance** — Rebuild the four full maps, four previews and two height layers from cached Mapzen and Natural Earth inputs. Compare decoded heights and pixels separately from encoder bytes. Preserve zero for missing data, negative elevations and attribution. Resize the three-panel plate to 288 × 864 and emit WebP quality 78 without external image commands.

## 4. Complete project and test support

The new [project manifest](wavelet.rs.wvl) covers pages, the preview server, pure tests and browser tests. Please add a data target that can import a named snapshot, run a Wavelet transform and compare or atomically publish multiple binary outputs. Support explicit prerequisites and file dependencies. This would replace the multi-command pipelines in [the regeneration guide](scripts/README.md).

The browser runner already supports text expectations, canvas labels, interactions, screenshots, offline mode and missing WebGL. The [phone checks](README.md#phone-gestures) now pass with `--pinch` and `--cancel-touch`. Please add assertions for visible DOM elements by accessible name, bounding-box overlap and per-resource failures. Add a first textured frame marker and report transfer bytes separately from first contentful paint. A native or Wasm application target would also help projects that require a distribution without compiler-emitted JavaScript.

**Acceptance** — Run the data and regression targets from another working directory. Rebuild only stale assets, verify both kingdom names are visible without overlapping controls at seven viewport sizes and simulate a stale network response during a camera flight. Fail on an unhandled error and leave the source directory unchanged.

## Capabilities already used

The 0.25-dev page driver now retains a typed model per mount. The atlas uses it for the search index, packed coordinates and camera transitions. `Assets` and `JsonStream` load the secondary gazetteer on demand. The page also uses query parameters, reduced motion, pointer capture, wheel units, canvas dashes, image readback, shader inputs and instanced WebGL draws. Keep these APIs working while extending the offline tools.
