# Root Runner

An iOS-style Android utility app (Kotlin + Jetpack Compose) that lets a
rooted device's owner pick their own `.sh` or `.ko` file from local
storage and run it as root. The app ships with **no bundled scripts or
drivers** — it only stages and executes whatever file the user selects.

## Features

- 4 switchable premium themes: **iOS Dark Pro** (default), **iOS Light
  Glass**, **Midnight OLED**, **Titanium Graphite** — persisted with
  DataStore.
- Device info card: model, Android version, live kernel version
  (`/proc/version`, falling back to `uname -r`), ABI.
- Root status badge (`su -c id` check).
- System file picker (`OpenDocument`) to select any `.sh` / `.ko` file;
  shows name + size.
- "Load Driver" button: requests root, copies the file into the app's
  private cache, `chmod 755`, then runs it (`sh` for `.sh`, `insmod`
  for `.ko`), streaming live output into an iOS-terminal-style console.

## Project structure

```
app/src/main/java/com/paradise/rootrunner/
  MainActivity.kt
  core/
    RootRunnerApp.kt        # Application class
    ThemePreferences.kt     # DataStore-backed theme persistence
    DeviceInfo.kt           # Device + kernel version reader
    RootRunner.kt           # su check + root execution engine
  viewmodel/
    MainViewModel.kt        # UI state, file picking, run orchestration
  ui/
    theme/
      AppThemes.kt          # 4 palettes
      Theme.kt              # Compose MaterialTheme wiring
    components/
      GlassCard.kt
      DeviceInfoCard.kt
      FilePickerCard.kt
      LoadButton.kt
      LogConsole.kt
      ThemeSwitcherSheet.kt
    screens/
      HomeScreen.kt
```

## Building locally

Requires Android Studio (Koala+) or a JDK 17 + Android SDK command-line
setup.

```bash
./gradlew :app:assembleDebug
# APK at app/build/outputs/apk/debug/app-debug.apk
```

This repo does not include the Gradle wrapper jar binary (not something
Claude's offline environment can produce). Before building locally for
the first time, generate it once with a local Gradle install:

```bash
gradle wrapper --gradle-version 8.7
```

(Android Studio will also do this automatically the first time you open
the project.)

## Building via GitHub Actions

`.github/workflows/build.yml` builds a debug APK on every push to
`main` (and via manual "Run workflow"). It installs JDK 17, the Android
SDK, and Gradle 8.7 directly — so it does not depend on the wrapper jar
either. The resulting APK is uploaded as a workflow artifact named
`RootRunner-debug-apk`.

## Permissions & scope

- No `INTERNET` permission — everything happens locally.
- The app never chooses, downloads, or bundles what gets executed —
  that decision is entirely the device owner's, made explicitly each
  time via the system file picker and the root prompt.
- Running arbitrary code as root is inherently powerful; only load
  files you trust and understand.
