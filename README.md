name: Build AdBlock Ultimate APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'AdBlockUltimate-source.zip'
      - '.github/workflows/android.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Extract source
        run: |
          mkdir project
          unzip AdBlockUltimate-source.zip -d project

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v4
        with:
          packages: platform-tools

      - name: Install Android SDK
        run: |
          sdkmanager "platforms;android-35" "build-tools;35.0.0"

      - name: Build APK
        uses: gradle/gradle-build-action@v3
        with:
          gradle-version: '8.9'
          arguments: -p project assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: AdBlockUltimate-APK
          path: project/app/build/outputs/apk/debug/app-debug.apk
