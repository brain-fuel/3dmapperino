# Picking globe features

Run from the project root with the pinned Wavelet and LawSpec tools. Use the
browser target for the same floating-point projection as the globe renderer.

```sh
lawspec check tests/picking/picking.lawspec
lawspec test tests/picking/picking.lawspec --target browser \
  --bindings tests/picking/bindings.rs.wvl \
  --bindings lib/atlas/layers.rs.wvl --bindings lib/atlas/features.rs.wvl \
  --bindings lib/atlas/geo.rs.wvl --bindings lib/atlas/picking.rs.wvl \
  --seed 42 --count 512
```

The bindings wrap the public `Scene` and `Hit` types and supply two synthetic
surveys and a date-dependent route. The laws use fixed screen coordinates as
independent expectations. The first frame is 400 × 400 at zoom zero, centered
on the equator at 0°. The second is 600 × 300 at zoom two, centered at 179° W.
Turning to that frame exposes a previously hidden survey pin. The route spans
the longitude seam with both endpoints outside the viewport.

Pass frame-local CSS pixels to `hit`. It checks the most recently drawn features
first, with a 10-pixel radius around centers and 7 pixels around finite segments.
A miss is `Hit("", -1)`. Use `selectHit` on the same snapshot. It ignores hidden
layers, unavailable data and invalid indices. Repeat the pick after any data
replacement because an index can refer to another feature in a new snapshot.

`toggleLayer` activates a known layer and flips its visibility. Enabling advances
by one feature, starting at the first item when there is no prior selection.
Disabling preserves the active layer's index. Unknown IDs leave the scene alone.

## Browser integration

Run from the repository root with Wavelet 0.25.0-beta.7.

```sh
wvl project . picking-laws
wvl project . viewport
wvl project . vectors
wvl project tests/vectors multipart
wvl project . picking
wvl project . deck
```

The viewport test compares geographic projection with Mercator input on a
tilted globe and checks the longitude seam, hidden hemisphere and zoom scale.
The vector tests read canvas pixels in planar and spherical views. The
[separate vector project](../vectors/wavelet.rs.wvl) serves its own synthetic
multipart data. It checks path continuation, gaps between parts, cache reuse,
layer isolation, camera movement and changes in part count.

The picking and deck pages inject a Pacific buoy survey and transect into the
real renderer. The tests check pixel colors, highlight size and feature
navigation after a pick. Two additional surfaces draw overlapping areas and
return their own integer keys. The deck must isolate each drawing transform,
let a foreground feature win, and reveal the lower surface when the upper one
is hidden.

## Public atlas regression

`wvl project . demo-picking` mounts the public application with an additional
survey, projects a point on the middle of its transect, and sends the resulting
map click through the application update. It checks selection, navigation and
the layer panel, then exercises the two public topology datasets. All inputs
come from this checkout.

For a browser pointer replay, build the production page once. These commands
use Bash or zsh and a fixed 1360 × 850 viewport. Each run opens Layers, enables
both topology surveys and closes the panel before clicking the map.

```sh
out=$(mktemp -d)
wvl project . index --out "$out"
atlas=(wvl test-page "$out/index.html" --assets public --query year=-853
  --width 1360 --height 850 --wait 950
  --click 594,39 --click 1176,356 --click 1176,390 --click 594,39)
"${atlas[@]}" --click 920,386 --expect "Israel · Ammon · 2/3"
"${atlas[@]}" --click 865,744 --expect "Moab · Edom · 2/2"
"${atlas[@]}" --click 690,463 --expect "Judah · Israel · 1/2"
"${atlas[@]}" --click 690,463 --key ArrowLeft --expect "Moab · Edom · 2/2"
"${atlas[@]}" --click 690,463 --click 1176,390 --click 690,463 \
  --expect "Judah · Israel · 1/3"
"${atlas[@]}" --no-gl --key m --click 690,463 --expect "Select the second point"
```

The two surveys share the Judah–Israel edge. The 931 BC survey draws last
and wins there until hidden. The other clicks distinguish the current survey
from the fixed one. The last check ensures measurement takes priority over
feature selection even with WebGL unavailable.
