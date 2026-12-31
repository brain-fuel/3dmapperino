# Run the split reader with the Atlas globe

Mapperino supplies the projection, vector cache, layer menu, compositing, feature navigation and picking. The reader provides graph records, camera persistence, label layout, historical stops and study actions. [PilotLayers](../wvl/integration/reader.rs.wvl) adds sources to its scene. [PilotTerrain](../wvl/integration/terrain.rs.wvl) uses the same projection and shaders as the full map. Wavelet generates browser bindings for the combined page.

## Open a prepared reader

Use Node 26 and a matching Bible Atlas snapshot with the GoForge Wavelet and LawSpec packages pinned to `0.25.0-beta.7`. Run these commands from the **Bible Atlas** checkout.

```sh
unset WVL_STDLIB
cd wavelet
npm ci --ignore-scripts
npm run snapshot
npm run test:world
npm run start:globe
```

Open [Genesis 1 on the globe](http://127.0.0.1:5176/?read=GEN.1&split=world&follow=1). The link opens Genesis beside the map with chapter following enabled. The default reader on port 5175 also uses Mapperino. Run `npm run start:classic` on port 5177 for the flat comparison.

Open the chapter picker and choose chapter 12. The stop should change to **Abram enters Canaan**. Open **Layers**, choose **Passage journeys** and look for **Haran → Shechem**. Enable both **Topology · 853 BC** and **Topology · 931 BC**, then advance to **Moab · Edom**. The fixed surveys remain visible when you change stop. The dated border and topology layers follow the active stop. Nine stops have outlines and seven have shared edges.

## Check the shared modules

Run from the **3dmapperino** root with the [pinned Wavelet tools](../README.md#run-locally) on your path. Set `reader` to the other checkout. Compare formatted scratch copies so this check never rewrites the reader.

```sh
reader="$HOME/w/WAVELET"
scratch=$(mktemp -d)
for module in geo layers features ink deck menu picking vectors viewport boundary; do
  cp "$reader/wavelet/client/$module.rs.wvl" "$scratch/"
done
wvl format "$scratch"
for module in geo layers features ink deck menu picking vectors viewport boundary; do
  cmp "lib/atlas/$module.rs.wvl" "$scratch/$module.rs.wvl" || exit 1
done
```

The reader's preparation step compares the actual files byte for byte. Both repositories should commit the [same source format](atlas.md#source-format). The shared modules use the standard browser APIs and require no compiler patches.

## Rebuild with changed map sources

The prepared snapshot includes matching sources. Refresh the shared modules in wavelet/client from lib/atlas first. The preparation command refuses mismatched copies. To stage changes from this repository, use the reader's preparation command with a matching compiled graph and local Atlas service. Run from the Bible Atlas checkout with the service listening on the port you supply. This regenerates the reader's target data.

```sh
bash wavelet/prepare.sh /path/to/3dmapperino /path/to/compiled 8100
cd wavelet
npm run start:globe
```

To test the combined build without a running server, use the staged sources and assets in the reader’s `wavelet` directory.

```sh
out=$(mktemp -d)
npx wvl project . globe --dependency "legacy-camera=$PWD/parity/map/legacy.mjs" --out "$out"
npx wvl test-page "$out/globe.html" --assets target/assets --width 1360 --height 850 \
  --query 'read=GEN.1&split=world&follow=1' --wait 3200 --expect Genesis --expect "The Exodus"
```

The reader and standalone map share terrain textures, two contour grids and
the translucent territory palette. The reader loads previews first and
upgrades each texture independently. Lost WebGL contexts use a fallback
until the program and textures can be restored from the existing images.
Run `npm run test:terrain` in the reader directory with port 5175 open to
exercise missing previews, theme changes, highlight opacity and recovery.

The standalone atlas also includes the date slider and architectural studies. Consult the [survey sources](../public/borders/credits.txt) and [terrain credits](../public/terrain-credits.txt) for coverage and attribution.
