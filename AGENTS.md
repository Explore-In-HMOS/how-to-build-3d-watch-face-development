# How to build 3D watch face development

HarmonyOS smart watch codelab: a real-time 3D watch face built from a procedural scene graph with ArkGraphics 3D. It renders a silver dial, rose gold indices, a centre cap and baton hour, minute and second hands driven by the system clock. A shadow-casting directional "sun" key light is re-aimed from the gravity sensor, so the hand shadows move across the dial as the wrist tilts; a fill light has no shadows. Rendering runs on a 30 fps timer (1 fps in ambient mode) and stops while the page is hidden. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkGraphics 3D (`Scene`, `Camera`, `Light`, custom geometry, metallic-roughness materials, shadows), Sensor Service Kit (`sensor.SensorId.GRAVITY`), Basic Services Kit (`BusinessError`), ArkUI (`Component3D`) |
| Permissions | None declared |
| Tests | Template only |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Creates `WatchFaceEngine`; `init` in `aboutToAppear`, `resume`/`suspend` on page show/hide, `destroy` in `aboutToDisappear` |
| `entry/src/main/ets/watchface/WatchFaceEngine.ets` | `Scene.load()`, camera, ticker (`FPS_ACTIVE`, `FPS_AMBIENT`), `tick()` (hand angles, sun update, `renderFrame`), `setAmbientMode` |
| `entry/src/main/ets/watchface/SceneGraph.ets` | Backdrop, dial disc, 12 indices under `indexPivot`, hand pivots (`hourPivot`, `minutePivot`, `secondPivot`), centre cap |
| `entry/src/main/ets/watchface/Lighting.ets` | Fill and key directional lights, `applySun(gx, gy, gz)`, shadows off in ambient mode |
| `entry/src/main/ets/watchface/Materials.ets` | `PbrSpec`, `Finishes` presets (silver dial, rose gold, ...), `Materials.create` with `shadowReceiver` |
| `entry/src/main/ets/watchface/TiltSensor.ets` | Gravity subscription at 50 ms, low-pass filter (`ALPHA` 0.15), `dirty` flag |
| `entry/src/main/ets/watchface/MathUtil.ets` | Quaternions (`aboutZ`, `fromTo`), `lerp`, `length3` |

## How the engine works

- Hands rotate on pivot nodes with `MathUtil.aboutZ(-theta)`; angles come from `Date.now()`, which is UTC epoch time, so the hour hand shows UTC unless a time zone offset is added.
- The sun is only re-aimed when the sensor marked new data (`dirty`); each tick then calls `scene.renderFrame({ alwaysRender: false })`.
- `setAmbientMode` exists but nothing calls it; wire it to an ambient/AOD signal to get the 1 fps mode.
- `TiltSensor.stop()` calls `sensor.off(GRAVITY)` on every suspend; keep start and stop paired.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch (tilt needs the real sensor). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Unsubscribe sensors and stop timers when the page hides; this is a battery-aware sample.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
