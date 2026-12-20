# Bee Swarm Mobile 1.0.0

An original Android project for a floating Roblox joystick-pattern controller. It is not Revolution Mobile and does not contain its proprietary source.

## Features
- Movable floating panel that can be displayed over Roblox, kept alive with an ongoing Android notification.
- Circle, Zigzag, Sweep, and Square directional drag patterns.
- Manual movespeed setting and joystick center/radius calibration.
- Start, Stop, Emergency Stop, collapse, and close controls.
- Uses Android AccessibilityService gesture dispatch for user-triggered touch input.
- Does not request screen recording, MediaProjection, screenshots, OCR, or accessibility window-content retrieval.

## Honest limitations
- This is a configurable input macro, not an automatic game bot.
- It cannot see the avatar, tokens, field boundaries, hive, obstacles, or game state.
- Movespeed is a manual setting that adjusts gesture duration; the app does not measure actual in-game speed.
- Each directional drag is a separate gesture and releases between directions. Roblox's virtual joystick may not interpret this as continuous joystick holding on every device/game layout.
- Joystick X/Y and radius must be calibrated manually for the phone and Roblox control layout.
- Test with a low setting in a safe area. Stop immediately if the avatar moves unexpectedly.
- Android Accessibility permission is powerful. Enable it only if you understand that it allows this app to send touch gestures.

## Build on GitHub from a phone
1. Create a private GitHub repository.
2. Upload the contents of this project folder (`BeeSwarmMobile`) to the repository root. The root should show `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, and `app/`.
3. In the repository, open Actions. Choose “set up a workflow yourself”.
4. Replace the sample YAML with the workflow from `docs/github-build-workflow.yml`, then commit it as `.github/workflows/build-apk.yml`.
5. Open Actions, select “Build Bee Swarm Mobile APK”, tap “Run workflow”.
6. When it finishes, open the run and download the `BeeSwarmMobile-debug-apk` artifact. Extract it and install `app-debug.apk`.

## First launch
1. Install and open Bee Swarm Mobile.
2. Allow “Display over other apps”.
3. Enable “Bee Swarm Mobile touch control” in Android Accessibility settings.
4. Return and open floating controls.
5. Open Roblox, calibrate joystick position and radius, and test with a low movespeed setting.
