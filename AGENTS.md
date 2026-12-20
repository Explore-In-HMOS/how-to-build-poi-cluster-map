# How to Build POI Cluster Map

HarmonyOS smart watch codelab for Map Kit on a round screen: a full-screen `MapComponent` centered on Istanbul with a `ClusterOverlay` of 20 neighborhood POIs and a `MassPointOverlay` of 141 dots spread over Europe. Tapping a cluster sets its marker title ("N spots"), animates the camera to it and shows a count panel; the custom info window is drawn through a `MarkerDelegate` builder, and an `ArcButton` at the bottom edge toggles the dot layer. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `map`, `mapCommon`), ArkUI (`ArcButton`, `ColorMetrics`), Basic Services Kit (`AsyncCallback`) |
| Permissions | `ohos.permission.INTERNET` |
| Bundle | `com.hmosdemos.wearable.how_to_build_poi_cluster_map` |
| Minimum APIs | `MassPointOverlay` needs API 20; `ClusterOverlay` and `MarkerClusterInfo` API 12 |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Map setup on `mapLoad`, mass point layer, cluster layer with `markerClusterClick`, `massPointOverlayClick` listener, info window builder, count panel, `ArcButton` toggle |
| `entry/src/main/ets/model/MockPoiData.ets` | `MOCK_CLUSTER_ITEMS` (20 Istanbul POIs), `MOCK_MASS_POINTS` (141 items), `MAP_CENTER`, `MAP_INITIAL_ZOOM` (11), `CLUSTER_DISTANCE` (80) |
| `entry/src/main/resources/rawfile/dot.png` | Icon of every mass point |
| `entry/src/main/resources/base/element/` | Panel and button colors, panel strings |

## Before it runs

- Map Kit must be enabled for the app in AppGallery Connect, and the bundle name must match the AppGallery Connect app (`com.hmosdemos.wearable.how_to_build_poi_cluster_map` or your own).
- `module.json5` has no `client_id` metadata; Map Kit identifies the app through its signing profile or a `client_id` metadata entry, so the map stays blank until one of them matches the AppGallery Connect app.
- The watch needs internet access for map tiles.

## How the map works

- Overlays and the mass point tap listener are added inside the `mapLoad` event handler registered in `mapCallback`.
- `onPageShow`/`onPageHide` call `mapController.show()`/`hide()`; keep them when adding pages.
- Pinch zoom re-aggregates clusters on its own; the transparent full-screen `Column` closes the count panel on tap.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK 6.0.1(21)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Map Kit needs a signature tied to the AppGallery Connect app, so use a manual profile (or automatic signing with a signed-in account that owns the app) with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep POI data mock and local; do not add real user locations.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json` with real credentials.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
