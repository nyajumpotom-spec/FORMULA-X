# FORMULA-X

A mobile-friendly 3D formula racing prototype built with Three.js and Vite.

## Run it on a computer

1. Install Node.js 20.19+ (or 22.12+).
2. Extract this ZIP.
3. Open a terminal in the `FORMULA-X` folder.
4. Run:

```bash
npm install
npm run dev
```

5. Open the local URL printed by Vite.

## Controls

- **W / Arrow Up:** throttle
- **S / Arrow Down:** brake
- **A / Arrow Left:** steer left
- **D / Arrow Right:** steer right
- **Space:** ERS boost
- On phones, use the on-screen steering, brake, throttle and ERS buttons.

## Build

```bash
npm run build
npm run preview
```

The production website is created in `dist/`.

## Install on Android

This ZIP is the game source, not a signed APK. First build and test the web game. To package it as an Android app, install Android Studio and follow the Capacitor Android guide:
https://capacitorjs.com/docs/android

A signed APK requires an Android build environment and signing key. No APK is included in this ZIP.

## Current prototype features

- Three.js 3D circuit and formula-style cars
- Player driving controls and simple speed/steering physics
- Three AI traffic opponents
- Lap counter, race timer, position display and ERS meter
- Responsive mobile touch controls
- Vite production build

## Known prototype limitations

This is an early playable prototype, not a full commercial F1 simulator. AI racing lines, collisions, suspension, pit stops, DRS, multiplayer, audio synthesis and advanced vehicle physics are not implemented yet. The current lap/position logic is intentionally simple and should be refined during the next development milestone.


## One-click cloud APK build

This repository includes a GitHub Actions workflow at `.github/workflows/android-apk.yml`.
After the project is pushed to the GitHub repository, GitHub Actions builds a debug APK.
Open the repository's **Actions** tab, select **Build FORMULA-X Android APK**, open the
latest successful run, and download the **FORMULA-X-debug-APK** artifact. Extracting that
artifact gives you `app-debug.apk`, which can be installed on Android (allow installs
from that source if Android asks).

The debug APK is for testing and is not a Play Store release.
