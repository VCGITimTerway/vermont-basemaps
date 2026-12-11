# Cross-Platform Publishing: Foundational Basemap Layers

For each of the basemap's foundational layers (terrain, contours, Blue
Water detail, building footprints, E911 recreation features — the same
set now carried in the Base Topo/Base Group Layer configurations),
what it takes to get it serving cleanly on **both** ArcGIS (Map Viewer,
Experience Builder) and open-source (MapLibre/Leaflet) apps, given where
it's published today. Companion to [`foundational-layers.md`](foundational-layers.md),
which covers the architecture generally — this is the concrete, per-layer
punch list.

**Status: contingent, not a committed roadmap.** The analysis below
assumes ArcGIS/open-source parity is a goal worth pursuing. That isn't
settled — the near-term driver of this work is the **Vermont Atlas**, an
in-development application built on Esri's ArcGIS SDK, and whether an
open-source (MapLibre) equivalent is even needed right now is still an
open question (see
[`foundational-layers.md`](foundational-layers.md#gaps--open-questions),
Gaps 2–4). Read this as the per-layer punch list for *if/when*
open-source parity becomes a priority, not as a decided publishing
format or migration plan.

## Candidate recommendation (if open-source parity is pursued): one PMTiles tileset per background/cartographic layer, not two separate publishing paths

For layers that are purely cartographic background (contours, hydrography
lines, place-name labels, building footprints shown as context — anything
that doesn't need click-for-attributes in Map Viewer), publish **one**
PMTiles tileset and reference it from both platforms: directly in
open-source apps, and from ArcGIS Online via a `style.json`-based Vector
Tile Layer item (same pattern already used for the contour and Human
Geography Detail styles in this repo). There's no need to *also* maintain
a separate native Esri Vector Tile Service for these — Map Viewer's
Vector Tile Layer doesn't support click popups regardless of whether it's
backed by a native Esri service or a PMTiles tileset, so nothing is lost
by consolidating to one pipeline, and a MapLibre app on the open-source
side can still get full click-popup behavior from that same tileset via
[`map.queryRenderedFeatures()`](https://maplibre.org/maplibre-gl-js/docs/API/classes/Map/#queryrenderedfeatures) —
MVT tiles carry real per-feature attributes even though Map Viewer
doesn't expose them.

Layers where Esri users specifically need click-for-attributes (the E911
interest layers, Wetlands, etc.) keep their Feature Service as-is — that
requirement doesn't go away. A PMTiles tileset can still be built from the
same source for the open-source side's rendering and popups.

## Per-layer status

**Legend:** ✅ done/working · 🔧 straightforward, not yet built

| Layer | Currently published as | ArcGIS | Open-source (PMTiles/TiTiler) | Notes |
|---|---|---|---|---|
| Lidar DEM Hillshade | ArcGIS cached ImageServer ([`IMG_VCGI_LIDARHILLSHD_WM_CACHE_v1`](../data-sources/hillshade-bare-earth.md)) | ✅ | ✅ (TiTiler, same COG) | Raster — TiTiler is the shared single pipeline here, same role PMTiles plays for vector |
| 2023 QL1 DEM — TiTiler styled | Same COG via TiTiler | ✅ | ✅ (TiTiler) | Working precedent for "one raster pipeline, two consumers" |
| Alpine Trails (E911) | [AGOL hosted FeatureServer](../data-sources/README.md), shared `FOOTPRINTTYPE`-coded service, `capabilities: Query,Extract` | ✅ | 🔧 | Export → tippecanoe → PMTiles; keep the Feature Service for Esri popups, PMTiles + `queryRenderedFeatures` covers open-source popups |
| Golf Courses (E911) | Same shared FOOTPRINTS service, `FOOTPRINTTYPE = G1` | ✅ | 🔧 | One tippecanoe run against the whole service covers this and Alpine Trails/Quarries together, filtered client-side by `FOOTPRINTTYPE` |
| Quarries (E911) | Same shared FOOTPRINTS service, `FOOTPRINTTYPE = Q1` | ✅ | 🔧 | Same export as above |
| 1ft Lidar Contours (Dark Olive) | Esri Vector Tile Service (`VECTOR_VCGI_CN1TGEN_WM_v1`) **and** a queryable ArcGIS Server MapServer | ✅ | 🔧 | Export source confirmed — see [`contours-1ft.md`](../data-sources/contours-1ft.md#current-source) |
| Human Geography Detail — Blue Water | Esri Living Atlas (`World_Basemap_v2`), customized copy in [`basemap-styles/`](../basemap-styles/human-geography-detail-blue-water/README.md) | ✅ | 🔧 | Licensed Esri content, not exportable as-is. Open-source equivalent confirmed — see [`surface-waters.md`](../data-sources/surface-waters.md) |
| Vermont Significant Wetlands Inventory | [AGOL hosted FeatureServer](https://services5.arcgis.com/Uzks6LSde6r23wwG/arcgis/rest/services/Vermont_Significant_Wetland_Inventory/FeatureServer/0) (ANR, who are VCGI staff — no cross-org data-sharing question here) | ✅ | 🔧 | Standard export |
| Buildings 2022 | Being retired — VCGI decided to source basemap buildings from the Esri Living Atlas `Building` layer (`World_Basemap_v2`) instead, see [`building-footprints-cmp.md`](../data-sources/building-footprints-cmp.md) | ✅ (old item) | N/A — not headed to PMTiles | Not a PMTiles candidate: the replacement is another Esri Living Atlas layer, restyled per basemap (see [`basemap-styles/README.md`](../basemap-styles/README.md#variants), `human-geography-buildings-*`), not an export pipeline |
| E911 Alpine Ski Lifts | [AGOL hosted FeatureServer](https://services1.arcgis.com/BkFxaEFNwHqX3tAw/arcgis/rest/services/FS_VCGI_OPENDATA_Emergency_ALPINELIFTS_line_SP_v1/FeatureServer/0), `capabilities: Query,Extract` | ✅ | ✅ (proof of concept) | See [`../pmtiles-pipeline/alpine-ski-lifts/`](../pmtiles-pipeline/alpine-ski-lifts/README.md) — a working PMTiles file exists; production build should use tippecanoe once Docker is available (not installed in this environment) |
| VT Mask (GeoJSON) | [This repo](../basemap-styles/human-geography-detail-blue-water/vermont-mask.geojson), served via GitHub Pages | ✅ | ✅ | Already cross-platform as-is |
| Human Geography Label | Esri Living Atlas vector tile | ✅ | 🔧, needs its own source | Licensed Esri content. Candidate VCGI source for place names generally: `BasemapLandmarks_GEONAME` (metadata record identified, not yet opened) |
| World Terrain Reference Labels (used in [Test 01b](../webmap-tests/topographic-test-01b-world-terrain-labels/README.md) in place of the four rows above) | Esri Living Atlas (`World_Basemap_v2`), VCGI-styled copy referencing Esri's "World Terrain Reference Label" cartography | ✅ | 🔧 | Same licensing situation as Blue Water. Combines place names, water-feature names, and mountain/peak labels in one layer — cartographically strong, but an open-source equivalent needs to combine Lake/Pond Labels, River/Stream Names, Mountains and Hills, and VHDCARTO water-feature names into one comparably cohesive style, not just source one dataset |
| Mountains and Hills | [ArcGIS MapServer sublayer](https://maps.vcgi.vermont.gov/arcgis/rest/services/VCGI_services/VCGI_BASEMAP_WM_v2/MapServer/4), `capabilities: Map,Query,Data` | ✅ | 🔧 | Standard export |
| Lake and Pond Labels | [ArcGIS MapServer sublayer](https://maps.vcgi.vermont.gov/arcgis/rest/services/VCGI_services/VCGI_BASEMAP_WM_CACHE_v2/MapServer/25), `capabilities: Map,Query,Data` | ✅ | 🔧 | VCGI-sourced place-name labels — a real alternative to Esri's Human Geography Label layer |
| River and Stream Names | [ArcGIS MapServer sublayer](https://maps.vcgi.vermont.gov/arcgis/rest/services/VCGI_services/VCGI_BASEMAP_WM_CACHE_v2/MapServer/30), `capabilities: Map,Query,Data` | ✅ | 🔧 | Same as Lake and Pond Labels |

## Suggested next steps, roughly in order

1. Run the Alpine Ski Lifts proof of concept through real tippecanoe
   (once Docker is available) and compare against the hand-rolled
   version in [`pmtiles-pipeline/alpine-ski-lifts/`](../pmtiles-pipeline/alpine-ski-lifts/README.md).
2. Swap each basemap's "Buildings 2022" layer over to the new Living
   Atlas-based replacement (decided, styles prepared — see
   [`building-footprints-cmp.md`](../data-sources/building-footprints-cmp.md)
   and [`basemap-styles/README.md`](../basemap-styles/README.md#variants) —
   not yet done in any webmap), and open `BasemapLandmarks_GEONAME` to
   confirm it's the right VCGI source for general place names (same
   approach used for the DEM/hillshade/contours/parcels/boundaries
   profiles already done in [`data-sources/`](../data-sources/README.md)).
3. Build the contour export from the MapServer's per-tier sublayers,
   replacing the current Esri-only Vector Tile Service with the shared
   PMTiles pipeline described above.
4. Build the export from VCGI's VHDCARTO waterbody/waterline services as
   the open-source equivalent for Human Geography Detail — Blue Water.
