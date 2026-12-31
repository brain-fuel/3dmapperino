# Bible Atlas

Explore the Levant on a globe, compare nine historical snapshots, follow ancient roads and inspect three architectural studies. The opening view shows Israel and Judah in 853 BC.

![Wavelet atlas showing Israel, Judah and Via Maris](docs/land.jpg)

## Run locally

Use Wavelet 0.25.0-beta.3 or a compatible development build with the matching standard library and the `project` command. Run from the repository root.

```sh
wvl project . index --preview -- --port 5173
```

Open [the map](http://127.0.0.1:5173/) or [the globe](http://127.0.0.1:5173/?view=globe&year=-853). The [Wavelet manifest](wavelet.rs.wvl) builds to a fresh temporary directory and serves the assets from `public/`. Wavelet generates the page, browser bindings and startup code in one build. The repository contains only Wavelet source, documentation and data.

Run `wvl project . --list` to list targets. To make a standalone static directory, choose a fresh output path and copy the assets alongside the generated page.

```sh
out=$(mktemp -d)
wvl project . index --out "$out"
cp -R public/. "$out/"
```

The [smaller field atlas](wvl/client/README.md) is an optional example with nine landmarks.

## Explore

- Drag to pan, pinch or scroll to zoom. Arrow keys pan. The plus and minus keys zoom. Press `/` to search.
- Use the timeline for dated borders. **Compare** adds a purple dashed outline. The smaller dashed regions are geographic estimates. These are snapshots with uneven geographic coverage.
- Search for **Via Maris** or select the route on the map. All roads use an AD 30 source. Open **Layers** for regional roads and 100 m contours.
- Press `M` and choose two points to measure the shortest arc. With contours enabled, the range appears when every sample has a valid height.
- Select Jerusalem, Shiloh or Megiddo and choose **Explore in 3D**. Drag to rotate, zoom with the controls or wheel, and press Escape to return. The Temple and Tabernacle are textual reconstructions. The gate is a schematic interpretation of an excavated plan.

## Source and tests

[Atlas](wvl/atlas.rs.wvl) defines immutable state and actions. [BibleAtlas](wvl/app/page.rs.wvl) retains the map, gesture state and camera flight per mount. [AtlasGeometry](wvl/app/packed.rs.wvl) packs road parts and dated rings into XYZ buffers on first use. [AtlasMap](wvl/logic/view/model.rs.wvl) prepares an ID lookup, search keys and spatial index. The first 45 places are embedded. Search or close zoom loads the other 1,037 from the local gazetteer.

[Relief](wvl/app/relief.rs.wvl) requests a regional preview first and refines it after input settles. [Elevation](wvl/app/elevation.rs.wvl) reads the same height images used by the contour shader. [StudyRenderer](wvl/app/study_renderer.rs.wvl) draws instanced geometry from [Wavelet architectural plans](wvl/architecture.rs.wvl). WebGL 2 is required for relief and 3D. The vector map remains usable without it.

Run the following targets. The first two check for `42` and `true`. The browser target expects **Atlas checks passed**.

```sh
wvl project . logic
wvl project . raster
wvl project . browser -- --wait 1800
wvl project . bindings -- --wait 1600
```

The [bindings test](docs/atlas.md#browser-bindings) uses WebGL 2 to check the rendered globe and all three studies.

The [regression page](tests/page.rs.wvl) checks spherical geometry, navigation, place lookup, measurement, raster sampling, road grouping, closed rings, distinct colors at shared vertices and site geometry.

### Phone gestures

These checks run against the full atlas. Canceling a touch should leave Israel and Judah on screen at the 50 km scale. Spreading two fingers should bring Lod into view at the 5 km scale.

```sh
out=$(mktemp -d)
wvl project . index --out "$out"
wvl test-page "$out/index.html" --assets public --width 390 --height 844 \
  --cancel-touch 195,408,200,414 --expect ISRAEL --expect JUDAH --expect '50 km' --wait 900
wvl test-page "$out/index.html" --assets public --width 390 --height 844 \
  --pinch 195,408,28,160 --expect '5 km' --expect Lod --wait 900
```

## Data and outstanding work

The [Wavelet scripts](scripts/README.md) regenerate the place data, assemble the dated source rings, extract roads, pack the prepared boundaries and generate the tile manifest. They also process decoded elevation tiles and resize the illustration. The full polygon overlay and terrain mosaic steps still depend on prepared assets. [The feature request](wvl_feature_request.md) describes the remaining work, including script entry points and native image I/O.

See [data provenance and evidence](docs/data.md), [territory and road credits](public/borders/credits.txt), [relief credits](public/terrain-credits.txt) and the [Wavelet license](docs/wavelet-license.txt). The [Atlas library](lib/atlas/README.md) lives in this project. See [the migration checks](docs/atlas.md) for the library, retained model and LawSpec tests. Adapted atlas geography remains under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
