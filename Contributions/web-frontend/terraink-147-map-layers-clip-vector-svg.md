# Cycle ways and country borders layers, boundary clipping, and true vector SVG export

## Repository
- [`yousifamanuel/terraink`](https://github.com/yousifamanuel/terraink)

## Date
- 11-08-2026

## Category
- Web & Frontend Engineering

## Contribution Type
- Feature / Rendering & Export Correctness

## Problem

Four independent gaps across Terraink's MapLibre style generation and poster export pipeline:

**#84 — SVG export is not vector:** The exporter produced a file with a correct layer *structure* — one `<g>` per style layer — but built each group's contents by toggling a single style layer visible, snapshotting the WebGL canvas, and base64-embedding the resulting PNG. The grouping was real; the geometry never was. Users opening the file in a vector editor found named groups containing flat raster images, with no editable elements, which several reported directly on the issue.

**#135 — No cycle ways layer:** Cycle infrastructure was not exposed as a toggle. The issue author's stated use case was specifically to render cycle ways *without* roads displayed, so a layer gated on the existing roads toggle would not satisfy the request.

**#140 — No country borders layer:** Administrative boundaries were not renderable at all, leaving country- and region-scale posters without any political outline.

**#146 — Map layers ignore the selected location's boundary:** Selecting a city or country framed the map to it, but every layer continued to render across the entire viewport, spilling roads, water and landuse well past the place the poster was ostensibly of. MapLibre exposes no primitive for clipping vector layers to an arbitrary polygon.

## Solution

**#84:** Map layers are now redrawn as SVG geometry rather than snapshotted. Source features are read from the export map via `querySourceFeatures`, projected with the same transform already used for marker placement, and written as `<path>` elements carrying each layer's resolved colour, width, dash pattern and opacity. Layer grouping is preserved, so the existing document structure does not regress. Two decisions were load-bearing: opacity is applied to the group rather than per path, because `querySourceFeatures` returns a feature once per tile it touches and per-path opacity visibly darkens tile seams where buffered geometry overlaps; and if the style yields no queryable geometry the exporter falls back to the previous per-layer raster snapshots, so output is never blank.

**#135:** OpenMapTiles files dedicated cycle infrastructure under `class=path` with `subclass=cycleway`, so the layer keys off `subclass` rather than `class`. It was deliberately implemented as independent of the roads toggle to match the use case stated on the issue.

**#140:** Drawn from the `boundary` source-layer filtered to `admin_level <= 2`, dashed, above the map stack. Maritime borders are excluded — they run far offshore and read as noise at poster framing — with a `to-number` guard so the filter holds against tiles that encode `maritime` as a boolean rather than 0/1. The colour is derived through the existing `blendHex(land, text)` idiom, so no theme palette entries were added and all 18 bundled themes remain valid.

**#146:** Since arbitrary-polygon clipping is not available, the administrative outline is inverted into a world-sized mask polygon and drawn on top of the map stack in the land colour. This covers every current and future map layer without per-layer filters, and carries into PNG, PDF and SVG export at no extra cost because all three rebuild from the live style. Outlines come from Nominatim's `lookup` endpoint with `polygon_threshold` always set — unsimplified Germany measures 3.7 MB against roughly 20 KB at poster fidelity. The tolerance derives from the map half-width and snaps to a doubling scale, collapsing the entire distance slider into five cache buckets rather than one request per pixel of slider travel. Outlines above 20 000 positions are used but not persisted, so a single large boundary cannot exhaust the localStorage quota shared with the geocoding caches.

## Outcome

SVG exports now contain real, editable vector paths for map geometry instead of embedded raster snapshots, addressing the primary request on #84 and the follow-up comments asking for editable elements in a vector editor. Cycle ways and country borders are available as independent layer toggles. Posters clip cleanly to the selected city or country outline across all three export formats.

Verification: style output validated against `@maplibre/maplibre-gl-style-spec` with 0 errors across all 18 bundled themes × 5 feature combinations, with and without the mask; tile schema confirmed against the live OpenFreeMap TileJSON rather than assumed; Nominatim payloads measured live at several simplification tolerances; and the vector exporter driven against the real generated style, checking that every paint expression resolves at every zoom, that the poster centre projects exactly to canvas centre, that stroke width scales exactly, and that malformed geometry (null, `Point`, `NaN`, single-position lines) produces no `NaN`/`undefined` in output. Vector output was subsequently confirmed as vector paths in an editor.

Known limitations were disclosed rather than omitted: the boundary mask hides out-of-boundary data but does not prevent tiles being fetched, so the resource saving hoped for in #146 is not delivered; interior rings such as enclaves and lakes are dropped; markers, routes and poster text remain rasterised in SVG, since poster text depends on a webfont an SVG cannot carry and `<text>` would silently substitute a fallback font on open. The PR also flags that #135 and #140 have open PRs from other contributors, and identifies which of its commits can be dropped if the maintainer prefers those implementations.

No new dependencies. All network access goes through the existing `IHttp` adapter with timeouts and localStorage caching; boundary requests fire only on explicit opt-in.

## Contribution Links
- PR: https://github.com/yousifamanuel/terraink/pull/147
- Issue / Discussion: https://github.com/yousifamanuel/terraink/issues/84, https://github.com/yousifamanuel/terraink/issues/135, https://github.com/yousifamanuel/terraink/issues/140, https://github.com/yousifamanuel/terraink/issues/146
- Commit: https://github.com/ViperNetwork/terraink/commit/94f428d3edd2b4f3c88ff16791b909d7851e37ec (SVG vectors), https://github.com/ViperNetwork/terraink/commit/a1345948cf40a1f77cc5fc239a0fc38ec94696d2 (boundary clip), https://github.com/ViperNetwork/terraink/commit/87140a18304e5366ec541025e76d1b1be4c9184a (boundary lookup), https://github.com/ViperNetwork/terraink/commit/57e19a8bf0d284ec4b2435227b42ae91a54f3fd9 (country borders), https://github.com/ViperNetwork/terraink/commit/03b407ea6e2afbba15dd40fc48dbb911e2965351 (cycle ways)
