# Project Plan

## Goal

Build an offline-first, single-device autonomous obstacle detection and guidance assistant with Flutter for Android (hardware-independent, `minSdk 24+`). Core safety logic must be testable with `flutter test` without a camera or physical device.

## Architecture

Keep responsibilities in these layers:

- `lib/core/`: pure Dart safety logic and data handling; no Flutter, camera, plugin, or AI imports.
- `lib/sensors/`: IMU/pitch input only.
- `lib/vision/`: camera input, swappable vision adapter, and model inference.
- `lib/feedback/`: speech and other user feedback.
- `lib/logging/`: telemetry and CSV export.
- `lib/ui/`: configuration, live status, errors, and telemetry display.

The vision adapter reports through a minimal `VisionFrameResult` contract, keeping `vision/` decoupled from `core/`. It contains `timestamp`, `yoloMs`, `depthMs`, `depthCenterRaw`, optional `depthLeftRaw` and `depthRightRaw`, `y35`, `y50`, `y65`, `y80`, and `centerLabel`.

## Vision and Safety

**Plan A:** Use `ultralytics_yolo ^0.9.9` with `yolo26n` and COCO labels, plus periodic `yolo26n-depth` metric-depth inference. Schedule both on one camera stream with drop-frame scheduling.

**Plan B:** If the Day-1 spike fails, use `camera` with `flutter_litert`.

Depth is primary for safety: COCO does not include walls, closed doors, or stairs. Run depth periodically regardless of YOLO detections. If depth indicates a critical obstacle and `centerLabel` is null, still warn the user with “obstacle ahead”.

No device-specific values may be hardcoded. Configure `a`, `b`, `cameraHeightMeters`, and `verticalFovDeg` per device. Convert raw depth using linear calibration:

`d_cal = a * d_raw + b`

### Phase 1 Filters

- **Ground plane:** Combine IMU pitch from `sensors_plus ^7.1.0` with camera height and vertical-FOV geometry to check expected ground depth. This filter has a blind spot: obstacles shorter than approximately `margin * cameraHeight` may be treated as ground—about 33 cm for a 1.3 m camera height and a 0.25 margin.
- **Asymmetric distance smoothing:** Use `alphaDown = 0.7` and `alphaUp = 0.3`. Confirm sudden distance drops with one reading before accepting them. Keep the sudden-drop checks in separate `if` statements so a bad spike such as `3.5 -> 0.4 -> 2.5` never leaks `0.4` into the accepted distance.
- **Guidance state:** Implement a three-state `SAFE` / `CAUTION` / `STOP` FSM with hysteresis and cooldown.

## Offline Data and Privacy

- Keep camera frames in RAM only; never persist them.
- Embed models or cache them locally for offline inference.
- Store per-device calibration in `shared_preferences`.
- Write telemetry as CSV using `path_provider` and support export with `share_plus`.
- Keep runtime errors and telemetry visible on-screen as well as CSV-exportable.

## Limits and Validation Cautions

Test textureless white walls, transparent glass doors, and descending stairs explicitly; these are known physical limits. An external NYU 200-image error figure of `0.32` is a caution, not an expected phone result. “Depth catches walls/doors” is a hypothesis to test, not a proven result.

## Target Toolchain

- Flutter `3.50.4`
- Dart `3.14.4`
- Java `17`
- Android SDK API `36`; do not install emulator images.

## Phases

0. Create `docs/PLAN.md` and `.github/copilot-instructions.md`.
0.1. Set up a minimal devcontainer, an empty Flutter Android app, and GitHub Actions workflow `android_ci.yml` that produces `app-debug.apk`.
1.1. **Day-1 spike:** Test dual-model alternating inference; show errors and telemetry on-screen; log CSV; capture empty-corridor `y35..y80` and `pitchDeg`.
1.2. Implement pure-Dart `core/` filters and the three-state FSM with hysteresis and cooldown; add unit tests.
1.3. Deliver the Phase 1 MVP with Turkish TTS (`flutter_tts ^4.2.5`) and field-test a chair, person, wall, closed door, and empty corridor.
2. Add left/right corridor guidance.
3. **Optional:** Add sliding-window TTC, low-light/latency fail-safe behavior, and multi-device benchmarks.
