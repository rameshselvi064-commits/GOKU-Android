
name: Build GOKU APK

on:
  workflow_dispatch:
  push:
    branches: [ main ]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: android-actions/setup-android@v3

      - name: Install Android SDK
        run: sdkmanager "platforms;android-35" "build-tools;35.0.0"

      - name: Install Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract project
        run: |
          mkdir project
          unzip "GOKU-GitHub-Mobile-Build-Kit(1).zip" -d project

      - name: Build APK
        run: gradle -p project assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: GOKU-APK
          path: project/app/build/outputs/apk/debug/app-debug.apk
 GOKU Android Assistant

This starter Android project includes:
- Tap-to-speak voice input with English (India) and Tamil (India) language selection.
- Text-to-speech responses.
- Launch shortcuts for YouTube, WhatsApp, Instagram, Chrome, Camera, and Settings.
- Shortcuts to Wi-Fi, Bluetooth, Sound, and Display settings pages.

## Build without a PC
1. Create a GitHub repository.
2. Upload the contents of this ZIP into the repository (upload the files and folders, not the ZIP file itself).
3. Commit the upload to the `main` branch.
4. Open the repository's **Actions** tab.
5. Select **Build GOKU APK** and tap **Run workflow** if it has not started automatically.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run, scroll to **Artifacts**, and download `GOKU-debug-APK`.
8. Extract the downloaded artifact ZIP and install `app-debug.apk`.

## Limitations
This is a starter assistant, not a full AI system. It does not control every app or all phone settings, and it has no always-listening wake word. Android opens system settings panels for protected settings. Voice recognition depends on a speech-recognition service being available on the phone.
