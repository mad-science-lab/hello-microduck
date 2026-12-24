# MicroDuck Flutter App

> Unofficial English translation of the original. [中文原文](./README.zh-CN.md)

This is the main implementation of the current mobile app. The UI, input, native HTTP, and the local mesh are all implemented in Flutter / Dart. It does not use a WebView. This directory is the unified mobile app (iOS / Android) main source directory in the `hello-microduck` repository. The original standalone repository `microduck-mobile` has been retired. All future changes are maintained and pushed in this repository.

## Pages

- Control: top status + battery (`battery` from `robot.health`, which the firmware converts from the servo bus voltage) + 3D model (follows the live joint angles pushed by `/stream`, smoothed between frames) + main controller temperature at the bottom left (`cpu_temp_c`). The action bar and the "Actions" panel are read from the robot's skill table (`/skills` → `robot.skills`), including `.onnx` actions imported on the main controller. In the panel, long-press to enter sort mode; the order is stored on the device. The center button works like the gamepad Start button: relax → stand up (`robot.init`) → start walking (`robot.enable`) → stop walking. Walk / wheel-skate is a two-step toggle, and you must confirm you are wearing wheel skates before switching. In head mode, you can choose the joystick amplitude (small / medium / large). Every "Relax" needs confirmation in a dialog.
- Calibration: tap "Calibration" → confirm (this relaxes the robot first) → you only enter after switching to calibration mode. The 3D model lies on its back, with a book under its head, in side view (head on the left). You can switch between "Live" and "Zero reference". There are three tabs: right leg / head / left leg. Tapping a servo or a model part highlights that servo. "Set as zero" pre-fills the joint limits from the official model. "Finish calibration" switches back to motion mode after confirmation.
- Connection: scan for nearby MicroDucks and complete Bluetooth pairing, then tap "Enter robot control". When you need the joystick or calibration, you can first set up Wi-Fi or a phone hotspot so that the phone and the robot are on the same network. When entering a LAN address directly, the SSH port defaults to `22`, and you can change it to match the robot's configuration.
- Bluetooth-mode home page: status / battery (`robot.health`), stand up (`robot.init`), start / stop policy (`robot.enable`), action table and execution, and restarting the servos. Functions that the firmware does not allow over Bluetooth (joystick, sound, relax, power off, walk / wheel-skate switching, calibration) are greyed out, with an explanation of alternatives.
- Sensors: level (IMU), radar (ToF 8×8). The camera mini-window can be enlarged to view the live WebRTC video. The phone rotation angle is remembered separately for each robot.

Connection methods (directly compatible with the built-in channels of the kissqy/Microduck-kissqy firmware; nothing needs to be deployed on the robot):

| Channel | Firmware service | Purpose |
|---|---|---|
| Bluetooth | btd | Discovery, pairing, network setup (including phone hotspot), status, stand up / policy, actions |
| WebRTC | mediad (ws://IP:8443; no internet needed on the LAN) | Joystick, 3D live sync (robot.subscribe at 20 Hz), radar, sound, relax, stop, power off, actions |
| SSH (radxa@IP, same as the kissqy controller) | robotd unix socket + service.sh | Calibration (busStatus / busCommand), switching motion / calibration mode (sudo), walk / wheel-skate switching |

After Bluetooth pairing, if the phone can reach the robot's IP, WebRTC connects automatically and all features unlock. With Bluetooth only, features the firmware disallows are greyed out. The SSH password is only asked for during the first calibration or mode switch, and is stored only in memory. `gateway/` is the old self-built gateway, which the app no longer uses.

Demo data is clearly labeled.

## R3 V360

- After connecting to a V360 over the LAN, the "Control" page provides free exploration, laser tracking, and a stop for autonomous behavior. Before starting light tracking, follow the original procedure: enable walking and stand steady. The interface shows the camera frame, the light spot, and the ground localization status. When the firmware reports that the robot has been lifted, the app shows that stepping is paused.
- Continue to use the original confirmation flow through the existing "Walk / wheel-skate" switch. After autonomous behavior ends, you can switch to wheel-skating.
- Open any sensor card and tap "M4" in the sensor panel. This reads the D1–D7 status over SSH, with host fingerprint verification. Fill-light writes use the firmware's `robot.flashlight`. When a head IMU frame is received, the head pose and six-axis data are shown.
- The radar only treats zones with a valid status code and a target as a distance. Older firmware that omits the target count can still have its status code and distance read.
- Below V360, older firmware continues to use the original connection and control flow. The phone video picture can be rotated by 90°. The mainboard pixel calibration is saved on the Hello camera page.

## iPhone daily use: install the Release

> Read before deploying: [docs/iOS真机部署注意事项.md](docs/iOS真机部署注意事项.md)

If opening the app from the home screen shows "In iOS 14+, debug mode Flutter apps can only be launched…", the phone has the Debug build installed. For everyday use, rebuild and install the Release build over it:

```bash
xcrun devicectl list devices
bash scripts/install-ios-release.sh <设备UDID>
```

If the phone is not connected for now, you can first generate a signed Release product:

```bash
bash scripts/install-ios-release.sh --build-only
# Once you know the actual path printed by the script, install over it later:
xcrun devicectl device install app --device <设备UDID> <Release产物路径>
```

The script always uses `--release`, and checks the AOT output, the app identifier, and the signature. The build runs in `/private/tmp/microduck-mobile-release.*`. This avoids signing failures caused by Finder metadata that a cloud-synced Documents directory attaches. The source code is still whatever the current project says.
The script also saves `build/releases/MicroDuck-iOS-Release.zip`. If the temporary output has been cleaned up, you can unzip the archive into `/private/tmp`, then use `devicectl` to install the `Runner.app` inside. If Flutter is not on your PATH, set `FLUTTER_BIN=/path/to/flutter/bin/flutter`. The script will also try to reuse the SDK path in `ios/Flutter/Generated.xcconfig`.

Installing over an existing app keeps the same app's data. Developer signing validity depends on the provisioning profile. A Release build does not extend the signing validity. After installing, quit the app and reopen it from the home screen. Disconnect the Mac and retry to confirm that the main screen opens normally.

## Development

```bash
flutter pub get
flutter test
flutter run
```

`flutter run` reinstalls the Debug build by default. After debugging, re-run the Release install script above to restore the everyday version.

Initial development used Flutter stable 3.47.9. The current generated configuration uses 3.50.0.
The SDK restored on 2026-11-21 is located at `/private/tmp/microduck-flutter-3.50.0`. To use it:

```bash
FLUTTER_BIN=/private/tmp/microduck-flutter-3.50.0/bin/flutter bash scripts/install-ios-release.sh --build-only
```

This is a temporary SDK that may be cleaned up by the system. For long-term use, we recommend installing Flutter into your own development tools directory.

iOS project: `ios/Runner.xcworkspace`. Android project: `android/`. Bundle ID: `com.heran.microduckApp`, which differs from the pre-migration version and the official protocol version.

The local Documents directory attaches extended attributes to build outputs, which causes simulator signing of Flutter.framework to fail. This time, the same source was synced to `/private/tmp/microduck-flutter-analysis` for building. The product is at `build/ios/iphonesimulator/Runner.app` in that directory. A Chinese path also triggers an initialization parsing issue in the current Dart LSP, so static analysis is also run on that temporary copy. The temporary copy is not the main source directory.

## Local models

`tool/convert_model.py` exports `tool/microduck.glb` + `tool/web_kinematics.json` to:

- `assets/robot.mesh`: triangles in the zero pose (quadric-error mesh reduction, winding order unified so normals point outward). The high 8 bits of the color field record which part the item belongs to and "which joint the servo housing drives".
- `assets/robot_joints.json`: parent-child relationships of each part, joint pivots and rotation axes, and the display standing pose.

At runtime the app computes forward kinematics for the pose and renders with a pure-Dart depth-buffer rasterizer (per-pixel depth comparison, so there is no more clipping from the painter's algorithm). Tap selection is also pixel-accurate. To regenerate:

```bash
uv run --python 3.12 --with trimesh --with numpy --with networkx --with scipy --with fast-simplification python tool/convert_model.py
```

## Verification scope

- Verified on three logical screen sizes: 360×640, 375×667, and 390×844. All directional buttons are visible on the first screen.
- Unit tests cover release/stale-feedback handling, native HTTP authentication and session sequence numbers, grouped servos, and clearing targets on switch.
- The iOS simulator build and run succeeded. Android has no SDK/Java yet, so no APK has been produced. The real robot and real devices on both platforms have not been acceptance-tested.
- iOS only allows the necessary LAN access. The Android release keeps the system default HTTPS policy. Before the existing HTTP gateway is officially released, trusted TLS must be configured, or network security rules must be set to explicitly limit the robot's domain.
- The first Flutter version has not yet restored the old page's IMU history curve or raw JSON viewing. Live values, ToF, calibration, and motion control have been migrated.
