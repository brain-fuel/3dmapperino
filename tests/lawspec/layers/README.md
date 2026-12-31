# Layer contracts

Install the [pinned tools](../../../README.md#run-locally) and run `wvl project tests/lawspec/layers` from the demo root. To repeat the checks with a specific seed, pass the files directly.

```sh
dir=tests/lawspec/layers
src=lib/atlas
wvl spec check "$dir/layers.lawspec"
wvl spec test "$dir/layers.lawspec" --bindings "$dir/bindings.rs.wvl" \
  --bindings "$src/layers.rs.wvl" --bindings "$src/features.rs.wvl" --count 512 --seed 7331
```

Set `src` to a consumer's directory containing those two Wavelet modules to run the same checks there. The adapter observes the public catalog, selection, visibility, camera target and snapshot operations. Its two synthetic layers use the same kind and different IDs. Their labels and coordinates distinguish the providers, including after a round trip through dates. The browser regression separately exercises real border geometry and painting.
