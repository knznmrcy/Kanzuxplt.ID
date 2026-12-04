# Kanzuxplt.ID — Android Game Booster starter

A native Kotlin Android Studio starter project with a dark iOS-inspired dashboard.

## Included
- Device / Android version information
- Battery percentage and app-process memory display
- Free Fire / Free Fire MAX launcher
- Shortcuts to Android battery and Wi-Fi settings
- In-app crosshair preview editor (color and size)
- Bundled animated GIF background from the user's supplied image

## Safety and platform limits
This app does not modify Free Fire, inject code, read another app's memory, automate aiming,
or promise FPS gains. Android does not provide ordinary apps unrestricted control over
other apps' RAM, CPU scheduling, thermal limits, or FPS. The crosshair is an in-app preview
only; it is not drawn over gameplay. The supplied GIF is bundled as the animated
full-screen background with a dark overlay to keep text readable.

## Build
1. Install Android Studio and a JDK 17.
2. Open this folder in Android Studio.
3. Let Gradle sync.
4. Install Android SDK Platform 35 if prompted.
5. Select `app` and run on an Android device, or use Build > Build APK(s).

Package: `id.kanzuxplt.booster`
Minimum Android: 8.0 (API 26)
Target SDK: 35

## Notes
The package lookup permission may trigger Play policy review if publishing. For a production
release, replace broad package visibility with a narrow `<queries>` declaration for the
supported Free Fire package IDs and test on the intended Android versions.
