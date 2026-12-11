# Topographic — Test 02e (Desaturated)

Pulled directly from the web map's JSON via the AGOL sharing REST API,
not hand-described — re-pull if this map changes rather than editing
this table by hand.

**Live embed:** <https://vcgitimterway.github.io/vermont-basemaps/webmap-tests/topographic-test-02e-desaturated/>
**ArcGIS Online item:** <https://vcgi.maps.arcgis.com/apps/mapviewer/index.html?webmap=fcda751408f64e42a8371b797524f769>
**AGOL item title:** "VT Basemap 2026 - Desaturated - Test 02e"
**Test extent:** centered roughly -72.51, 43.88 at a statewide view

Reference example for the **Desaturated** Group Layer configuration — a
grayscale/monochromatic take on the basemap (MapTiler Positron is the
visual reference), alongside Base Topo and Base. Same operational
structure as those two, but with desaturated copies of the vector-tile
styles substituted in.

## Basemap

Same as Test 02/02b/02d: **Human Geography Map** (Esri Living Atlas),
own "Human Geography Base" vector tile sub-layer turned **off**.

## Layer groups

Three groups:

| Group | Item ID | Notes |
|---|---|---|
| Base Desaturated | `024fe4874e67434d8987e580300b228c` ("VT Basemap 2026 Base Desaturated") | Same composition as [Base](../topographic-test-02d-base/README.md#base-group), with desaturated vector-tile styles substituted in — see below |
| Boundaries | `78853d8236e04a1d8d6df5c0f94e7c13` ("VT Basemap 2026 Town Boundaries") | **Same, non-desaturated item** reused from Test 02b/02c/02d — its existing light-gray/white palette was already close enough to the desaturated target that no separate copy was made |
| Labels Desaturated | `ceaef1a3a4744f8e99f05f9f3148443e` ("VT Basemap 2026 Labels Desaturated") | Desaturated World Terrain Reference Labels Light, plus desaturated-specific copies of Town Labels and City Points — see below |

## Layers shown (top to bottom within each group, as returned by the API)

### Base Desaturated group

| # | Layer | Source | On? | Opacity | Notes |
|---|---|---|---|---|---|
| 0 | Vermont Protected Lands Database | [AGOL hosted FeatureServer](https://services1.arcgis.com/BkFxaEFNwHqX3tAw/arcgis/rest/services/FS_VCGI_OPENDATA_Cadastral_PROTECTEDLND_poly_SP_v2/FeatureServer/0) | On | 0.25 | Filtered to `INT_ORGTYP` = `STAT`/`LOC`/`FED` **or** `DESIGNAT` = `SF`/`SP`/`ML`/`MF`/`MP`/`SL` — see [`protected-lands.md`](../../data-sources/protected-lands.md) |
| 1 | Alpine Trails — VT E911 Other Mapped Features of Interest | [shared FeatureServer](https://services1.arcgis.com/BkFxaEFNwHqX3tAw/arcgis/rest/services/FS_VCGI_OPENDATA_Emergency_FOOTPRINTS_poly_SP_v1/FeatureServer/0) | On | 0.67 | |
| 2 | Golf Courses — VT E911 Other Mapped Features of Interest | same FeatureServer | On | 0.75 | |
| 3 | Quarries — VT E911 Other Mapped Features of Interest | same FeatureServer | On | 0.41 | |
| 4 | 1ft Lidar Contours — Dark Olive DASHED | Vector tile, item `1dc25cb00c084249b3ec5dea89fbb752` | On | 0.2 | Index Major/Minor solid, Intermediate dashed — see [style folder](../../contour-styles/dark-olive-dashed/README.md) |
| 5 | VT Data — E911 Driveways | [AGOL hosted FeatureServer](https://services1.arcgis.com/BkFxaEFNwHqX3tAw/arcgis/rest/services/FS_VCGI_OPENDATA_Emergency_DW_line_SP_v1/FeatureServer/0) | Off | — | Minimum scale 1:2,943 (zoomed in only) |
| 6 | Human Geography Detail — Blue Water **Light Roads Desat** | Esri Living Atlas vector tile, VCGI-styled | On | — | Water, road casings, trails, and railroad all lightened against Positron-benchmarked values — see [style file](../../basemap-styles/human-geography-detail-blue-water-light-roads-desat) |
| 7 | Vermont Significant Wetlands Inventory | [AGOL hosted feature layer](https://services5.arcgis.com/Uzks6LSde6r23wwG/arcgis/rest/services/Vermont_Significant_Wetland_Inventory/FeatureServer/0) | On | 0.75 | Symbol color set to `#5eabc4` (hue preserved from the original `#00AEEF`, saturation roughly halved) — a deliberate exception to the otherwise near-monochrome palette, since wetlands are a regulatory/thematic feature where losing the color cue would reduce usability |
| 8 | Buildings 2022 (White) | Vector tile, item `b9f60490ca3d4a3f8d6af6c80e4b8c96` — also used by Test 02d (Base) and Test 02f (Desaturated Imagery), not Desaturated-specific | On | — | Flat `#f1f1f1` fill + `#dbdbda` outline — see [style file](../../basemap-styles/buildings-2022-white-desat). Scale range 1:23,411–1:12. **Slated for replacement** by a restyled Esri Living Atlas building layer — see [`basemap-styles/README.md`](../../basemap-styles/README.md#variants) (`human-geography-buildings-desat`), not yet swapped in |
| 9 | VT Data — E911 Alpine Ski Lifts | [AGOL hosted feature layer](https://services1.arcgis.com/BkFxaEFNwHqX3tAw/arcgis/rest/services/FS_VCGI_OPENDATA_Emergency_ALPINELIFTS_line_SP_v1/FeatureServer/0) | On | — | Minimum scale 1:48,529 (zoomed in only) |
| 10 | VT Mask - GeoJSON Test | [`vermont-mask.geojson`](../../basemap-styles/human-geography-detail-blue-water/vermont-mask.geojson) | On | — | Scale range 1:0–1:794,605 |
| 11 | VT Data - State Boundary | [AGOL hosted FeatureServer](https://services1.arcgis.com/BkFxaEFNwHqX3tAw/arcgis/rest/services/FS_VCGI_OPENDATA_Boundary_BNDHASH_poly_vtbnd_SP_v1/FeatureServer/0) | On | — | Transparent fill, light gray `#e0e0e0` dashed outline — already neutral, not re-styled |
| 12 | VT Basemap 2026 Context Boundaries **DESAT** | VCGI vector tile layer, item `a6a4272f7f904905b13644e20de6f6ea` | On *(presumed — no explicit `visibility` key)* | — | Water desaturated to `#d4dadc`, matching Light Roads Desat's water fill — see [style file](../../basemap-styles/vt-basemap-2026-context-boundaries-desat); boundary-line grays unchanged. Scale range extends to 1:867,647 here (vs. 1:794,117 in the non-desaturated version) |

### Boundaries group (Group layer item)

Identical to Base Topo/Base — see
[Test 02b's writeup](../topographic-test-02b-world-terrain-labels/README.md#boundaries-group-group-layer-item).
Not re-styled for this configuration.

### Labels Desaturated group

| # | Layer | Source | On? | Notes |
|---|---|---|---|---|
| 13 | World Terrain Reference Labels Light **Desaturated** | VCGI vector tile layer, item `8c0999ee861c4c66801b6bcb1bc0ffd6` | On *(presumed — no explicit `visibility` key)* | All water-feature label text (lakes, rivers, bays, marine/ocean, ferry route names) desaturated to `#9DA9B1`; marine label halos normalized to the standard `#fcfcfa`; trail/pedestrian label family (`Road/label/Pedestrian`, `Road tunnel/label/Pedestrian`, `Trail or path/label/Default`, `Pedestrian/label/Default`) lightened to `#b6bcad` — see [style file](../../basemap-styles/world-terrain-reference-labels-light-desat). `minScale` ≈ 1:749,999 (handoff point with City Points DESAT's `maxScale`, row 15) |
| 14 | VT Basemap 2026 Town Labels Manual Deconflict **DESAT** | VCGI vector tile layer, item `70bdd74a5472484eaa169b583a642237` — Save As copy of the shared item (`04faa79cda0446759b7024bb9b46e3ff`, used as-is by Base Topo/Base) | On *(presumed)* | Text color lightened `#505050` → `#758191`, matching `Neighborhood`'s color — see [style file](../../basemap-styles/vt-basemap-2026-town-labels-desat) |
| 15 | VT Basemap 2026 City Points WM - Levels 6 7 8 **DESAT** | VCGI vector tile layer, item `77b6f532de0b4da091cbc07f1d38a75c` — Save As copy of the shared item (`a58653bb5d8947b0909ccbdec1cb463f`, used as-is by Base Topo/Base) | On *(presumed)* | Text color lightened `#505050` → `#758191` across all three zoom tiers (Default/Regional/Other), including the Barre tier placement fix (moved to the close-in-only tier, matching Middlebury/White River Junction); circle marker stroke (`#4E4E4E`) unchanged — see [style file](../../basemap-styles/vt-basemap-2026-city-points-desat) |

## What's different from Base Topo / Base

Every vector-tile style with a saturated color (water fills/lines,
water-feature labels, ferry-route labels) has a desaturated sibling
substituted in, as do Town Labels and City Points once their text color
turned out too dark relative to everything else once lightened. Town
Boundaries and State Boundary are already neutral enough to reuse as-is
without a separate copy. The one deliberate exception is the Wetlands
Inventory
symbol, kept at a reduced-but-still-visible saturation (`#5eabc4`) so
the regulatory/ecological meaning of the symbol isn't lost — see the
layer table above for the reasoning.

## Related

- [`../topographic-test-02b-world-terrain-labels/README.md`](../topographic-test-02b-world-terrain-labels/README.md) —
  the Base Topo configuration
- [`../topographic-test-02d-base/README.md`](../topographic-test-02d-base/README.md) —
  the Base configuration this one's structure most directly parallels
- [`../README.md#reusable-group-layers`](../README.md#reusable-group-layers) —
  all three configurations (Desaturated, Base, Base Topo), with stacking
  order
- [`../../basemap-styles/README.md`](../../basemap-styles/README.md) —
  index of every desaturated style variant and its exact color changes
- [`../README.md`](../README.md) — index of all webmap tests
