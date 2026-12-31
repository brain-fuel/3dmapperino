# Wavelet data tools

Run from the project root with the [pinned Wavelet kit](../README.md#run-locally). The scripts use `wvl exec` and standard input and output. The compiler accepts named modules ending in `.rs.wvl`. The commands below use zsh or Bash. Outputs go to a fresh temporary directory so a malformed input cannot truncate a shipped table.

## Regenerate the place table

```sh
out=$(mktemp -d)
source_atlas=../your-word-is-truth-interactive-atlas
revision=ec2e7cbaef8405cc35340eda6fccb56d82595e53
git -C "$source_atlas" show "$revision:data/exports/gazetteer.json" > "$out/gazetteer.json"
places=(scripts/{input,places}.rs.wvl wvl/atlas.rs.wvl wvl/logic/{search,gazetteer}.rs.wvl)
wvl exec BuildPlaces.main "${places[@]}" < "$out/gazetteer.json" > "$out/rows.rs.wvl"
wvl exec BuildPlaces.major "${places[@]}" < "$out/gazetteer.json" > "$out/major.json"
wvl exec BuildPlaces.secondary "${places[@]}" < "$out/gazetteer.json" > "$out/places.json"
wvl format "$out/rows.rs.wvl"
cmp "$out/rows.rs.wvl" wvl/data/rows.rs.wvl
cmp "$out/major.json" public/major.json
cmp "$out/places.json" public/places.json
```

[BuildPlaces](places.rs.wvl) reads the version 2 export into typed records and passes them through [AtlasGazetteer](../wvl/logic/gazetteer.rs.wvl). The snapshot checks deliberately pin the counts. [AtlasInput](input.rs.wvl) handles the pinned schemas, literal UTF-8 identifiers and decimal coordinates. Escaped identifiers, scientific notation and arbitrary user-supplied JSON are outside its scope.

## Reconstruct source rings and roads

```sh
stops=(df_hebron sam2_wars_summary 1ki_solomon_other_works 1ki_kingdom_divided 1ki_micaiah_ahabs_death exl_jerusalem jm_nazareth rob_galilee_arrival)
for stop in "${stops[@]}"; do
  git -C "$source_atlas" show "$revision:data/curated/maps/geometry/stops/$stop.json" > "$out/$stop.json"
  wvl exec BuildArcs.main scripts/{input,arcs}.rs.wvl < "$out/$stop.json" > "$out/$stop.rings.json"
done
borders=(scripts/{input,borders}.rs.wvl wvl/atlas.rs.wvl)
wvl exec BuildBorders.roads "${borders[@]}" < "$out/rob_galilee_arrival.json" > "$out/roads.json"
cmp "$out/roads.json" public/roads.json
```

[BuildArcs](arcs.rs.wvl) joins unordered, reversible parts by region. Each endpoint must have degree two. Every part is used exactly once. Separate rings retain the original integer grid. The eight arc stores produce **33 closed rings across 14 named regions** counting a region once per date. The ninth snapshot, tribal allotments, starts from individual geographic features.

The next processing step still needs polygon repair, clipping, shared-edge simplification and anchor selection. The checked-in [dated coverages](../public/borders) preserve that step's results. Keep these files as inputs to the packer. Raw rings can overlap and have no interior anchors.

## Pack the browser geometry

```sh
cat public/borders/{-1399,-1011,-996,-948,-931,-853,-586,-1,30}.json public/roads.json |
  wvl exec BuildBorders.main "${borders[@]}" > "$out/lines.rs.wvl"
wvl format "$out/lines.rs.wvl"
cmp "$out/lines.rs.wvl" wvl/data/lines.rs.wvl
```

[BuildBorders](borders.rs.wvl) takes the nine snapshots in timeline order, followed by the road record. It checks closed rings, coordinate bounds, palette coverage, AD 30 provenance and both part counts. It emits compact coordinate strings for the Wavelet page. The browser regression target separately tests that neighboring regions have different colors.

## Inspect Natural Earth inputs

Set `WVL_STDLIB` to the Wavelet kit’s `source/stdlib` directory. For the pinned local installation, use `export WVL_STDLIB="$PWD/node_modules/@goforgedev/wavelet/source/stdlib"`.

[NaturalEarth](natural_earth.rs.wvl) reads the 1∶10 million land, lakes or river centerline layer. Set `archive` to a local Natural Earth ZIP. The first command reads the entire archive with Wavelet. If you already have the decoded file, set `layer` to its path and use the second command to check geometry alone.

```sh
geo=(scripts/{input,natural_earth}.rs.wvl "$WVL_STDLIB"/encoding/{byte_view,archive,shapefile}.rs.wvl)
wvl exec NaturalEarth.main "${geo[@]}" < "$archive"
wvl exec NaturalEarth.shape "${geo[@]}" < "$layer"
```

The inspector prints a diagnostic or a summary. Compare the counts with the inputs used for the atlas.

| Layer | Records | Parts | Vertices |
| --- | ---: | ---: | ---: |
| Land | 11 | 6,838 | 446,175 |
| Lakes | 1,355 | 1,597 | 162,852 |
| Rivers and lake centerlines | 1,473 | 2,269 | 257,645 |

The reader checks geometry structure, bounds and polygon closure. Rendering these shapes into terrain masks remains a separate step.

## Terrain and illustration

```sh
terrain=(scripts/{input,terrain}.rs.wvl wvl/logic/grid.rs.wvl)
wvl exec BuildTerrain.main "${terrain[@]}" > "$out/levels.json"
cmp "$out/levels.json" public/levels.json
wvl exec BuildTerrain.tiles "${terrain[@]}" > "$out/tiles.txt"
raster=(scripts/{input,raster}.rs.wvl)
wvl exec BuildRaster.check "${raster[@]}"
```

[BuildTerrain](terrain.rs.wvl) emits normalized Mercator bounds and 539 tile URLs in level, row, column order. [BuildRaster](raster.rs.wvl) reads raw pixels. The examples below use FFmpeg for decoding and cwebp for encoding. Supply a local Terrarium PNG and a 1∶3 illustration plate. Set the paths in `tile` and `plate` first.

```sh
ffmpeg -v error -i "$tile" -pix_fmt rgba -f rawvideo "$out/tile.rgba"
wvl exec BuildRaster.height "${raster[@]}" < "$out/tile.rgba" > "$out/height.pgm"
wvl exec BuildRaster.relief "${raster[@]}" < "$out/tile.rgba" > "$out/relief.ppm"
ffmpeg -v error -i "$plate" -pix_fmt rgb24 -f rawvideo "$out/plate.rgb"
wvl exec BuildRaster.illustration "${raster[@]}" < "$out/plate.rgb" > "$out/sites.ppm"
ffmpeg -v error -i "$out/sites.ppm" "$out/sites.png"
cwebp -quiet -q 78 "$out/sites.png" -o "$out/sites.webp"
```

The height script converts a 256 × 256 RGBA tile to ten-metre codes, with alpha zero denoting a masked pixel. Supply a land mask to exclude water. The relief script produces a per-tile shading preview. The illustration script area-averages to 288 × 864. Production mosaics, coastline masks, smoothing and distance transforms still use the [prepared maps](../public/maps). See [the library request](../wvl_feature_request.md) for the remaining work.
