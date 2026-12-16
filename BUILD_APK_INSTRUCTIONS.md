# SpinCraft Prize Wheel — Android APK Build Guide

## Fastest Way (No PC / No Android Studio Needed)
1. Open https://ais-dev-vvtegyo5vu3hwxsteyc26n-25900027169.asia-northeast1.run.app in **Chrome on Android**.
2. Tap **Install App** (or Chrome Menu ⋮ -> **Install app**).
3. Android installs it onto your home screen as an offline WebAPK that works in Airplane Mode.

## Compile a Standalone .APK File
Because compiling a binary .apk requires Java JDK 17 + Android SDK, you can build one in two ways:

### Option A: Using Bubblewrap (Recommended from Live URL)
```bash
npm install -g @bubblewrap/cli
bubblewrap init --manifest="https://ais-dev-vvtegyo5vu3hwxsteyc26n-25900027169.asia-northeast1.run.app/manifest.webmanifest"
bubblewrap build
```
This outputs a signed `app-release-signed.apk` ready to install on any Android device.

### Option B: Using GitHub Actions (Cloud Build)
1. Export your project from AI Studio (or copy this repository) to GitHub.
2. Place `.github/workflows/build-apk.yml` from this zip into your repository.
3. Run the **Build Offline Android APK** workflow under the GitHub **Actions** tab and download `spincraft-prize-wheel-apk`.
