# Atlas integration checks

The [library](../lib/atlas/README.md) and the [application](../wvl/app/page.rs.wvl) ship together in this project. The application uses Wavelet's general browser, encoding and specification APIs. The main and field pages select their own modules in the [manifest](../wavelet.rs.wvl). Both work without a checkout of the Wavelet repository.

## Source format

Use the [pinned tools](../README.md#run-locally). The Wavelet formatter limits each physical source line to 80 characters. A trailing backslash and the vertical bar at the start of the next line join the two lines without inserting a space or newline. This applies inside strings too, including shaders and packed coordinates. The space after a bar belongs to the content. For example, this literal reads `Kingdom of Judah`.

```wvl
"Kingdom of\
| Judah"
```

From the project root, check only tracked sources so the formatter skips installed packages and generated files.

```sh
git ls-files -z '*.wvl' | xargs -0 wvl format --check
```

To apply formatting, omit `--check`. The formatter verifies token equivalence and unfolds the physical lines to verify that the logical source round-trips. Run it on any [regenerated Wavelet modules](../scripts/README.md) before comparing them.

## Check a change

Run these from the project root with the same Wavelet kit. The preview and browser tests use external temporary output directories.

```sh
wvl project . --list
wvl project . logic
wvl project . raster
wvl project . reader
wvl project . finite
wvl project . laws
wvl spec suite tests/lawspec/model.rs.wvl --prove
wvl project . topology
wvl project tests/lawspec/layers
wvl project . planes
wvl project . browser -- --wait 1200
wvl project . bindings -- --wait 1600
```

The [reader](../tests/library/reader.rs.wvl) tests checked integer conversion, byte windows, malformed input, aliases and road grouping. The [finite checks](../tests/lawspec/finite.rs.wvl) exercise date clamping, cycling, era order and a deliberate counterexample. The [LawSpec comparison](../tests/lawspec/api.rs.wvl) compares the [period and border model](../tests/lawspec/model.rs.wvl) with the actual state transitions. Z3 proves claims about the model. The implementation comparison covers the stated finite domain.

## Exercise a mounted page

```sh
out=$(mktemp -d)
wvl project . index --out "$out"
wvl test-page "$out/index.html" --assets public --width 1360 --height 850 --query year=-853 --expect ISRAEL --expect JUDAH --screenshot "$out/desktop.png"
wvl test-page "$out/index.html" --assets public --width 390 --height 844 --query year=-853 --expect ISRAEL --expect JUDAH --screenshot "$out/phone.png"
wvl test-page "$out/index.html" --assets public --key / --type Engedi --expect Engedi --wait 1200
wvl page OfflineAssets tests/retained/embedded.rs.wvl --embed /relief.webp=public/maps/earth-small.webp -o "$out/embedded.html"
wvl test-page "$out/embedded.html" --offline --expect "Offline pixels passed"
```

The independent [replay fixture](../tests/retained/model.rs.wvl) uses [1,082 synthetic rows](../tests/retained/rows.rs.wvl). It isolates index reuse from the geography and GPU. Build the fixture as a mountable module.

```sh
wvl app RetainedMap lib/atlas/{geo,paths}.rs.wvl wvl/atlas.rs.wvl wvl/logic/*.rs.wvl wvl/logic/view/model.rs.wvl tests/retained/{model,rows}.rs.wvl -o "$out/model.mjs"
```

Replay 300 one-pixel eastward pans, date indices 0 through 8 and the five inputs En, En-, En-g, En-ge and En-gedi. The expected inspection string is `1082/314/1/8/33452829300`. Compare two isolated mounts and a headless replay. The inspection covers a summary of the model. Count large spatial allocations independently to check reuse.

## Browser bindings

The `index` target compiles [BibleAtlas](../wvl/app/page.rs.wvl) into a self-mounting page. The application imports typed Wavelet APIs for the DOM, assets and WebGL 2. Wavelet supplies the browser adapters during the build and runs the retained model. There is no separate script to append or Three.js dependency to install.

The [bindings check](../tests/browser/bindings.rs.wvl) exercises the same [relief](../wvl/app/relief.rs.wvl) and [study](../wvl/app/study_renderer.rs.wvl) renderers as the atlas. It waits for the globe preview to load, checks its center pixel, then draws and releases each of the three studies. The checks sample opaque and transparent pixels before presentation and verify that released devices are closed. This target needs WebGL 2. The default `browser` target covers the atlas logic separately.

## Migration gates

The application owns the A0–A10 migration work. [Data provenance](data.md), [build scripts](../scripts/README.md) and [outstanding requests](../wvl_feature_request.md) track the inputs and gaps.

| Gate | Depends on | Evidence |
| --- | --- | --- |
| A0 · Inputs | — | Pin revision `ec2e7cbaef8405cc35340eda6fccb56d82595e53`, cache hashes, attribution and output grants |
| A1 · Decoders | A0 | Check bounded archives, shapefiles, records, imagery and malformed input |
| A2 · Gazetteer | A1 | Compare 45 major and 1,037 secondary entries, including IDs and aliases |
| A3 · Coverage | A1 | Validate nine dated coverages, shared edges, holes, neighboring colors, 33 AD 30 road parts and six Via Maris parts |
| A4 · Terrain inputs | A1 | Replay terrain tiles and Natural Earth masks offline |
| A5 · Terrain output | A4 | Compare decoded pixels for four full maps, four previews and two height planes |
| A6 · Presentation | A1 | Verify the 288-pixel illustration, licenses and credits |
| A7 · Browser | A0 | Check input, accessibility, assets and resource lifetime |
| A8 · Application | A7 | Exercise the map, comparisons, measurements, site views and context recovery |
| A9 · Graphics | A8 | Verify scene silhouettes, lighting, buffers and repeated disposal |
| A10 · Release | A2, A3, A5, A6, A8, A9 | Rebuild offline, run regression and mobile checks, and compare performance and attribution |
