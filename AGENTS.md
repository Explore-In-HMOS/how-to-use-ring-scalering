# How to Use Ring and ScaleRing

HarmonyOS smart watch codelab that pairs a 5-minute countdown `TextTimer` with a progress ring. The start screen is an `ArcList` ("Select Progress") with two entries; each opens a "Break" screen where a `Progress` of type `Ring` (yellow-orange gradient) or `ScaleRing` (orange) fills as the timer counts down, with an orange `ArcButton` labelled EXIT at the bottom. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `@Builder` route map; state V2 (`@ObservedV2`, `@Trace`) for the navigation singleton |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `ArcListItem`, `ArcButton`, `ColorMetrics`, `ComponentContent`) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` root, `routeMap` for `ProgressList`, `ScaleRing`, `Ring`; title bars hidden |
| `entry/src/main/ets/pages/ProgressListPage.ets` | `ArcList` with a `ComponentContent` header and the two progress entries |
| `entry/src/main/ets/pages/RingPage.ets` | `ProgressType.Ring` with `LinearGradient`, countdown `TextTimer`, EXIT `ArcButton` |
| `entry/src/main/ets/pages/ScaleRingPage.ets` | Same screen with `ProgressType.ScaleRing` |
| `entry/src/main/ets/services/NavigationService.ets` | Singleton holding the shared `NavPathStack` (`pageInfos`); `PageModel` and `pageList` are unused |
| `entry/src/main/ets/viewmodel/ProgressViewModel.ets` | `navigateToPage(route)` pushes a route on the shared stack |

## Navigation gotchas

- Route names are plain strings (`'ProgressList'`, `'ScaleRing'`, `'Ring'`) matched in `routeMap`; keep both sides in sync.
- `NavDestination.onBackPressed(() => true)` swallows the system back gesture on every sub-page.
- EXIT calls `pushPath('ProgressList')` instead of popping, so each round trip adds two entries to the stack.
- `onBackPress` in `RingPage`/`ScaleRingPage` resets the timer, but those structs are not `@Entry` pages, so it is not called.
- The ring uses `total: 300` and `value` from `TextTimer.onTimer`'s `elapsedTime`; check the unit on a device if you change `format` or `count` (`300000` ms).

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (README: 5.1.0.842).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Use the round-screen Arc components (`ArcList`, `ArcButton`) for new watch screens, as the existing pages do.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
