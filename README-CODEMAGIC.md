# Kullan Vibe v2 — Codemagic root-layout project

This archive is arranged for a GitHub repository where the Android project files are uploaded directly into the repository's main/root folder.

## Repository layout

- `codemagic.yaml` — builds from the repository root
- `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`
- `app/` — Android application source, manifest, accessibility configuration

## Build in Codemagic

1. Extract this ZIP.
2. Upload the contents of the extracted folder to the **main/root folder** of your new GitHub repository. Do not upload an enclosing `KullanVibeAndroid` folder.
3. Commit the files to `main`.
4. Connect the repository in Codemagic and start the `android-debug` workflow.
5. The generated debug APK will be collected from `app/build/outputs/apk/debug/`.

The project uses Java 17, Gradle 8.9, Android Gradle Plugin 8.7.3, Kotlin 2.0.21, compile SDK 35, and minimum SDK 26.

## App features

- Native Android AccessibilityService-based tap recorder and looping playback.
- Recording counter duplicate-event guard.
- Adjustable playback cooldown.
- Floating panel minimize/restore.
- Speed adjustment and local recording persistence.

## Phone setup

Install the generated APK, open Kullan Vibe, and enable **Kullan Vibe Macro** in Android Accessibility settings. Return to the target app to use the floating panel.

Note: the source has not been verified on the user's physical phone in this environment. Test with a short recording first. Very rapid repeated taps at nearly the same position may be filtered by the duplicate-event guard.
