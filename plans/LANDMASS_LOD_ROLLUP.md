# Landmass rollup at extreme zoom-out

Status: planned; follow-up to merged PR #77 (continent LOD).

## Goal

Extend the bundled-atlas globe's semantic geography hierarchy from countries → continents to countries → continents → land. At extreme zoom-out, render a small Earth in space with only coastlines and inland water boundaries present in the source. Do not introduce a new projection, planet model, dependency, or public core API.

## Tier policy

Use continuous raw camera LOD (base + log2 of projection-relative scale), before query quantization or country floor. Preserve the country/continent thresholds: initial/pinned country at >=4.2, enter continent below 4.1, restore country at >=4.2. Add initial/pinned land below 2.0, enter land below 1.9, restore continents at >=2.0. Handle direct jumps across both boundaries without intermediate frames, and preserve hysteresis only within the appropriate band. Land queries quantized to tenths and clamped to [0,2.0]; continent query range can remain [0,4.2] for fallback. Keep default base LOD 4. Extend bundled atlas minimum zoom from 0.25x to 0.0625x (default raw LOD reaches 0); retain fixture/custom floor 0.6x and country-only behavior. Apply the bound consistently to wheel, pinch, keyboard flight, camera animation, resize and source switching; clamp existing camera when switching to a source with a higher minimum. Thresholds and zoom floor are provisional, to be visually calibrated.

## Geometry and scheduling

- Extract a shared all-country dissolve helper from examples/globe/continents.mjs. Call topojson.merge on the original country geometries using their shared topology, not on decoded continent GeoJSON or simplified country frames. The existing continent-area reference already computes this union; reuse it once per atlas load where possible.
- Represent land as a stable GeoJSON feature (id "land", name "Land") with MultiPolygon geometry in a FeatureCollection. Disconnected land masses remain disconnected; remove only shared internal borders, retain valid holes, source islands, Antarctica, correct spherical winding and antimeridian behavior. Do not artificially bridge water gaps or promise physical coastline detail beyond the atlas.
- Reuse ring cleanup and spherical area validation; reject empty or reversed source union. Validate reconstructed frames against source, including major disconnected components (global area alone can mask local losses); allow legitimate tree-native island collapse. Fall back to valid full land source on invalid simplification, then continents or countries if source union unavailable. Keep errors tier-local; continent classification failure must not prevent an otherwise valid land union.
- Extend/refactor existing layer controller to support independent tier-specific frame/scheduler/cache state and prewarm without unbounded worker or memory growth. Reuse the existing progressive geometry engine and completion-throttled queries. Limit concurrent work, prioritize active tier, reuse completed frames on reversals, dispose source-scoped workers/caches on replacement or teardown. Never allow a late land frame to overwrite a current continent/country frame (or the reverse). Maintain last valid geometry during transitions and use original dissolved land when ready before simplified frame. No union per camera frame.
- Integrate shared policy in examples/globe/main.mjs and liquid-globe-app/src/globe/runtime.mjs; inspect shared renderer/culling and controls for assumptions about two tiers or minimum scale. Main globe and minimap select the same actual frame, including original mode, loading and fallback. Disable regional and country quadtree overlays in land mode. Preserve projection switching, clipping, rotation and camera anchoring; test one global MultiPolygon against existing clipper assumptions.
- Report requested/rendered tier, raw and requested/rendered LOD, land source fallback, errors, vertex counts and query timing in existing diagnostics. Do not claim bandwidth savings (full source still loads) or performance gains without measurements.

## Tests and acceptance

- Extend test/globe-continents.test.mjs or split shared geography/land tests: exact thresholds, hysteresis in both directions, pinned LOD, direct jumps, default scale and new bound, unsupported sources, invalid inputs.
- Synthetic shared-arc fixtures: dissolve country and continent borders, preserve disconnected polygons and holes, reject degenerate rings; compare spherical area and containment. On both real bundled 50m/110m atlases verify source coverage, no interior shared borders, Antarctica, islands, antimeridian, expected mainland containment and meaningful valid coarse simplification. Include sampled containment and major-component preservation, and clipping/projection regression tests.
- Deterministic async tests: prewarm, rapid reversals, stale frames, source replacement/disposal, cache reuse, tier-local failure, invalid reconstruction and source fallback, original-mode synchronization.
- Extend test/browser/globe-suite.mjs in both applications: wheel, pinch, keyboard flight to the new floor and back, zoom jumps, rotation at extreme zoom, resize, original mode, minimap and diagnostics agreement, URL pins and source switching, regional overlay suppression; exercise both atlas resolutions and existing fixture/local behavior.
- Run npm run check and npm run test:globe:browser (Chromium and WebKit); benchmark vertices, initialization/query and draw cost, check memory/worker counts against previous continent baseline. Manually calibrate visual thresholds and mobile pinch behavior. No merge until implementation and validation are reviewed.

## Files

Expected touchpoints: examples/globe/continents.mjs (or shared geography/land modules), examples/globe/lod.mjs if needed, examples/globe/main.mjs, liquid-globe-app/src/globe/runtime.mjs, shared interaction/rendering/clip modules where needed, test/globe-continents.test.mjs, test/browser/globe-suite.mjs, docs/GLOBE.md. No changes to unrelated core geometry API.

## Delivery

One independent implementation PR against main. This initial commit records scope only; implementation and tests remain outstanding.
